# Homelab Networking

Documentation of the current state of all networking infrastructure.
Snapshot date: **2026-07-03**, compiled from the live pfSense config (REST API), the live
Kubernetes/Proxmox state, and the git repos (`terraform-infra`, `terraform-talos-cluster`,
`homelab-ansible`, `flux-cluster-config`, `argocd-platform-apps`,
`idp-crossplane-compositions`).

## Documents

| Document                                           | Contents                                                                                                          |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [ipam.md](ipam.md)                                 | Address plan: all subnets, VLANs, and per-host IP assignments                                                     |
| [pfsense.md](pfsense.md)                           | pfSense: interfaces, firewall rules, NAT, DHCP, DNS resolver, FRR/BGP, certificates                               |
| [kubernetes.md](kubernetes.md)                     | Talos clusters, Cilium (VXLAN, kube-proxy replacement), BGP, LB-IPAM, Gateway API                                 |
| [dns-and-certificates.md](dns-and-certificates.md) | DNS zones and resolution paths (Cloudflare, external-dns), TLS certificate issuance                               |
| [vpn.md](vpn.md)                                   | Tailscale (active — AWS IDP ↔ GitLab) and the deprecated WireGuard ADM_VPN                                        |
| [load-balancers.md](load-balancers.md)             | HAProxy + keepalived stack (currently dormant)                                                                    |
| [gotchas.md](gotchas.md)                           | **Read this before touching anything** — hairpin/asymmetric routing, sloppy-state rules, footguns, open questions |

## Topology overview

```mermaid
graph TB
    Internet((Internet)) --- Wingo["Wingo/Swisscom router — 192.168.0.254<br/>192.168.0.0/24 (client WiFi)<br/>static routes for 10/20/30 nets → pfSense"]

    Wingo ---|"WAN: PORT1WAN = igc3, DHCP (192.168.0.33)<br/>⚠ double NAT"| pfSense["pfSense (Netgate SG-4200 Max)<br/>pfSense Plus 26.03.1<br/>FRR BGP ASN 64512<br/>Tailscale (WireGuard deprecated)"]

    pfSense ---|"PORT2 = igc2<br/>VLAN trunk 10/20/30/40/41"| Switch["sw-01-mt (MikroTik CRS310-8G+2S+IN)<br/>192.168.10.10"]
    pfSense ---|"PORT3 = igc1 (192.168.43.1/24, LG TV)<br/>PORT4 = igc0 (192.168.42.1/24, Wingo TV)"| TVs["Temp TV segments<br/>(to be moved to switch + VLAN)"]

    Switch --- Proxmox["proxmox-01 (Minis Forum MS-01) — 192.168.10.21 (LAN)<br/>mgmt 192.168.20.21 · JetKVM 192.168.20.22<br/>bridge vmbr1 → VLAN 30"]

    Proxmox --- VMs["VM subnet 192.168.30.0/24 (VLAN 30)<br/>gitlab1 .30 · runners .31/.32 · vault1 .21<br/>talos1–3 .51–.53 · mgt1 .41<br/>(lb1/lb2 .11/.12 + others stopped)"]

    VMs ---|"BGP: /32 VIP routes<br/>ASN 64513 (prod) · 64514 (mgmt)<br/>→ pfSense ASN 64512"| VIPs["LoadBalancer VIP ranges (no L2 segment,<br/>BGP-advertised /32s)<br/>192.168.31.0/24 prod · 192.168.32.0/24 mgmt<br/>.31.10 Cilium Gateway · .31.11 garage-s3-lb · .32.10 mgmt Gateway"]
```

Key facts in one paragraph: a Wingo (Swisscom) router owns the internet uplink and the
`192.168.0.0/24` client-WiFi network; pfSense hangs off it as a DHCP WAN client
(double NAT) and owns all homelab segments as VLANs 10/20/30/40/41 trunked over one
physical port (`igc2`) to a MikroTik switch. All VMs run on a single Proxmox host
(`proxmox-01`) on bridge `vmbr1` in VLAN 30 (`192.168.30.0/24`) with static IPs via
cloud-init. Two Talos Kubernetes clusters (prod: talos1–3, mgmt: mgt1) run Cilium with BGP
to pfSense/FRR and announce LoadBalancer VIPs from `192.168.31.0/24` (prod) and
`192.168.32.0/24` (mgmt) as /32 routes — these VIP subnets exist **only** as BGP routes,
there is no interface or VLAN for them. Remote access is via Tailscale (which also
connects the AWS IDP development environment to GitLab); the WireGuard `ADM_VPN`
(`192.168.11.0/24`) is deprecated.

## The one gotcha you must know

Traffic from the VM subnet to the Kubernetes VIPs **hairpins** through pfSense (in and out
on the same interface), while return traffic flows node → client directly over the Proxmox
bridge and never crosses the firewall. Strict stateful tracking on pfSense therefore clamps
every such connection to an unscaled 64 KiB TCP window. Two **floating quick sloppy-state
rules** on the VM interface are what keep CI working — **do not remove or "clean up" these
rules without a replacement.** Full story in [gotchas.md](gotchas.md).
