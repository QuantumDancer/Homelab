# Kubernetes Networking

Two Talos Linux clusters on `proxmox-01`, both on the VM subnet (VLAN 30) with Cilium as
CNI and BGP peering to pfSense/FRR. Snapshot 2026-07-03 (live cluster +
`terraform-talos-cluster`, `argocd-platform-apps`, `flux-cluster-config`).

## The two clusters

|                                                      | Prod (`talos`)                                                                     | Management (`mgt`)                                           |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Nodes                                                | talos1–3 = 192.168.30.51–.53 (3× control plane, workloads schedulable, no workers) | mgt1 = 192.168.30.41 (single node)                           |
| K8s API VIP (Talos `machine.network.interfaces.vip`) | 192.168.30.50 → `talos-prod.home.rottlr.de:6443`                                   | 192.168.30.40 → `talos-mgt.home.rottlr.de:6443`              |
| Versions                                             | Talos 1.13.2, K8s 1.35.2, Cilium 1.19.4                                            | same                                                         |
| GitOps                                               | **ArgoCD** (app-of-apps from `idp-argocd-platform-apps`, branch `development`)     | **Flux** (`flux-cluster-config`, path `clusters/management`) |
| BGP local ASN                                        | **64513**                                                                          | **64514**                                                    |
| LB-IPAM pool                                         | 192.168.31.10–.250                                                                 | 192.168.32.10–.250                                           |
| Gateway VIP / domain                                 | 192.168.31.10 / `*.k8s.home.rottlr.de`                                             | 192.168.32.10 / `*.k8s-mgt.home.rottlr.de`                   |
| Node labels (used as BGP node selector)              | region `talos-prod`, zone `proxmox-01`                                             | region `management-prod`, zone `proxmox-01`                  |
| Purpose                                              | Platform / IDP workloads                                                           | Cluster API management cluster (WIP)                         |

Node IPs are static twice over: Proxmox cloud-init (`terraform-talos-cluster/modules/talos/vms.tf`)
_and_ the Talos machine config (`deviceSelector.driver: virtio_net`, `dhcp: false`,
default route via `192.168.30.1`) — `modules/talos/templates/patch-*.yaml.tmpl`.
Kea static mappings on pfSense for talos1–3 are additional belt-and-braces.

## Cilium

Installed by Terraform (`terraform-talos-cluster/modules/cilium`) as a Helm release —
**not** managed by ArgoCD/Flux (GitOps blind spot, see [gotchas.md](gotchas.md)). Talos is
deployed with `cni.name: none` and `cluster.proxy.disabled: true`.

Key live config (`cilium-config` ConfigMap, prod):

| Setting                | Value                                                                                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Routing                | **VXLAN tunnel** (`tunnel-protocol: vxlan`; the default — not set explicitly in Helm values)                                                              |
| kube-proxy replacement | **true** (API reached via Talos KubePrism `localhost:7445`)                                                                                               |
| IPAM                   | `cluster-pool`, IPv4 CIDR **10.0.0.0/8**, /24 per node — ⚠ _not_ the `10.244.0.0/16` written in the Talos machine config, which cluster-pool IPAM ignores |
| Service CIDR           | 10.96.0.0/12 (Talos machine config)                                                                                                                       |
| MTU                    | not set — auto-detected; effective pod MTU ≈ 1450 on the 1500 underlay due to VXLAN overhead                                                              |
| IPv6                   | disabled                                                                                                                                                  |
| BGP control plane      | enabled                                                                                                                                                   |
| LB-IPAM                | enabled (default LB IPAM)                                                                                                                                 |
| Gateway API            | enabled (ALPN + appProtocol on)                                                                                                                           |
| Hubble                 | enabled (relay + UI, `hubble.k8s.home.rottlr.de`)                                                                                                         |

## BGP

Cilium BGP control plane CRDs (`cilium.io/v2alpha1`) are GitOps-managed:
prod in `argocd-platform-apps/charts/networking-config/` (ArgoCD app `networking-config`),
management in `flux-cluster-config/infrastructure/configs/{base,management}/`.

- **CiliumBGPClusterConfig**: local ASN 64513 (prod) / 64514 (mgmt), peer
  `192.168.30.1` ASN **64512** (pfSense FRR), instance selected by the
  region/zone node labels above.
- **CiliumBGPPeerConfig `cilium-peer`**: MD5 auth via `authSecretRef: bgp-auth-secret`
  (ExternalSecret ← Vault `idp/platform/networking/bgp-auth-secret`, provisioned by
  `terraform-talos-cluster`), eBGP multihop 1, graceful restart 15 s.
