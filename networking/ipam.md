# IPAM — Address Plan

Snapshot 2026-07-03, updated 2026-10-31 (management cluster torn down) and 2026-11-01 (prod
cluster cut over to Omni; the BGP VIP range `192.168.31.0/24` is gone). Sources: live pfSense config, `terraform-infra/environments/homelab/locals.tf`,
`terraform-talos-cluster/omni_cluster.tf`, `homelab-ansible/inventories/`, live Proxmox/Kubernetes state.

## Subnets and VLANs

All VLANs are trunked on pfSense port `igc2` (chassis label PORT2) towards the MikroTik
switch. The Kubernetes LoadBalancer VIPs live inside VLAN 30 (`.110–.119`, Cilium L2
announcements); the former BGP-only VIP range `192.168.31.0/24` is no longer used.

| Subnet          | VLAN         | pfSense interface | Name          | Purpose                                                           |
| --------------- | ------------ | ----------------- | ------------- | ----------------------------------------------------------------- |
| 192.168.0.0/24  | — (upstream) | `wan` = igc3      | PORT1WAN      | Wingo router network (client WiFi); pfSense is a DHCP client here |
| 192.168.10.0/24 | 10           | `lan` = igc2.10   | LAN           | Physical infrastructure                                           |
| 192.168.11.0/24 | — (tunnel)   | `opt7` = tun_wg0  | ADM_VPN       | WireGuard admin VPN (**deprecated**)                              |
| 192.168.20.0/24 | 20           | `opt3` = igc2.20  | MGT           | Out-of-band management                                            |
| 192.168.30.0/24 | 30           | `opt4` = igc2.30  | VM            | Proxmox VMs, Kubernetes nodes, CI                                 |
| 192.168.40.0/24 | 40           | `opt5` = igc2.40  | IOT_T         | IoT trusted                                                       |
| 192.168.41.0/24 | 41           | `opt6` = igc2.41  | IOT_UT        | IoT untrusted (most restricted: no DNS/ICMP allows)               |
| 192.168.42.0/24 | — (physical) | `opt2` = igc0     | PORT4         | Temp: Wingo TV — TODO move to switch + VLAN                       |
| 192.168.43.0/24 | — (physical) | `opt1` = igc1     | PORT3         | Temp: LG Smart TV — TODO move to switch + VLAN                    |
| 100.64.0.0/10   | — (overlay)  | Tailscale         | —             | Tailscale mesh (WebGUI access allowed)                            |

⚠ Chassis-label ↔ NIC mapping is partially inverted: PORT1WAN=`igc3`, PORT2=`igc2`,
PORT3=`igc1`, PORT4=`igc0`.

### Kubernetes-internal ranges (not routed in the homelab)

| Range        | Use                                                                                                                                                                                                |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 10.0.0.0/8   | **Effective pod CIDR** — Cilium `cluster-pool` IPAM default, /24 per node (see [gotchas.md](gotchas.md): the Talos machine-config `podSubnets: 10.244.0.0/16` is _not_ what Cilium allocates from) |
| 10.96.0.0/12 | Kubernetes Service CIDR (Talos/Omni default)                                                                                                                                                       |
| 10.88.0.0/16 | Podman (netavark, rootful) bridge on the GitLab runners, MTU 1500                                                                                                                                  |

## Host assignments

### 192.168.0.0/24 — Wingo router network

| IP     | Host                  | Notes                                                                                      |
| ------ | --------------------- | ------------------------------------------------------------------------------------------ |
| .2, .3 | Admin laptops         | pfSense alias `Admin`; `.2` also whitelisted for GitLab monitoring                         |
| .33    | pfSense WAN           | DHCP-assigned but stable; Cloudflare records `pfsense`/`adm-vpn.home.rottlr.de` point here |
| .254   | Wingo/Swisscom router | pfSense alias `wingo_router`; has static routes for the 10/20/30/31 nets via pfSense (the `.32` route was removed with the management cluster; the `.31` route is obsolete since the 2026-11-01 cutover)          |

### 192.168.10.0/24 — LAN (VLAN 10)

| IP  | Host                      |
| --- | ------------------------- |
| .1  | pfSense                   |
| .21 | proxmox-01 (web UI :8006) |

### 192.168.11.0/24 — ADM_VPN (WireGuard, deprecated)

| IP  | Host                                               |
| --- | -------------------------------------------------- |
| .1  | pfSense (tunnel address, also DNS for VPN clients) |
| .2  | Framework laptop                                   |
| .3  | Google Pixel 7 Pro                                 |

### 192.168.20.0/24 — MGT (VLAN 20)

| IP        | Host                                                                     |
| --------- | ------------------------------------------------------------------------ |
| .1        | pfSense                                                                  |
| .10       | sw-01-mt (MikroTik CRS310-8G+2S+IN) — switch management interface        |
| .21       | proxmox-01-mgt                                                           |
| .22       | proxmox-01-kvm — JetKVM attached to the Proxmox host (Minis Forum MS-01) |
| .240–.254 | DHCP pool           | —    | —             | Kea, no static mappings. The `homelab-prod` nodes (VMIDs 100–102, `homelab-prod-control-planes-<id>`) take their leases here, currently `.245–.247` |

