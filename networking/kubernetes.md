# Kubernetes Networking

One Talos Linux cluster, `homelab-prod`, on `proxmox-01` in the VM subnet (VLAN 30), with
Cilium as CNI and L2 announcements for its LoadBalancer VIPs. Snapshot 2026-11-01, right
after the cutover from the former Terraform-built cluster (`talos1–3`, BGP to pfSense) to
hosted Omni (live cluster + `terraform-talos-cluster`, `argocd-platform-apps`). The former
management cluster (`mgt1`, Flux) was torn down on 2026-10-31.

## The cluster

|                         | Prod (`homelab-prod`)                                                                                      |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| Lifecycle               | Hosted **Omni** (`benshomelab`): Terraform (`terraform-talos-cluster/omni_cluster.tf`) declares, Omni builds and upgrades |
| Machines                | Proxmox VMs 100–102, created by the Omni Proxmox infra provider on `container1` (`homelab-ansible`)        |
| Nodes                   | `homelab-prod-control-planes-<id>` × 3 (control plane, workloads schedulable, no workers)                  |
| Node IPs                | DHCP from the Kea `opt4` pool `.240–.254` (currently `.245–.247`), **no** static mappings                   |
| K8s API VIP             | 192.168.30.50 (Talos `Layer2VIPConfig` on `eth0`) → `talos-prod.home.rottlr.de:6443`                        |
| Versions                | Talos 1.14.5, K8s 1.36.6, Cilium 1.20.4, Gateway API 1.6.3                                                 |
| GitOps                  | **ArgoCD** (app-of-apps from `idp-argocd-platform-apps`, branch `development`)                             |
| LB-IPAM pool            | 192.168.30.110–.119 (`CiliumLoadBalancerIPPool` `lb-pool`)                                                 |
| Gateway VIP / domain    | 192.168.30.110 / `*.k8s.home.rottlr.de`                                                                     |
| Purpose                 | Platform / IDP workloads                                                                                   |

Node IPs are deliberately not pinned: Omni reaches the machines over SideroLink, the API
goes through the VIP, and a recycled machine simply gets a new name and lease. The kubelet
is held to the VM network by `KubeNodeConfig.nodeIP.validSubnets: [192.168.30.0/24]`
(patch `node-ip`); without it, nodes registered with their `cilium_host` 10.0.x address
once Cilium came up. Nodes have no DNS records of their own; use `talosctl -n <node-name>`
through Omni's talosconfig.

Talos runs with the Flannel CNI and kube-proxy deleted by config patches; Cilium comes up
from an Omni bootstrap manifest (below).

## Cilium

Bootstrapped by Omni as a **one-time** manifest rendered by Terraform (`helm_template`,
minimal values), then adopted and owned by the ArgoCD app `cilium`
(`argocd-platform-apps/charts/cilium`: wave `-1`, no resources finalizer, `prune: false`,
`selfHeal: true`). Upgrades are a chart bump in platform-apps. Omni never re-applies a
one-time manifest, so editing the Terraform bootstrap values does not change the running
cluster; keep the bootstrap pin in step anyway, since it is what a rebuild starts from.

Key live config (`cilium-config` ConfigMap):

| Setting                | Value                                                                                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Routing                | **VXLAN tunnel** (`tunnel-protocol: vxlan`)                                                                                                               |
| kube-proxy replacement | **true** (API reached via Talos KubePrism `localhost:7445`)                                                                                               |
| IPAM                   | `cluster-pool`, IPv4 CIDR **10.0.0.0/8**, /24 per node — ⚠ _not_ the node `podCIDR` (10.244.x), which cluster-pool IPAM ignores                           |
| Service CIDR           | 10.96.0.0/12                                                                                                                                              |
| MTU                    | not set — auto-detected; effective pod MTU ≈ 1450 on the 1500 underlay due to VXLAN overhead                                                              |
| IPv6                   | disabled                                                                                                                                                  |
| L2 announcements       | **enabled** (with a raised `k8sClientRateLimit`: every VIP lease is a Kubernetes Lease renewed by the agents)                                             |
| BGP control plane      | not enabled                                                                                                                                               |
| LB-IPAM                | enabled                                                                                                                                                   |
| Gateway API            | enabled                                                                                                                                                   |
| Hubble                 | enabled (relay + UI, `hubble.k8s.home.rottlr.de`; TLS certs via `cronJob`)                                                                                |

## L2 announcements

GitOps-managed in `argocd-platform-apps/charts/networking-config/` (ArgoCD app
`networking-config`):

- **CiliumLoadBalancerIPPool `lb-pool`**: `192.168.30.110–.119` (10 addresses).
- **CiliumL2AnnouncementPolicy `l2-announcements`**: `loadBalancerIPs: true`,
  `externalIPs: false`, interfaces `^eth0$`, all nodes.