- **CiliumBGPAdvertisement**: advertises **all** `LoadBalancerIP` addresses of Services
  (match-all selector) as /32 routes.

Resulting routes on pfSense: `192.168.31.10/32` and `.11/32` via all three prod nodes
(ECMP), `192.168.32.10/32` via mgt1. If the BGP session drops, VIPs become unreachable —
there is no L2 fallback (and the old static route that pretended otherwise is disabled,
see [pfsense.md](pfsense.md)).

⚠ If a peer sends >64 KiB flows from the VM subnet to these VIPs, read
[gotchas.md](gotchas.md) first — return traffic bypasses pfSense.

## LoadBalancer Services and Gateway API

Gateway API CRDs v1.4.1, **standard channel** (no TCPRoute — switching to experimental
was once considered and rejected). GatewayClass `cilium`
(controller `io.cilium/gateway-controller`, declared explicitly as required on Cilium ≥ 1.17).

Live LoadBalancer Services (prod):

| Service                   | Namespace | VIP           | Ports   |
| ------------------------- | --------- | ------------- | ------- |
| `cilium-gateway-external` | gateway   | 192.168.31.10 | 80, 443 |
| `garage-s3-lb`            | garage    | 192.168.31.11 | 3900    |

**Gateway `external`** (ns `gateway`): static address `192.168.31.10`, listeners HTTP :80
and HTTPS :443 (TLS terminate, secret `external-tls-cert`, routes allowed from all
namespaces). 14 HTTPRoutes attach to it, all `*.k8s.home.rottlr.de`, including:

| Hostname                                       | Backend              |
| ---------------------------------------------- | -------------------- |
| argocd.k8s.home.rottlr.de                      | argocd-server:80     |
| backstage.k8s.home.rottlr.de                   | backstage:7007       |
| grafana.k8s.home.rottlr.de                     | grafana-service:3000 |
| hubble.k8s.home.rottlr.de                      | hubble-ui:80         |
| s3.garage.k8s.home.rottlr.de, `*.s3.garage...` | garage-s3:3900       |

(the rest are observability/team apps following the same pattern)

**`garage-s3-lb`** (`argocd-platform-apps/charts/garage/templates/service-s3-lb.yaml`):
dedicated LoadBalancer with pinned IP (`io.cilium/lb-ipam-ips: 192.168.31.11`) and
external-dns hostname `s3-direct.garage.k8s.home.rottlr.de`, **plaintext :3900**. It
exists to give CI a bulk-upload path to Garage that bypasses the Gateway's Envoy. History
and rationale in `idp-crossplane-compositions/CI_TECHDOCS_PUBLISH_ISSUE.md` — note the
Envoy 1 MiB-buffer theory was ultimately debunked (the real culprit was the pfSense
hairpin), but the direct endpoint is kept as the safer bulk path. The GitLab CI variable
`TECHDOCS_S3_ENDPOINT` points at it.

⚠ Anything added here must be in git: the `garage` ArgoCD app has `prune` + `selfHeal`,
and a manually-applied Service **will be pruned** on the next sync (this bit the first
version of `garage-s3-lb`).

## external-dns

- Prod (`argocd-platform-apps/charts/external-dns/values.yaml`): provider **Cloudflare**,
  sources `gateway-httproute` **and** `service` (the `service` source publishes the
  `garage-s3-lb` hostname; it was added for that and must stay).
- Management (`flux-cluster-config/infrastructure/controllers/external-dns.yaml`):
  Cloudflare, `gateway-httproute` only; installed with `disableWait` + retry to dodge a
  bootstrap deadlock (its CF token secret arrives from a later layer).

All records land in the **public** Cloudflare zone — see
[dns-and-certificates.md](dns-and-certificates.md) for the split-horizon implications.

## Access paths to the K8s API (prod)

1. `talos-prod.home.rottlr.de` → 192.168.30.50 (Talos-managed VIP) — the normal path.
2. `192.168.30.10:6443` via HAProxy TCP passthrough — **currently dead** (lb1/lb2 VMs
   stopped) and **flagged for removal** ([load-balancers.md](load-balancers.md)).
3. Direct to any node IP :6443.

## Why the app-of-apps value files look wrong

`argocd-platform-apps/apps/environments/homelab.yaml` shows `networkingConfig.enabled`,
`gatewayApiCrds.enabled` and `longhorn.enabled` as **false**, yet all three run in the
cluster. The Terraform ArgoCD bootstrap
(`terraform-talos-cluster/modules/argocd/files/root-app-values.yaml.tftpl`) sets all
three to `true` as Helm **parameters** on the root Application, and parameters override
value files. Flipping them in `homelab.yaml` therefore has no effect — change the
Terraform module instead.
