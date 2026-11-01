# Gotchas, Footguns, and Open Questions

The things that will bite you. The first section is the important one.

## 1. LoadBalancer VIPs are L2: one node per VIP, and they live in VLAN 30

Since the 2026-11-01 cutover, Cilium answers ARP for the VIPs (`192.168.30.110–.119`)
itself. Consequences:

- **One node carries each VIP.** The holder of the VIP's Lease
  (`kube-system/cilium-l2announce-<ns>-<svc>`) takes all its traffic. Failover is lease
  expiry plus gratuitous ARP (seconds); clients with a stale ARP entry stall until it
  times out or the GARP lands. To find the holder:
  `kubectl -n kube-system get lease cilium-l2announce-gateway-cilium-gateway-external`.
- **The pool shares VLAN 30 with everything else.** Keep it clear of the Kea pool
  (`.240–.254`, where the nodes get their leases) and of hand-assigned IPs (`.100` is
  the `media` VM). When the cluster is off, nothing answers for `.110–.119`; don't let a
  host squat on them (same lesson as the paperless VIP `.10` in [ipam.md](ipam.md)).
- **No L2 announcements, no VIP.** If the VIPs go dark, check the agents' leases and
  `k8sClientRateLimit` throttling in the Cilium agent logs before suspecting the network.

### History: the BGP-era hairpin (gone)

Until the cutover the VIPs were BGP /32s in `192.168.31.0/24`, next-hop the nodes. Traffic
from VLAN 30 hosts (GitLab, runners) went in and out of pfSense on the same interface,
while replies came back over the Proxmox bridge directly. pf saw only half of each flow,
never confirmed window scaling and clamped it to 64 KiB: CI uploads stalled at exactly
that size (forensics in `idp-crossplane-compositions/CI_TECHDOCS_PUBLISH_ISSUE.md`). Two
floating quick sloppy-state rules (aliases `k8s_vip_clients`, `ci_runners`) worked around
it; they were removed with the cutover. If you ever route VIPs through pfSense again
(BGP, a separate VIP subnet), this comes back.

## 2. pfSense Unbound and private answers

The nodes are DHCP clients on `opt4`, and Kea hands out `192.168.30.1` (Unbound) first.
Unbound's DNS rebinding protection answers **empty NOERROR** for public names that
resolve to private IPs unless their zone is a `private-domain`. Since 2026-11-01
`private-domain: "home.rottlr.de"` is set, so `*.home.rottlr.de` (`vault`, `gitlab`,
...) resolves through Unbound. Remove that option and every DHCP client loses internal
names. The cluster still carries the `ResolverConfig` patch (`resolver`: `1.1.1.1`,
`1.0.0.1`) in `terraform-talos-cluster` from before the fix; it can now be dropped. See
[dns-and-certificates.md](dns-and-certificates.md).

## 3. GitOps prune will delete your manual fixes

The ArgoCD apps run with `prune: true` + `selfHeal: true` (except `argocd` and `cilium`,
which have `prune: false`). A `kubectl apply`'d Service (or any resource) that isn't in
git gets removed on the next sync — this killed the first `garage-s3-lb` mid-testing and
produced very confusing "worked, then stopped" symptoms. Network changes to the prod
cluster go through `argocd-platform-apps` (branch `development`).

Related: `networkingConfig.enabled` / `gatewayApiCrds.enabled` / `longhorn.enabled` look
**false** in `argocd-platform-apps/apps/environments/homelab.yaml` but are forced to
`true` as Helm **parameters** by the root Application
(`terraform-talos-cluster/manifests/argocd-root-app.yaml.tftpl`) — parameters override
value files, so flip them in the Terraform template, not in `homelab.yaml`.

## 4. Cilium, Gateway API and ArgoCD have two version pins

Each is bootstrapped once by an Omni `one-time` manifest (`terraform-talos-cluster`,
pins in `omni_cluster.tf`) and then owned by its ArgoCD app in `argocd-platform-apps`.
Upgrades happen in platform-apps; the Terraform pin only matters for a rebuild, but a
rebuild from a stale pin means ArgoCD's first sync is an unreviewed upgrade. Renovate
automerges Helm minors in platform-apps, and that is exactly what happened at the
cutover: Cilium 1.19 → 1.20 landed while the Terraform pins were still 1.19, and Cilium
1.20 needs Gateway API 1.6 (its Gateway controller silently disables itself on older
CRDs: `tlsroutes not found`). Bump the three together and keep both repos in step.

## 5. Effective pod CIDR is 10.0.0.0/8, not 10.244.0.0/16

The nodes' `podCIDR` is 10.244.x, but Cilium runs `cluster-pool` IPAM with its default
`10.0.0.0/8` (/24 per node) and ignores the Kubernetes podCIDR. Don't reuse 10.x anywhere
in the homelab expecting only 10.244/16 to be taken. Consider `ipam.mode: kubernetes` or
pinning `clusterPoolIPv4PodCIDRList` explicitly.

## 6. DNS: everything internal rides on public Cloudflare

No internal authoritative DNS is in any resolution path: pfSense Unbound has zero
overrides and doesn't register leases (and returns nothing for private answers, see 2);
VMs and Talos resolve via 1.1.1.1/1.0.0.1. Consequences: private IPs are published in
public DNS, and a WAN outage breaks internal name resolution. (A former bind9 has been
retired; `homelab-ansible/roles/dns` is a leftover of it.) Details in
[dns-and-certificates.md](dns-and-certificates.md).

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
(only needed for paperless-ngx; the `.10:6443` K8s API passthrough points at the old
`talos1–3` IPs and is dead), packer (`.30.2` — work paused, not abandoned).
`container1` is **running** again: it hosts the Omni Proxmox infra provider, which
creates and deletes the cluster's VMs (it needs the opt4 rule to `192.168.10.21:8006`).
Don't chase "why can't I reach X" before checking VM state; don't reuse those IPs either.

## 10. Assorted sharp edges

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

- pfSense REST API v2: `search_firewall_states` `search_term` broken (fetch all + filter);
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