Per VIP, one node holds a Kubernetes Lease (`cilium-l2announce-<ns>-<svc>` in
`kube-system`) and answers ARP for it; all traffic for that VIP enters through that node,
and Cilium forwards it to the backends. When the holder dies, another agent takes the
lease after it expires (seconds) and sends gratuitous ARP. There is no ECMP and no
routing involved: clients in VLAN 30 talk to the VIP at L2, clients elsewhere are routed by
pfSense into VLAN 30 like for any VM, so traffic is symmetric (the old BGP-era hairpin is
gone, see [gotchas.md](gotchas.md)).

## LoadBalancer Services and Gateway API

Gateway API CRDs **v1.6.3**, standard channel (the release Cilium 1.20 requires; it adds
TLSRoute, ReferenceGrant v1, ListenerSet and TCP/UDPRoute to the standard channel). Like
Cilium, bootstrapped as an Omni one-time manifest and then owned by the ArgoCD app
`gateway-api-crds` (server-side apply). GatewayClass `cilium` (controller
`io.cilium/gateway-controller`).

Live LoadBalancer Services:

| Service                   | Namespace | VIP            | Ports   |
| ------------------------- | --------- | -------------- | ------- |
| `cilium-gateway-external` | gateway   | 192.168.30.110 | 80, 443 |
| `garage-s3-lb`            | garage    | 192.168.30.111 | 3900    |

**Gateway `external`** (ns `gateway`): static address `192.168.30.110`, listeners HTTP :80
and HTTPS :443 (TLS terminate, secret `external-tls-cert`, routes allowed from all
namespaces). Its HTTPRoutes are all `*.k8s.home.rottlr.de`, including:

| Hostname                                       | Backend              |
| ---------------------------------------------- | -------------------- |
| argocd.k8s.home.rottlr.de                      | argocd-server:80     |
| backstage.k8s.home.rottlr.de                   | backstage:7007       |
| grafana.k8s.home.rottlr.de                     | grafana-service:3000 |
| hubble.k8s.home.rottlr.de                      | hubble-ui:80         |
| s3.garage.k8s.home.rottlr.de, `*.s3.garage...` | garage-s3:3900       |

(the rest are observability/team apps following the same pattern)

**`garage-s3-lb`** (`argocd-platform-apps/charts/garage/templates/service-s3-lb.yaml`):
dedicated LoadBalancer with pinned IP (`io.cilium/lb-ipam-ips: 192.168.30.111`) and
external-dns hostname `s3-direct.garage.k8s.home.rottlr.de`, **plaintext :3900**: a
bulk-upload path for CI (TechDocs publishing) that bypasses the Gateway's Envoy. History
in `idp-crossplane-compositions/CI_TECHDOCS_PUBLISH_ISSUE.md` (the stalls described there
were the BGP-era pfSense hairpin, not Envoy). The GitLab CI variable
`TECHDOCS_S3_ENDPOINT` points at it.

⚠ Anything added here must be in git: the `garage` ArgoCD app has `prune` + `selfHeal`,
and a manually-applied Service **will be pruned** on the next sync (this bit the first
version of `garage-s3-lb`).

## external-dns

`argocd-platform-apps/charts/external-dns/values.yaml`: provider **Cloudflare**, sources
`gateway-httproute` **and** `service` (the `service` source publishes the `garage-s3-lb`
hostname; it was added for that and must stay), policy `upsert-only`, TXT registry with
owner ID `default`.

Since external-dns v0.23 (chart 1.23.0) only the `external-dns.kubernetes.io/` annotation
prefix is read; the legacy `external-dns.alpha.kubernetes.io/hostname` is silently
ignored. A Service still using it keeps whatever record it had, which is how
`s3-direct.garage` stayed on the old cluster's IP after the cutover until the annotation
was renamed.

All records land in the **public** Cloudflare zone — see
[dns-and-certificates.md](dns-and-certificates.md) for the split-horizon implications.

## Access paths to the K8s API

1. Through Omni's Kubernetes proxy
   (`https://benshomelab.kubernetes.eu-central-2.omni.siderolabs.io`): both the human
   kubeconfig (`omnictl kubeconfig --cluster homelab-prod`, Omni OIDC, context
   `homelab-prod`) and CI's service-account kubeconfigs
   (`omnictl kubeconfig --service-account`). This path needs internet, not VLAN 30.
2. `talos-prod.home.rottlr.de` → 192.168.30.50 (Talos VIP) — the in-cluster/node path;
   Omni's kubeconfigs don't use it.
3. The HAProxy `.10:6443` passthrough is **dead**: its backends were the old `talos1–3`
   IPs ([load-balancers.md](load-balancers.md)).

## Why the app-of-apps value files look wrong

`argocd-platform-apps/apps/environments/homelab.yaml` shows `networkingConfig.enabled`,
`gatewayApiCrds.enabled` and `longhorn.enabled` as **false**, yet all three run in the
cluster. The root Application (an Omni manifest rendered from
`terraform-talos-cluster/manifests/argocd-root-app.yaml.tftpl`) sets all three to `true` as
Helm **parameters**, and parameters override value files. Flipping them in `homelab.yaml`
therefore has no effect — change the Terraform template instead.
