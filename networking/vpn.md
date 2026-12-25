# VPN

**Tailscale is the only VPN stack.** The former WireGuard `ADM_VPN` was uninstalled on
2026-11-01, and its rules, interface and tunnel config were removed on 2026-12-24. No OpenVPN, no IPsec.

## Tailscale

Purpose: remote access to the homelab, through pfSense.

- `gitlab1` is **not on the tailnet any more**: Tailscale was removed there on 2026-12-25. It
  connected the AWS development environment of the IDP to GitLab. That environment is torn
  down and the IDP is archived, but its Terraform code (`modules/bootstrap` in
  `idp/platform/idp-terraform-aws-infra`) still expects GitLab on the tailnet. Bringing it
  back needs a new way to reach GitLab first.
- pfSense runs the Tailscale package; the only firewall integration is a rule
  allowing TCP from `100.64.0.0/10` to pfSense itself ("Allow pfSense WebGUI access from
  Tailscale network") — a secondary/emergency management path.

Because Tailscale establishes connections outbound, this works despite the double NAT
(no port forwards exist anywhere).

## pfSense as subnet router

pfSense advertises `192.168.30.0/24` (VLAN 30) to the tailnet and offers itself as an
exit node; the former BGP VIP range `192.168.31.0/24` was dropped from the advertised
routes on 2026-11-01. These settings are not exposed via the pfSense REST API — check
_VPN → Tailscale_ in the WebGUI.

- **WebGUI over Tailscale**: `pfsense.home.rottlr.de` points at the VM-segment gateway
  `192.168.30.1` (since 2026-12-24), not the WAN address `192.168.0.33`, because only
  `192.168.30.0/24` is routed through the tailnet. The Tailscale rule passes TCP only,
  so `ping` to pfSense over the tailnet fails while HTTPS/SSH work.
- **Accept-routes on the home LAN**: a Linux client with `--accept-routes` sends
  `192.168.30.0/24` through Tailscale (routing table 52) even at home, ahead of the
  Wingo static route. If pfSense's `tailscaled` is down, VLAN 30 (GitLab, Vault, the
  cluster) is unreachable from that client although the Wingo route is fine. Run
  Tailscale only when away, or turn `--accept-routes` off at home.
- **Package updates leave `tailscaled` stopped**: after updating the Tailscale package
  on pfSense, start the service under _Status → Services_ and check
  `tailscale ping pfsense` from a client.
