# Gotchas, Footguns, and Open Questions

The things that will bite you. The first section is the important one.

## 1. The hairpin: VM subnet → K8s VIPs is asymmetrically routed

**Symptom class:** connections from the VM subnet (GitLab, runners) to the Kubernetes
VIPs (`192.168.31.x`) connect fine and pass small requests, but **stall on anything over
~64 KiB** (the max unscaled TCP window), timing out after 120 s. Meanwhile clients on
other segments (e.g. a laptop on 192.168.0.x) work perfectly against the same endpoints.
This cost multiple days of CI debugging in 2026-06/07 — full forensic log in
`idp-crossplane-compositions/CI_TECHDOCS_PUBLISH_ISSUE.md`, follow-ups in
`PFSENSE_FOLLOWUP.md`.

**Why:** runners/GitLab (`.30.30–.32`) and the Talos nodes (`.30.51–.53`) share one L2
segment. The VIPs are BGP /32s with the nodes as next-hops, so:

```text
forward:  runner → pfSense 192.168.30.1 → (hairpin, same interface igc2.30) → node → pod
return:   pod → node → runner  — directly over the Proxmox bridge, NEVER crossing pfSense
```

pfSense only ever sees the client→server half. Two pf states are created on `igc2.30`
per connection (an IN leg owned by the matching interface/floating rule, an OUT leg owned
by pfSense's **implicit, non-editable "pass out" rule** with strict tracking). The OUT leg
never sees the SYN-ACK, sticks at `SYN_SENT:CLOSED`, window scaling is never confirmed,
and pf clamps the flow to an unscaled 65,535-byte window — every byte beyond is silently
dropped.

**The fix (live, do not remove):** floating **quick** rules on the VM interface with
direction **any**, TCP flags **any**, state type **sloppy** — floating+quick evaluates
before the implicit pass-out rule, so it owns _both_ leg states:

| Rule                       | Src (alias)                       | Dst                |
| -------------------------- | --------------------------------- | ------------------ |
| VM clients → Cilium GW VIP | `ci_vip_clients` = .30.30/.31/.32 | 192.168.31.10:443  |
| CI runners → Garage S3 VIP | `ci_runners` = .31/.32            | 192.168.31.11:3900 |

Rules of engagement for this traffic pattern:

- Any **new** flow from the VM subnet to a VIP (new client host, new VIP, new port) needs
  its own floating/quick/any-direction/any-flags/**sloppy** rule (or an extension of the
  aliases). A normal interface rule will pass the SYN and then die at 64 KiB.
- After changing these rules, **kill existing states** (Diagnostics → States) or old
  connections keep their old tracking mode.
- Interface-tab allow rules for the same traffic are shadowed dead code (the 2026-07-03
  cleanup already removed the old ones).
- Debunked theories you may find in older notes: Envoy's 1 MiB buffer (cilium#43359) and
  a podman MTU-65520 PMTU blackhole — both were red herrings for this problem; the 65520
  MTU was an artifact of _rootless_ podman, job containers (rootful netavark) use 1500.

**Fast diagnosis if it recurs:** from a runner, sized PUTs — 64 KB passes, 256 KB hangs →
it's the hairpin. Check Diagnostics → States for a `SYN_SENT:CLOSED` out-leg state on the
VIP flow. A NodePort control test (runner → node:30xxx, no pfSense in path) passing while
the VIP path fails confirms it.

## 2. BGP is the only source of VIP routes

A stale static route `192.168.31.0/24 → PORT1WAN_DHCP` used to exist (later disabled,
deleted 2026-07-03). Don't recreate anything like it: a static fallback via WAN silently
blackholes VIP traffic whenever the BGP /32s flap. If VIPs are unreachable, debug BGP
(FRR on pfSense ↔ Cilium), not routing tables.

## 3. GitOps prune will delete your manual fixes

The ArgoCD apps run with `prune: true` + `selfHeal: true`. A `kubectl apply`'d Service
(or any resource) that isn't in git gets removed on the next sync — this killed the first
`garage-s3-lb` mid-testing and produced very confusing "worked, then stopped" symptoms.
Network changes to the prod cluster go through `argocd-platform-apps` (branch
`development`), management cluster through `flux-cluster-config`.

Related: `networkingConfig.enabled` / `gatewayApiCrds.enabled` / `longhorn.enabled` look
**false** in `argocd-platform-apps/apps/environments/homelab.yaml` but are forced to
`true` as Helm **parameters** by the Terraform ArgoCD bootstrap
(`terraform-talos-cluster/modules/argocd/files/root-app-values.yaml.tftpl`) — parameters
override value files, so flip them in the Terraform module, not in `homelab.yaml`.

## 4. Cilium itself is outside GitOps

Cilium is a Terraform-managed Helm release (`terraform-talos-cluster/modules/cilium`),
not an ArgoCD/Flux app. Its values (BGP control plane, Gateway API, kube-proxy
replacement) drift-check against nothing at runtime. Upgrades happen via Terraform only.

## 5. Effective pod CIDR is 10.0.0.0/8, not 10.244.0.0/16

Talos machine config declares `podSubnets: 10.244.0.0/16`, but Cilium runs
`cluster-pool` IPAM with its default `10.0.0.0/8` (/24 per node) and ignores the
Kubernetes podCIDR. Don't reuse 10.x anywhere in the homelab expecting only 10.244/16 to
be taken. Consider pinning `clusterPoolIPv4PodCIDRList` explicitly.

## 6. DNS: everything internal rides on public Cloudflare

No internal authoritative DNS is in any resolution path: pfSense Unbound has zero
overrides and doesn't register leases; VMs/Talos resolve via 1.1.1.1/1.0.0.1 directly.
Consequences: private IPs are published in public DNS, and a WAN outage breaks internal
name resolution. (A former bind9 has been retired; `homelab-ansible/roles/dns` is a
leftover of it.) Details in [dns-and-certificates.md](dns-and-certificates.md).

## 7. pfSense port labels don't match NIC names

PORT1WAN=`igc3`, PORT2=`igc2`, PORT3=`igc1`, PORT4=`igc0`. When staring at `igcX` in
rules or captures, translate first.

## 8. Double NAT + broad WAN trust

pfSense's WAN is inside the Wingo router's LAN (192.168.0.0/24). The Wingo router holds
static routes for the 10/20/30 nets, and a pfSense WAN rule passes **192.168.0.0/24 →
any**. Anyone on the home WiFi effectively has routed access to the homelab. That's a
deliberate convenience trade-off — but remember it when thinking about segment trust, and
note the IoT/TV segments are more locked down than the WiFi everyone's phone is on.

## 9. Dormant infrastructure that looks alive in configs/DNS

Stopped but still configured (and still resolvable in DNS): lb1/lb2 + VIP `.30.10`
(only needed for paperless-ngx; the `.10:6443` K8s API passthrough is flagged for
removal), container1/paperless, packer (`.30.2` — work paused, not abandoned).
Don't chase "why can't I reach X" before checking VM state; don't reuse those IPs either.

## 10. Assorted sharp edges

- **BGP MD5 secret via ESO/Vault**: if the `bgp-auth-secret` ExternalSecret stops
  syncing, BGP sessions eventually fail and all VIPs go dark. Vault path
  `idp/platform/networking/bgp-auth-secret`.
- **Kea DHCP quirks**: no DHCP on LAN/IoT segments; TV segments hand out the Wingo router
  as DNS; MGT hands out `192.168.30.1` (the VM interface) as DNS/NTP.
- **HAProxy stats `admin:admin`** (dormant, but fix before reviving the LBs).
- **Tailscale is load-bearing for the IDP**: the AWS dev environment reaches GitLab only
  through the tailnet (egress Service in `terraform-aws-infra/modules/bootstrap`) — if
  GitLab's tailscale node or the operator breaks, AWS-side GitOps/CI loses its repo.
- **`network_mtu = 0`** in the runner `config.toml.j2` is deliberate — left untouched
  pending a clean retest; job-container MTU is 1500 (rootful netavark).
- **proxmox-01 memory at ~95%** — no headroom; a networking VM (or anything) OOMing under
  memory pressure will look like a network failure first.
- **Plaintext secrets in `terraform-talos-cluster/*.auto.tfvars`** (Proxmox/Cloudflare
  tokens, OIDC secrets, Vault role IDs) — security cleanup item.
- **Legacy repos** `kubernetes-applications`, `kubernetes-core-services`,
  `kubernetes-platform-configs` describe a superseded networking model
  (MetalLB + ingress-nginx). Don't take networking facts from them.

## 11. Tooling limitations hit during discovery (affects future automation)

- pfSense REST API v2: no FRR/BGP endpoints (WebGUI/`vtysh` only);
  `search_firewall_states` `search_term` broken (fetch all + filter);
  `search_openvpn_servers` errors on its default sort field; object IDs shift after
  deletions.
- Proxmox MCP read tools expose no per-VM NIC/bridge/VLAN config; the vmbr1 ↔ physical
  NIC/VLAN mapping on proxmox-01 lives only in `/etc/network/interfaces` on the host.
- Kubernetes MCP service account (`mcp-viewer`) cannot read cluster-scoped resources or
  the `cilium.io`/Gateway API groups — go through ArgoCD `managed-resources` instead.

## 12. Open items

1. Remove the `talos` (`.10:6443`) frontend from the HAProxy config — flagged for
   removal, redundant with the Talos VIP `.50`.
2. Move the TV segments (PORT3/PORT4, 192.168.42–43.0/24) to switch ports + VLANs as the
   original plan intends.
3. Remove the leftover `homelab-ansible/roles/dns` (bind9 is retired).
