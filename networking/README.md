# Homelab Networking

Documentation of the current state of all networking infrastructure.
Snapshot date: **2026-07-03**, updated **2026-11-01** for the cutover of the prod cluster to
`homelab-prod` on hosted Omni (L2 announcements replace BGP). Compiled from the live pfSense config (REST API), the live
Kubernetes/Proxmox state, and the git repos (`terraform-infra`, `terraform-talos-cluster`,
`homelab-ansible`, `flux-cluster-config`, `argocd-platform-apps`,
`idp-crossplane-compositions`).

## Documents

| Document                                           | Contents                                                                                                          |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [ipam.md](ipam.md)                                 | Address plan: all subnets, VLANs, and per-host IP assignments                                                     |
| [pfsense.md](pfsense.md)                           | pfSense: interfaces, firewall rules, NAT, DHCP, DNS resolver, certificates                                        |
| [kubernetes.md](kubernetes.md)                     | Talos cluster on Omni, Cilium (VXLAN, kube-proxy replacement), L2 announcements, LB-IPAM, Gateway API             |
| [dns-and-certificates.md](dns-and-certificates.md) | DNS zones and resolution paths (Cloudflare, external-dns), TLS certificate issuance                               |
| [vpn.md](vpn.md)                                   | Tailscale (active — AWS IDP ↔ GitLab) and the deprecated WireGuard ADM_VPN                                        |
| [load-balancers.md](load-balancers.md)             | HAProxy + keepalived stack (currently dormant)                                                                    |
| [gotchas.md](gotchas.md)                           | **Read this before touching anything** — L2 VIPs, DNS, GitOps footguns, the former hairpin, open questions        |

## Topology overview

```mermaid
graph TB
    Internet((Internet)) --- Wingo["Wingo/Swisscom router — 192.168.0.254<br/>192.168.0.0/24 (client WiFi)<br/>static routes for 10/20/30 nets → pfSense"]

    Wingo ---|"WAN: PORT1WAN = igc3, DHCP (192.168.0.33)<br/>⚠ double NAT"| pfSense["pfSense (Netgate SG-4200 Max)<br/>pfSense Plus 26.03.1<br/>Tailscale (WireGuard deprecated)"]

    pfSense ---|"PORT2 = igc2<br/>VLAN trunk 10/20/30/40/41"| Switch["sw-01-mt (MikroTik CRS310-8G+2S+IN)<br/>192.168.10.10"]
    pfSense ---|"PORT3 = igc1 (192.168.43.1/24, LG TV)<br/>PORT4 = igc0 (192.168.42.1/24, Wingo TV)"| TVs["Temp TV segments<br/>(to be moved to switch + VLAN)"]

    Switch --- Proxmox["proxmox-01 (Minis Forum MS-01) — 192.168.10.21 (LAN)<br/>mgmt 192.168.20.21 · JetKVM 192.168.20.22<br/>bridge vmbr1 → VLAN 30"]

    Proxmox --- VMs["VM subnet 192.168.30.0/24 (VLAN 30)<br/>gitlab1 .30 · runners .31/.32 · vault1 .21<br/>homelab-prod nodes .245–.247 (DHCP)<br/>K8s API VIP .50 · LB pool .110–.119<br/>(lb1/lb2 .11/.12 + others stopped)"]

    VMs ---|"Cilium L2 announcements (ARP)"| VIPs["LoadBalancer VIPs in VLAN 30<br/>.110 Cilium Gateway · .111 garage-s3-lb"]
    Omni(("Hosted Omni<br/>(SideroLink)")) -.-|"cluster lifecycle"| VMs
```

Key facts in one paragraph: a Wingo (Swisscom) router owns the internet uplink and the
`192.168.0.0/24` client-WiFi network; pfSense hangs off it as a DHCP WAN client
(double NAT) and owns all homelab segments as VLANs 10/20/30/40/41 trunked over one
physical port (`igc2`) to a MikroTik switch. All VMs run on a single Proxmox host
(`proxmox-01`) on bridge `vmbr1` in VLAN 30 (`192.168.30.0/24`) with static IPs via
cloud-init. One Talos Kubernetes cluster (`homelab-prod`, built and upgraded by hosted Omni, its
VMs created by the Omni Proxmox infra provider on `container1`) runs Cilium and answers
ARP for its LoadBalancer VIPs (`192.168.30.110–.119`) directly in VLAN 30 via L2
announcements. The VIPs are ordinary addresses on the VM segment: no BGP, no extra
subnet. Remote access is via Tailscale (which also
connects the AWS IDP development environment to GitLab); the WireGuard `ADM_VPN`
(`192.168.11.0/24`) is deprecated.

## The one gotcha you must know

Each LoadBalancer VIP is answered by **one** node at a time (the holder of its Cilium L2
lease), not spread across nodes, and VLAN 30 hosts reach it at L2 without pfSense in the
path. Until the 2026-11-01 cutover the VIPs were BGP /32s in `192.168.31.0/24`, which made
VM-subnet traffic hairpin through pfSense and needed sloppy-state floating rules; that
problem and those rules are gone. What to watch now: the LB pool must stay clear of the
Kea pool and of hand-assigned IPs, and pfSense Unbound must not be a node's first
resolver. Full story in [gotchas.md](gotchas.md).
