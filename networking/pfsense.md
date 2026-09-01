# pfSense

Netgate SG-4200 Max, pfSense Plus **26.03.1-RELEASE**, hostname `pfsense.home.rottlr.de`.
Snapshot 2026-07-03 via the read-only REST API v2 (pfSense MCP). pfSense config is **not**
in git — this document is the reference.

Installed packages: `frr` (BGP), `WireGuard`, `Tailscale`, `acme`, `ipsec-profile-wizard`
(unused), `aws-wizard`, Netgate firmware/Nexus. **No HAProxy on pfSense** (HAProxy lives on
the lb VMs, see [load-balancers.md](load-balancers.md)). DHCP backend is **Kea** (not ISC).

## Interfaces and port mapping

Physical NICs `igc0–igc3`; chassis labels are partially inverted vs NIC names:

| Chassis label      | NIC  |
| ------------------ | ---- |
| PORT1WAN           | igc3 |
| PORT2 (VLAN trunk) | igc2 |
| PORT3              | igc1 |
| PORT4              | igc0 |

| pfSense IF | Descr    | Physical/VLAN | IPv4                | IPv6        | Role                                |
| ---------- | -------- | ------------- | ------------------- | ----------- | ----------------------------------- |
| wan        | PORT1WAN | igc3          | DHCP (192.168.0.33) | dhcp6       | Upstream Wingo network (double NAT) |
| lan        | LAN      | igc2.10       | 192.168.10.1/24     | track6(wan) | Physical infra                      |
| opt3       | MGT      | igc2.20       | 192.168.20.1/24     | —           | Management                          |
| opt4       | VM       | igc2.30       | 192.168.30.1/24     | —           | VMs / K8s / CI / BGP                |
| opt5       | IOT_T    | igc2.40       | 192.168.40.1/24     | —           | IoT trusted                         |
| opt6       | IOT_UT   | igc2.41       | 192.168.41.1/24     | —           | IoT untrusted                       |
| opt1       | PORT3    | igc1          | 192.168.43.1/24     | —           | Temp LG Smart TV                    |
| opt2       | PORT4    | igc0          | 192.168.42.1/24     | —           | Temp Wingo TV                       |
| opt7       | ADM_VPN  | tun_wg0       | 192.168.11.1/24     | —           | WireGuard tunnel (deprecated)       |

No bridges. Two auto-created empty interface groups (`WireGuard`, `Tailscale` — "DO NOT
EDIT"). WAN has `blockbogons=true` but `blockpriv=false` (required: the upstream is itself
RFC1918). Only LAN has IPv6 (`track6` from WAN); everything else is IPv4-only.

## Gateways and static routes

- Single WAN gateway `PORT1WAN_DHCP` (+ unused `PORT1WAN_DHCP6`); default gateway =
  automatic selection.
- **No static routes.** (A stale, disabled `192.168.31.0/24 → PORT1WAN_DHCP` route was
  deleted on 2026-07-03 — the K8s VIP routes come exclusively from **BGP**; a static
  fallback via WAN would silently blackhole VIP traffic whenever BGP flaps.)

## Firewall

### Aliases

| Alias                  | Type    | Contents                                  | Meaning                            |
| ---------------------- | ------- | ----------------------------------------- | ---------------------------------- |
| `Admin`                | host    | 192.168.0.2, .3                           | Admin laptops on Wingo network     |
| `wingo_router`         | host    | 192.168.0.254                             | Upstream router                    |
| `private_subnets_ipv4` | network | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | RFC1918 for inter-segment blocking |
| `ci_vip_clients`       | host    | 192.168.30.30, .31, .32                   | GitLab + both runners              |
| `ci_runners`           | host    | 192.168.30.31, .32                        | Runners only                       |

### Floating rules (evaluated first — quick + sloppy)

These two rules are the fix for the hairpin/asymmetric-routing problem
(see [gotchas.md](gotchas.md)). **Never remove or convert to normal interface rules
without a replacement.** Both: Pass / Quick / interface VM(opt4) / direction **any** /
TCP / TCP flags **any** / state type **sloppy**.

| Src              | Dst                | Purpose                                                        |
| ---------------- | ------------------ | -------------------------------------------------------------- |
| `ci_vip_clients` | 192.168.31.10:443  | GitLab + runners → Cilium Gateway VIP (ArgoCD, K8s apps HTTPS) |
| `ci_runners`     | 192.168.31.11:3900 | Runners → Garage S3 direct VIP                                 |

### Per-interface design pattern

Every internal segment follows the same rule pattern, in order:

1. Specific allows (ICMP to gateway, DNS :53 to gateway, service-specific rules)
2. **Block** destination `private_subnets_ipv4` (inter-VLAN isolation)
3. **Pass** to any (internet access)

Segment-specific rules worth knowing:

| Interface       | Notable rules                                                                                                                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WAN             | Pass UDP → wan:51820 (WireGuard, deprecated); pass **192.168.0.0/24 → any** ("Allow all connections from WingoBox Subnet" — this is what makes the Wingo static routes work, and it is deliberately broad)       |
| LAN             | Standard pattern                                                                                                                                                                                                 |
| opt1 (LG TV)    | → `wingo_router`; block private / pass any                                                                                                                                                                       |
| opt2 (Wingo TV) | → `wingo_router`; block private / pass any                                                                                                                                                                       |
| MGT             | Standard pattern                                                                                                                                                                                                 |
| VM (opt4)       | ICMP + DNS to gateway; **TCP → opt4:ip:179 (BGP)**; runners `.31`/`.32` → proxmox `192.168.10.21:8006` + `:22`; packer `192.168.30.2` → proxmox `:8006` (API-only, CI template builds); block private / pass any |
| IOT_T           | Standard pattern                                                                                                                                                                                                 |
| IOT_UT          | → `wingo_router`; block private / pass any — **no** DNS/ICMP allows; most restricted segment                                                                                                                     |
| ADM_VPN (opt7)  | deprecated — → LAN; → MGT gateway; → VM gateway ([vpn.md](vpn.md))                                                                                                                                               |
| Tailscale group | Pass TCP 100.64.0.0/10 → self (WebGUI access)                                                                                                                                                                    |

