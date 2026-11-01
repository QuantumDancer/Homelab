# VPN

**Tailscale is the only VPN stack.** The former WireGuard `ADM_VPN` was uninstalled on
2026-11-01. No OpenVPN, no IPsec.

## Tailscale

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
(no port forwards exist anywhere).

## pfSense as subnet router

pfSense advertises `192.168.30.0/24` (VLAN 30) to the tailnet and offers itself as an
exit node; the former BGP VIP range `192.168.31.0/24` was dropped from the advertised
routes on 2026-11-01. These settings are not exposed via the pfSense REST API — check
_VPN → Tailscale_ in the WebGUI.

- **Accept-routes on the home LAN**: a Linux client with `--accept-routes` sends
  `192.168.30.0/24` through Tailscale (routing table 52) even at home, ahead of the
  Wingo static route. If pfSense's `tailscaled` is down, VLAN 30 (GitLab, Vault, the
  cluster) is unreachable from that client although the Wingo route is fine. Run
  Tailscale only when away, or turn `--accept-routes` off at home.
- **Package updates leave `tailscaled` stopped**: after updating the Tailscale package
  on pfSense, start the service under _Status → Services_ and check
  `tailscale ping pfsense` from a client.
