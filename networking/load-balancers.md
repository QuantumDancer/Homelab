# Load Balancers (HAProxy + keepalived) — currently dormant

⚠ **State as of 2026-07-03: `lb1` and `lb2` VMs are stopped.** The VIP
`192.168.30.10` and everything behind it is down. The stack's only remaining purpose is
fronting **paperless-ngx** on `container1` (also currently stopped); Kubernetes ingress
does **not** depend on it — that runs via Cilium BGP + Gateway API
([kubernetes.md](kubernetes.md)). The `.10:6443` K8s API passthrough is **flagged for
removal**. This page documents the stack as configured in `homelab-ansible`.

## Layout

| Host         | IP               | Role                                           |
| ------------ | ---------------- | ---------------------------------------------- |
| lb1 (VM 311) | 192.168.30.11    | keepalived MASTER (prio 100)                   |
| lb2 (VM 312) | 192.168.30.12    | keepalived BACKUP (prio 99)                    |
| VIP          | 192.168.30.10/24 | `virtual_router_id 1`, instance `VI_1` on eth0 |

Failover: VRRP advert interval 1 s, auth PASS; `check_haproxy` script
(`systemctl is-active haproxy`) every 2 s, weight +2, fall 2 / rise 3.
Sources: `homelab-ansible/roles/keepalived/`, `inventories/group_vars/lb/keepalived.yml`.

## HAProxy (`roles/haproxy/templates/haproxy.cfg.j2`)

| Frontend     | Bind                                        | Backend                                                                                                      |
| ------------ | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `http_in`    | :80                                         | 301 → HTTPS                                                                                                  |
| `https_in`   | :443 (TLS, certs dir `/etc/haproxy/certs/`) | ACL `paperless.home.rottlr.de` → `container1 192.168.30.60:8000`; **no default backend (TODO in file)**      |
| `talos`      | **192.168.30.10:6443** (TCP)                | roundrobin → talos1–3 `192.168.30.51–.53:6443` — redundant with the Talos VIP `.50`; **flagged for removal** |
| `stats`      | :8404 (TLS) `/stats`                        | ⚠ auth `admin:admin` — flagged "Change this!" in the template                                                |
| `prometheus` | 127.0.0.1:8405 `/metrics`                   | —                                                                                                            |

HTTPS adds HSTS + X-Frame-Options/X-Content-Type-Options/X-XSS-Protection. TLS policy:
Mozilla intermediate, TLS 1.2+, no session tickets. Extra firewalld ports opened on the
LBs (`group_vars/lb/haproxy.yml`): 2222 (GitLab SSH), 5050 (GitLab registry), 6443, 8000 —
note the 2222/5050 frontends are not present in the current config template, only the
ports are opened.

## Certificates

certbot with Cloudflare DNS-01 (`roles/certbot/`): `paperless.home.rottlr.de`,
`lb.home.rottlr.de` (+ per-host names). Deploy hook concatenates
`fullchain.pem`+`privkey.pem` into `/etc/haproxy/certs/<domain>.pem` and reloads HAProxy.

## Relationship to the rest of the network

This stack predates the Cilium BGP/Gateway setup (as do the legacy
`kubernetes-core-services` MetalLB/ingress-nginx manifests). Its only remaining function
is fronting paperless-ngx on `container1`; the `.10:6443` API passthrough is redundant
with the Talos VIP `.50` and flagged for removal. Treat `192.168.30.10–.12` as reserved.
