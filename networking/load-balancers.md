# Load Balancers (HAProxy + keepalived) — on-demand

ℹ **This stack is powered on only when it's needed, not run 24/7.** Its sole purpose is
fronting **paperless-ngx**, so `lb1`, `lb2`, and `container1` (the Podman host running
paperless) are normally **stopped** and started on demand — usually just `lb1` alone.
Expect the VIP `192.168.30.10` and `paperless.home.rottlr.de` to be unreachable whenever
those VMs are off; that is normal, not a fault.

`lb2` and the keepalived MASTER/BACKUP failover are kept primarily as a **learning
exercise** — a single `lb1` serves paperless fine on its own. Kubernetes ingress does
**not** depend on any of this; that runs via Cilium L2 announcements + Gateway API
([kubernetes.md](kubernetes.md)). The `.10:6443` K8s API passthrough is **flagged for
removal**. This page documents the stack as configured in `homelab-ansible`.

> ⚠ Because the VIP exists only as a secondary address on `lb1`'s `eth0`, nothing answers
> ARP for `192.168.30.10` while `lb1` is off. Keep that address **reserved** — do not let
> another host or switch borrow it (a MikroTik switch management IP once did, which broke
> paperless over HTTPS; see [ipam.md](ipam.md)).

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
| `talos`      | **192.168.30.10:6443** (TCP)                | roundrobin → old talos1–3 `192.168.30.51–.53:6443` — **dead** since the Omni cutover (no such nodes); remove |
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

This stack predates the Cilium Gateway setup (as do the legacy
`kubernetes-core-services` MetalLB/ingress-nginx manifests). Its only remaining function
is fronting paperless-ngx on `container1`; the `.10:6443` API passthrough points at
nodes that no longer exist and is to be removed. Treat `192.168.30.10–.12` as reserved.
