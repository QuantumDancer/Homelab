# pfSense

Netgate SG-4200 Max, pfSense Plus **26.03.1-RELEASE**, hostname `pfsense.home.rottlr.de`.
Snapshot 2026-07-03 via the read-only REST API v2 (pfSense MCP), updated 2026-11-01 for
the Omni cutover (BGP, hairpin rules and Talos DHCP mappings removed). pfSense config is **not**
in git — this document is the reference.

Installed packages: `WireGuard`, `Tailscale`, `acme`, `ipsec-profile-wizard`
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
| opt4       | VM       | igc2.30       | 192.168.30.1/24     | —           | VMs / K8s / CI                      |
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
- **No static routes, no dynamic routing.** The K8s VIPs are on-link in VLAN 30 (Cilium
  L2 announcements), so pfSense needs no route for them. (Until 2026-11-01 they were BGP
  /32s in `192.168.31.0/24`, learned via FRR.)

## Firewall

### Aliases

| Alias                  | Type    | Contents                                  | Meaning                            |
| ---------------------- | ------- | ----------------------------------------- | ---------------------------------- |
| `Admin`                | host    | 192.168.0.2, .3                           | Admin laptops on Wingo network     |
| `wingo_router`         | host    | 192.168.0.254                             | Upstream router                    |
| `private_subnets_ipv4` | network | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | RFC1918 for inter-segment blocking |

### Floating rules

None. The two hairpin rules (`… [hairpin sloppy]`, aliases `k8s_vip_clients` and
`ci_runners`) that the BGP-routed VIPs needed were removed with the cutover, together
with their aliases ([gotchas.md](gotchas.md) has the history).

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
| VM (opt4)       | ICMP + DNS to gateway; runners `.31`/`.32` → proxmox `192.168.10.21:8006` + `:22`; packer `192.168.30.2` → proxmox `:8006` (API-only, CI template builds); `container1` `.60` → proxmox `:8006` ("Omni infra provider (container1) -> Proxmox (HTTPS)"); block private / pass any |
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

No static mappings. The Omni-built Kubernetes nodes take dynamic leases from the opt4
pool (the old `talos1–3` mappings were removed with the cutover). The Cilium LB pool
`.110–.119` is outside the pool.

Kea hands out `192.168.30.1` as first DNS server on opt4, and Unbound answers empty for
private `home.rottlr.de` names (below), so the Talos nodes override their resolvers with
a `ResolverConfig` patch ([gotchas.md](gotchas.md)).

## DNS resolver (Unbound)

- Enabled on all interfaces, **forwarding mode** (not recursive), DNSSEC on, outgoing via
  wan + opt4. TLS cert `pfsense.home.rottlr.de`.
- System DNS servers: 1.1.1.1, 1.0.0.1, 195.186.4.192, 195.186.1.192 (Cloudflare +
  Swisscom); `dnsallowoverride=true`.
- **Zero host overrides, zero domain overrides**, and DHCP-lease registration is off
  (`regdhcp`/`regdhcpstatic` both false). pfSense therefore does **not** answer for any
  `*.home.rottlr.de` name — internal name resolution rides on the public Cloudflare zone.
- DNS rebinding protection is on and `home.rottlr.de` is not a `private-domain`, so
  forwarded answers with private IPs are stripped: clients asking Unbound get an **empty
  NOERROR** for `vault`, `gitlab`, `talos-prod`, ... Fix (open): `private-domain:
  "home.rottlr.de"` in the custom options.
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

Not used since the 2026-11-01 cutover: the BGP neighbours (`talos1–3`, `.51–.53`, ASN
64513) and the `opt4:ip:179` rule are deleted, and the `frr` package is uninstalled (the
"Enable FRR" switch alone stopped only `watchfrr`, leaving `bgpd`/`zebra`/`staticd`/
`mgmtd` running). Local ASN was 64512. The Vault secret
`idp/platform/networking/bgp-auth-secret` is gone too.

## Known pfSense-MCP quirks (for future automation)

- `search_firewall_states` `search_term` returns false empties — fetch all states
  (paginate, ~200/page) and filter locally.
- `search_openvpn_servers` errors on its default sort field (harmless; no OpenVPN
  configured).
- Object IDs are array indices and shift after deletions — always re-search before
  update/delete.
