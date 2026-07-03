# VPN

**Tailscale is the active VPN stack.** The WireGuard `ADM_VPN` is **deprecated** — its
config is still present on pfSense but it is no longer used. No OpenVPN, no IPsec.

## Tailscale (active)

Purpose: connect the **AWS development environment of the IDP** to the homelab GitLab.
Setup (see `/home/benjamin/Code/IDP/Platform/terraform-aws-infra/modules/bootstrap`):

- The GitLab server (`gitlab1`) is a node on the tailnet with a `100.x` address.
- The AWS EKS dev cluster runs the **Tailscale operator**
  (`modules/bootstrap/tailscale.tf`) plus a small `tailscale-config` chart that creates a
  **ProxyClass** and a **GitLab egress Service** annotated with
  `tailscale.com/tailnet-ip: <GitLab tailnet IP>` — the operator spawns a proxy pod that
  joins the tailnet, so in-cluster workloads reach GitLab through a regular
  Kubernetes Service.
- pfSense also runs the Tailscale package; the only firewall integration is a rule
  allowing TCP from `100.64.0.0/10` to pfSense itself ("Allow pfSense WebGUI access from
  Tailscale network") — a secondary/emergency management path.

Because Tailscale establishes connections outbound, this works despite the double NAT
(no port forwards exist anywhere). Advertised subnet routes / exit-node settings are not
exposed via the pfSense REST API — check _VPN → Tailscale_ in the WebGUI if needed.

## WireGuard — ADM_VPN (deprecated)

Kept for reference in case it is revived; the tunnel, peers, and firewall rules still
exist on pfSense. Its original purpose (admin access to the homelab from the Wingo
network) is covered by the Wingo static routes and Tailscale.

### Server (pfSense)

| Item              | Value                                                                                                                                                                   |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tunnel            | `tun_wg0`, assigned as interface `opt7` "ADM_VPN"                                                                                                                       |
| Tunnel address    | 192.168.11.1/24                                                                                                                                                         |
| Listen port       | 51820 (UDP; WAN firewall rule passes it)                                                                                                                                |
| MTU               | 1420                                                                                                                                                                    |
| Endpoint          | `adm-vpn.home.rottlr.de:51820` (→ pfSense WAN 192.168.0.33 — only reachable from the Wingo network; no port forward on the Wingo router, so **not** internet-reachable) |
| Server public key | `ImfgVQ8rkwSqKGIieFaonCgC9Av6a9T4N02AJIxk/Ds=`                                                                                                                          |
| DNS for clients   | 192.168.11.1 (Unbound)                                                                                                                                                  |

Peers (road-warrior style — no endpoint/keepalive on the server side, pre-shared keys):

| Peer               | Allowed IP      |
| ------------------ | --------------- |
| Framework (home)   | 192.168.11.2/32 |
| Google Pixel 7 Pro | 192.168.11.3/32 |

Firewall (opt7): pass to LAN; pass to MGT and VM. As read via the API the MGT/VM rule
destinations appear to be the **interface addresses** (`opt3:ip` / `opt4:ip`), not the
subnets — if this is ever revived and clients should reach hosts (not just gateways) on
192.168.20/30.0/24, widen these rules. The K8s VIP ranges (`192.168.31/32.0/24`) were
never part of the client AllowedIPs or the opt7 rules.

### Adding a client (historical)

Config generation used <https://www.wireguardconfig.com/> with: CIDR `192.168.11.0/24`,
allowed IPs `192.168.11.0/24, 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24`,
endpoint `adm-vpn.home.rottlr.de:51820`, DNS `192.168.11.1`. On pfSense: add a peer to
the ADM_VPN tunnel with the client's public key + pre-shared key, allowed IPs = the
client's /32.

```ini
# /etc/wireguard/homelab-adm.conf
[Interface]
Address = 192.168.11.X/24
PrivateKey = <client private key>
DNS = 192.168.11.1

[Peer]
PublicKey = ImfgVQ8rkwSqKGIieFaonCgC9Av6a9T4N02AJIxk/Ds=
PresharedKey = <psk>
AllowedIPs = 192.168.11.0/24,192.168.10.0/24,192.168.20.0/24,192.168.30.0/24
Endpoint = adm-vpn.home.rottlr.de:51820
```

```console
$ sudo dnf install wireguard-tools
$ wg-quick up homelab-adm
$ wg-quick down homelab-adm
```

Phone: WireGuard app, import via QR code.