`sw-01-mt` is a pure L2 switch and carries a **single** management IP here, with its
default gateway set to `192.168.20.1`. It previously had stray management addresses on
VLAN 10 (`.10.10`) and VLAN 30 (`.30.10`) as well; the VLAN 30 one collided with the
paperless VIP (see below) and the multi-homing broke off-subnet access, so management was
consolidated onto this VLAN. A managed switch should hold one management IP whose VLAN
matches its default gateway.

### 192.168.30.0/24 — VM (VLAN 30)

VM state as of 2026-07-03 from live Proxmox (Kubernetes rows and `container1` as of
2026-11-01). Gateway for all VMs is `192.168.30.1`; IPs are static via Proxmox cloud-init
(`terraform-infra/modules/proxmox-vm`), except the Omni-built Kubernetes nodes, which take
DHCP leases.

| IP        | Host                | VMID | State         | Role                                                                                                                                                                           |
| --------- | ------------------- | ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| .1        | pfSense (opt4 "VM") | —    | —             | Gateway, DNS                                                                                                                                                                   |
| .2        | packer              | 302  | running       | Packer builder; shell-executor GitLab runner building the RHEL 9 template (`packer-vm-template` CI, main-only)                                                                 |
| .10       | keepalived VIP      | —    | on-demand     | **Reserved** — HAProxy VIP for paperless-ngx (`paperless.home.rottlr.de`), held by lb1; :6443 K8s API passthrough flagged for removal ([load-balancers.md](load-balancers.md)) |
| .11       | lb1                 | 311  | **stopped**   | HAProxy MASTER                                                                                                                                                                 |
| .12       | lb2                 | 312  | **stopped**   | HAProxy BACKUP                                                                                                                                                                 |
| .21       | vault1              | 321  | running       | HashiCorp Vault (:8200)                                                                                                                                                        |
| .30       | gitlab1             | 330  | running       | GitLab CE + registry (:5050), SSH :2222                                                                                                                                        |
| .31       | gitlab-runner1      | 331  | running       | CI runner (rootful Podman)                                                                                                                                                     |
| .32       | gitlab-runner2      | 332  | running       | CI runner (rootful Podman)                                                                                                                                                     |
| .50       | prod K8s API VIP    | —    | virtual       | Talos VIP, `talos-prod.home.rottlr.de:6443`                                                                                                                                    |
| .60       | container1          | 360  | running       | Podman host: Omni Proxmox infra provider (`homelab-ansible`), paperless-ngx                                                                                                    |
| .70       | dev1                | 370  | running       | Dev VM (AI agents in tmux; non-sudo `dev` user, PortableDevSetup bootstrap)                                                                                                    |
| .80       | hermes              | 380  | stopped       | Hermes Agent VM (pfSense alias `hermes_agent`)                                                                                                                                 |
| .100      | media               | 2000 | stopped       | Media Server (:8096; pfSense opt1 rule LG TV → `.100:8096`) — `homelab-ansible` inventory `[media]`                                                       |
| .110–.119 | Cilium LB pool      | —    | virtual       | Cilium LB-IPAM pool `lb-pool` (L2 announcements): Gateway `.110`, `garage-s3-lb` `.111`. Nothing answers ARP while the cluster is off — do not assign |
| .240–.254 | DHCP pool           | —    | —             | Kea, no static mappings. The `homelab-prod` nodes (VMIDs 100–102, `homelab-prod-control-planes-<id>`) take their leases here, currently `.245–.247` |

> **`192.168.30.10` is a reserved VIP — do not assign it to any host or switch management
> interface.** It is the keepalived/HAProxy virtual IP fronting `paperless.home.rottlr.de`,
> owned by lb1 while the load-balancer stack is powered on (on-demand, see
> [load-balancers.md](load-balancers.md)). The VIP lives only as a secondary address on lb1's
> `eth0`, so when lb1 is off nothing answers ARP for it — which is exactly how the MikroTik
> switch (`sw-01-mt`) came to squat on it and break paperless over HTTPS. Anything reaching
> `.30.10` must go through lb1's HAProxy.

### 192.168.30.110–.119 — K8s LoadBalancer VIPs (prod)

Cilium L2 announcements: per VIP, one node (the Lease holder) answers ARP. LB-IPAM pool
`lb-pool`: `192.168.30.110 – 192.168.30.119`.

| IP   | Service                                                                | Ports            |
| ---- | ---------------------------------------------------------------------- | ---------------- |
| .110 | Cilium Gateway `external` (`*.k8s.home.rottlr.de`)                     | 80, 443          |
| .111 | `garage-s3-lb` — direct S3 path, `s3-direct.garage.k8s.home.rottlr.de` | 3900 (plaintext) |

### 192.168.42.0/24 / 192.168.43.0/24 — temp TV segments

DHCP pools `.10–.250` on both; DNS handed out is the upstream Wingo router
(`192.168.0.254`), unlike the other segments.