The specific allow rules correctly precede the private-subnets block on every interface —
no shadowed rules as of this snapshot (the previously shadowed VM-tab CI rules were
deleted 2026-07-03).

## NAT

- Outbound NAT: **automatic** mode, no manual mappings.
- **No port forwards, no 1:1 NAT.** Everything inbound from the internet terminates at the
  Wingo router (double NAT); the only externally initiated path into the homelab is
  Tailscale (outbound-established mesh, see [vpn.md](vpn.md)).

## DHCP (Kea)

DHCP is enabled on only 4 interfaces. LAN, IOT_T, IOT_UT and ADM_VPN have **no DHCP** —
hosts there are static or must be configured manually.

| IF           | Pool                | DNS handed out                 | NTP                          |
| ------------ | ------------------- | ------------------------------ | ---------------------------- |
| opt1 (PORT3) | 192.168.43.10–.250  | 192.168.0.254 (Wingo!)         | —                            |
| opt2 (PORT4) | 192.168.42.10–.250  | 192.168.0.254 (Wingo!)         | —                            |
| opt3 (MGT)   | 192.168.20.240–.254 | 192.168.30.1, 1.1.1.1, 1.0.0.1 | 192.168.30.1, 195.176.26.215 |
| opt4 (VM)    | 192.168.30.240–.254 | 192.168.30.1, 1.1.1.1, 1.0.0.1 | 192.168.30.1, 195.176.26.215 |

Oddities (see [gotchas.md](gotchas.md)): the TV segments get the upstream router as DNS;
MGT hands out the **VM interface's** IP (192.168.30.1) as DNS/NTP rather than its own
gateway (works, since it's the same box, but inconsistent).

Static mappings exist only on opt4: talos1 `bc:24:11:ca:eb:4a` → .51, talos2
`bc:24:11:3b:d0:f4` → .52, talos3 `bc:24:11:84:58:a5` → .53. The Talos nodes actually use
static IPs from their machine config; the mappings are redundant belt-and-braces.

## DNS resolver (Unbound)

- Enabled on all interfaces, **forwarding mode** (not recursive), DNSSEC on, outgoing via
  wan + opt4. TLS cert `pfsense.home.rottlr.de`.
- System DNS servers: 1.1.1.1, 1.0.0.1, 195.186.4.192, 195.186.1.192 (Cloudflare +
  Swisscom); `dnsallowoverride=true`.
- **Zero host overrides, zero domain overrides**, and DHCP-lease registration is off
  (`regdhcp`/`regdhcpstatic` both false). pfSense therefore does **not** answer for any
  `*.home.rottlr.de` name — internal name resolution rides on the public Cloudflare zone.
  See [dns-and-certificates.md](dns-and-certificates.md).

## VPN

Details in [vpn.md](vpn.md). Summary: Tailscale is the active stack (WebGUI reachable
from 100.64.0.0/10; the tailnet is what lets the AWS IDP development environment reach
GitLab). The WireGuard tunnel `tun_wg0` "ADM_VPN" (:51820, 192.168.11.1/24, MTU 1420,
2 road-warrior peers) is **deprecated** — config still present, no longer used.
No OpenVPN, no IPsec.

## Certificates

- WebGUI + Unbound TLS: ACME cert `pfsense.home.rottlr.de`, Let's Encrypt production,
  **DNS-01 via Cloudflare** (`dns_cf`), auto-renew restarts the WebGUI. Valid to
  2026-09-29 at snapshot time.
- Default self-signed GUI cert still present (unused).
- 7 CAs, all Let's Encrypt/ISRG chain intermediates.

## FRR / BGP

FRR is installed with **bgpd running** (ospfd/ripd/bfdd present but stopped).
⚠ The REST API v2 exposes **no FRR endpoints** — ASN, neighbors, and route-maps can only be
inspected via the WebGUI (Services → FRR) or `vtysh`. Documented state (from the WebGUI,
2026-07-03):

- Local ASN **64512**, router-id `192.168.30.1`, on the VM interface.
- Peers: talos1–3 (`192.168.30.51–.53`, ASN **64513**) and mgt1 (`192.168.30.41`,
  ASN **64514**). Sessions are MD5-authenticated (secret in Vault
  `idp/platform/networking/bgp-auth-secret`, synced into the cluster by ESO).
- Firewall rule "pass TCP opt4 net → opt4:ip:179" admits the sessions.

BGP table snapshot:

```text
Network           Next Hop                       Path
192.168.30.0/24   0.0.0.0 (local)
192.168.31.10/32  192.168.30.51/.52/.53 (ECMP)   64513 i   # Cilium Gateway (prod)
192.168.31.11/32  192.168.30.51/.52/.53 (ECMP)   64513 i   # garage-s3-lb
192.168.32.10/32  192.168.30.41                  64514 i   # Cilium Gateway (mgmt)
```

All three prod nodes advertise every VIP (multipath), so VIP reachability survives any
single node failure. The Kubernetes side of BGP is documented in
[kubernetes.md](kubernetes.md).

## Known pfSense-MCP quirks (for future automation)

- `search_firewall_states` `search_term` returns false empties — fetch all states
  (paginate, ~200/page) and filter locally.
- `search_openvpn_servers` errors on its default sort field (harmless; no OpenVPN
  configured).
- Object IDs are array indices and shift after deletions — always re-search before
  update/delete.
