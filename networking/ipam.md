# IPAM — Address Plan

Snapshot 2026-07-03. Sources: live pfSense config, `terraform-infra/environments/homelab/locals.tf`,
`terraform-talos-cluster/main.tf`, `homelab-ansible/inventories/`, live Proxmox/Kubernetes state.

## Subnets and VLANs

All VLANs are trunked on pfSense port `igc2` (chassis label PORT2) towards the MikroTik
switch. The `192.168.31.0/24` and `192.168.32.0/24` "subnets" are **not** L2 segments —
they exist only as BGP-advertised /32 host routes from the Kubernetes nodes.

| Subnet          | VLAN         | pfSense interface | Name          | Purpose                                                           |
| --------------- | ------------ | ----------------- | ------------- | ----------------------------------------------------------------- |
| 192.168.0.0/24  | — (upstream) | `wan` = igc3      | PORT1WAN      | Wingo router network (client WiFi); pfSense is a DHCP client here |
| 192.168.10.0/24 | 10           | `lan` = igc2.10   | LAN           | Physical infrastructure                                           |
| 192.168.11.0/24 | — (tunnel)   | `opt7` = tun_wg0  | ADM_VPN       | WireGuard admin VPN (**deprecated**)                              |
| 192.168.20.0/24 | 20           | `opt3` = igc2.20  | MGT           | Out-of-band management                                            |
| 192.168.30.0/24 | 30           | `opt4` = igc2.30  | VM            | Proxmox VMs, Kubernetes nodes, CI                                 |
| 192.168.31.0/24 | — (BGP /32s) | —                 | K8s LB (prod) | Cilium LB-IPAM pool `192.168.31.10–.250`, ASN 64513               |
| 192.168.32.0/24 | — (BGP /32s) | —                 | K8s LB (mgmt) | Cilium LB-IPAM pool `192.168.32.10–.250`, ASN 64514               |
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
| 10.96.0.0/12 | Kubernetes Service CIDR (`terraform-talos-cluster/modules/talos/variables.tf`)                                                                                                                     |
| 10.88.0.0/16 | Podman (netavark, rootful) bridge on the GitLab runners, MTU 1500                                                                                                                                  |

## Host assignments

### 192.168.0.0/24 — Wingo router network

| IP     | Host                  | Notes                                                                                      |
| ------ | --------------------- | ------------------------------------------------------------------------------------------ |
| .2, .3 | Admin laptops         | pfSense alias `Admin`; `.2` also whitelisted for GitLab monitoring                         |
| .33    | pfSense WAN           | DHCP-assigned but stable; Cloudflare records `pfsense`/`adm-vpn.home.rottlr.de` point here |
| .254   | Wingo/Swisscom router | pfSense alias `wingo_router`; has static routes for the 10/20/30 nets via pfSense          |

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
| .240–.254 | DHCP pool (Kea)                                                          |

`sw-01-mt` is a pure L2 switch and carries a **single** management IP here, with its
default gateway set to `192.168.20.1`. It previously had stray management addresses on
VLAN 10 (`.10.10`) and VLAN 30 (`.30.10`) as well; the VLAN 30 one collided with the
paperless VIP (see below) and the multi-homing broke off-subnet access, so management was
consolidated onto this VLAN. A managed switch should hold one management IP whose VLAN
matches its default gateway.

### 192.168.30.0/24 — VM (VLAN 30)

VM state as of 2026-07-03 from live Proxmox. Gateway for all VMs is `192.168.30.1`;
IPs are static via Proxmox cloud-init (`terraform-infra/modules/proxmox-vm`), and for
Talos additionally pinned in the machine config.

