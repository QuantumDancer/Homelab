# DNS and Certificates

Snapshot 2026-07-03, updated 2026-11-01 (Omni cutover). The short version: **all homelab names live in the public Cloudflare
zone `home.rottlr.de` (unproxied, i.e. private IPs are published publicly), and everything
resolves via public resolvers.** pfSense answers no internal names, and there is no
internal authoritative DNS (a former bind9 has been retired).

## Zones and who writes them

| Zone                     | Authority           | Written by                                                                                                                                                                 | Contents                                                                                                                                                   |
| ------------------------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `home.rottlr.de`         | Cloudflare (public) | Terraform: `terraform-infra/modules/dns-records` (all VMs + static entries from `locals.tf`), `terraform-talos-cluster/dns.tf` (the K8s API VIP only) | `gitlab`, `vault`, `proxmox-01`, `pfsense`, `adm-vpn`, `talos-prod`, `lb*`, `paperless`, … all A records, `proxied=false` |
| `k8s.home.rottlr.de`     | Cloudflare (public) | **external-dns** (prod cluster) from Gateway HTTPRoutes + the `garage-s3-lb` Service                                                                                       | `argocd`, `grafana`, `backstage`, `hubble`, `s3.garage`, `*.s3.garage`, `s3-direct.garage`, …                                                              |

## Resolution paths per client type

| Client                              | Resolver                                         | Notes                                                                                                                                |
| ----------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| VMs (cloud-init / Ansible-managed)  | 1.1.1.1, 1.0.0.1 directly                        | `terraform-infra` cloud-init DNS + `homelab-ansible/roles/common/tasks/dns.yml`; homelab names resolve through **public** Cloudflare |
| Talos nodes                         | 1.1.1.1, 1.0.0.1 (`ResolverConfig` patch `resolver`) | overrides the DHCP-provided `192.168.30.1`, which would answer empty for private names (below)                                  |
| Pods (prod cluster)                 | CoreDNS → node `resolv.conf`                     | stock Corefile, no homelab-specific forward zones                                                                                    |
| DHCP clients on MGT/VM segments     | 192.168.30.1 (pfSense Unbound) + 1.1.1.1/1.0.0.1 | Unbound forwards, but its rebinding protection strips private answers: **empty NOERROR** for `vault`/`gitlab`/`talos-prod`; works only via the 1.1.1.1 fallback |
| DHCP clients on TV segments (42/43) | 192.168.0.254 (Wingo router)                     | inconsistent with the rest                                                                                                           |
| WireGuard clients (deprecated)      | 192.168.11.1 (pfSense Unbound)                   | same: no private `home.rottlr.de` answers                                                                                           |

## Consequences and gotchas

- **Private topology is public**: every internal IP (192.168.x) is published in public
  DNS. Deliberate trade-off for simplicity; be aware of the information disclosure.
- **Internet outage = name outage**: with no internal authoritative resolver in the path,
  losing WAN also loses resolution of `*.home.rottlr.de` (services keep working by IP).
- **pfSense answers nothing locally**, and worse, it hides private answers: Unbound has
  zero host/domain overrides, does not register DHCP leases (`regdhcpstatic=false`), and
  its DNS rebinding protection turns every Cloudflare answer with a 192.168.x address into
  an empty NOERROR. Clients that ask `192.168.30.1` first cannot resolve internal names.
  Fix (open): Unbound `private-domain: "home.rottlr.de"`.
- **bind9 is retired**: it no longer exists. `homelab-ansible/roles/dns` (TSIG dynamic
  updates, master zone) is a leftover of it and can be removed.

## TLS certificates

All certificates are Let's Encrypt via **DNS-01 against Cloudflare** (no HTTP-01 anywhere —
nothing is reachable from the internet). Three independent issuance stacks:

| Where        | Tool                                                                | Certs                                                                                                                                             | Notes                                                                                                                                                                  |
| ------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prod cluster | cert-manager 1.20.3, ClusterIssuer `letsencrypt` (production)       | `external-tls-cert` (ns `gateway`): `k8s.home.rottlr.de`, `*.k8s.home.rottlr.de`, `s3.garage.k8s...`, `*.s3.garage.k8s...`, `*.web.garage.k8s...` | CF token from Vault `idp/platform/cert-manager/cloudflare-api-token`; TODO in `cluster-issuer.yaml`: solver hardcodes Cloudflare, `rottler.io` (Route53) not supported |
| lb1/lb2      | certbot (`homelab-ansible/roles/certbot`)                           | `paperless.home.rottlr.de`, `lb.home.rottlr.de` (+lb1/lb2)                                                                                        | deploy hook concatenates fullchain+key for HAProxy; renewal 2×/day; dormant while LBs are stopped                                                                      |
| pfSense      | ACME package (`dns_cf`)                                             | `pfsense.home.rottlr.de` (WebGUI + Unbound TLS)                                                                                                   | auto-renew restarts WebGUI                                                                                                                                             |

GitLab (`gitlab.home.rottlr.de`) terminates its own TLS on the VM (managed by
`homelab-ansible/roles/gitlab`).