| IP        | Host                | VMID | State         | Role                                                                                                                                                                           |
| --------- | ------------------- | ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| .1        | pfSense (opt4 "VM") | —    | —             | Gateway, BGP peer, DNS                                                                                                                                                         |
| .2        | packer              | 302  | running       | Packer builder; shell-executor GitLab runner building the RHEL 9 template (`packer-vm-template` CI, main-only)                                                                 |
| .10       | keepalived VIP      | —    | on-demand     | **Reserved** — HAProxy VIP for paperless-ngx (`paperless.home.rottlr.de`), held by lb1; :6443 K8s API passthrough flagged for removal ([load-balancers.md](load-balancers.md)) |
| .11       | lb1                 | 311  | **stopped**   | HAProxy MASTER                                                                                                                                                                 |
| .12       | lb2                 | 312  | **stopped**   | HAProxy BACKUP                                                                                                                                                                 |
| .21       | vault1              | 321  | running       | HashiCorp Vault (:8200)                                                                                                                                                        |
| .30       | gitlab1             | 330  | running       | GitLab CE + registry (:5050), SSH :2222                                                                                                                                        |
| .31       | gitlab-runner1      | 331  | running       | CI runner (rootful Podman)                                                                                                                                                     |
| .32       | gitlab-runner2      | 332  | running       | CI runner (rootful Podman)                                                                                                                                                     |
| .40       | mgmt K8s API VIP    | —    | virtual       | Talos VIP, `talos-mgt.home.rottlr.de:6443`                                                                                                                                     |
| .41       | mgt1                | 341  | running       | Management Talos cluster (single control plane, BGP ASN 64514)                                                                                                                 |
| .50       | prod K8s API VIP    | —    | virtual       | Talos VIP, `talos-prod.home.rottlr.de:6443`                                                                                                                                    |
| .51       | talos1              | 351  | running       | Prod Talos control plane (workloads schedulable)                                                                                                                               |
| .52       | talos2              | 352  | running       | Prod Talos control plane                                                                                                                                                       |
| .53       | talos3              | 353  | running       | Prod Talos control plane                                                                                                                                                       |
| .60       | container1          | 360  | stopped       | Podman host (paperless-ngx)                                                                                                                                                    |
| .70       | dev1                | 370  | running       | Dev VM (AI agents in tmux; non-sudo `dev` user, PortableDevSetup bootstrap)                                                                                                    |
| .240–.254 | DHCP pool           | —    | —             | Kea; static mappings exist for talos1–3 (belt-and-braces, they use static IPs anyway)                                                                                          |
| 1351–1353 | talos\*-data VMs    |      | never started | Disk-holder VMs (`vm_id + 1000` convention)                                                                                                                                    |

> **`192.168.30.10` is a reserved VIP — do not assign it to any host or switch management
> interface.** It is the keepalived/HAProxy virtual IP fronting `paperless.home.rottlr.de`,
> owned by lb1 while the load-balancer stack is powered on (on-demand, see
> [load-balancers.md](load-balancers.md)). The VIP lives only as a secondary address on lb1's
> `eth0`, so when lb1 is off nothing answers ARP for it — which is exactly how the MikroTik
> switch (`sw-01-mt`) came to squat on it and break paperless over HTTPS. Anything reaching
> `.30.10` must go through lb1's HAProxy.

### 192.168.31.0/24 — K8s LoadBalancer VIPs (prod)

BGP-advertised /32s from talos1–3 (ECMP across all three next-hops on pfSense).
LB-IPAM pool: `192.168.31.10 – 192.168.31.250`.

| IP  | Service                                                                | Ports            |
| --- | ---------------------------------------------------------------------- | ---------------- |
| .10 | Cilium Gateway `external` (`*.k8s.home.rottlr.de`)                     | 80, 443          |
| .11 | `garage-s3-lb` — direct S3 path, `s3-direct.garage.k8s.home.rottlr.de` | 3900 (plaintext) |

### 192.168.32.0/24 — K8s LoadBalancer VIPs (management)

BGP-advertised /32s from mgt1. LB-IPAM pool: `192.168.32.10 – 192.168.32.250`.

| IP  | Service                                                                         |
| --- | ------------------------------------------------------------------------------- |
| .10 | Cilium Gateway (`*.k8s-mgt.home.rottlr.de`, e.g. `flux.k8s-mgt.home.rottlr.de`) |

### 192.168.42.0/24 / 192.168.43.0/24 — temp TV segments

DHCP pools `.10–.250` on both; DNS handed out is the upstream Wingo router
(`192.168.0.254`), unlike the other segments.
