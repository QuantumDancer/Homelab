# Load Balancer (HAProxy) — on-demand

ℹ **`lb1` is powered on only when it's needed, not run 24/7.** It fronts the apps on
`container1` (Podman): paperless-ngx, and Firefly III with its importer. While it is off,
`paperless`, `firefly` and `firefly-import` (all `.home.rottlr.de`) are unreachable; that is
normal, not a fault.

Kubernetes ingress does **not** depend on it; that runs via Cilium L2 announcements +
Gateway API ([kubernetes.md](kubernetes.md)). This page documents the host as configured in
`homelab-ansible`.

There is no failover: the DNS names point straight at `lb1` (VM 311, `192.168.30.11`). A
second load balancer and a keepalived VIP existed until December 2026 and were removed as
not worth maintaining.

## HAProxy (`roles/haproxy/templates/haproxy.cfg.j2`)

| Frontend     | Bind                                        | Backend                                                                       |
| ------------ | ------------------------------------------- | ----------------------------------------------------------------------------- |
| `http_in`    | :80                                         | 301 → HTTPS                                                                   |
| `https_in`   | :443 (TLS, certs dir `/etc/haproxy/certs/`) | by hostname, see below; **no default backend (TODO in file)**                 |
| `stats`      | :8404 (TLS) `/stats`                        | read-only, login from the encrypted file of the group `lb`                    |
| `prometheus` | 127.0.0.1:8405 `/metrics`                   | —                                                                             |

| Hostname                         | Backend                          |
| -------------------------------- | -------------------------------- |
| `paperless.home.rottlr.de`       | `container1 192.168.30.60:8000`  |
| `firefly.home.rottlr.de`         | `container1 192.168.30.60:8081`  |
| `firefly-import.home.rottlr.de`  | `container1 192.168.30.60:8082`  |

HTTPS adds HSTS + X-Frame-Options/X-Content-Type-Options/X-XSS-Protection. TLS policy:
Mozilla intermediate, TLS 1.2+, no session tickets. Extra firewalld ports opened on the
host (`group_vars/lb/haproxy.yml`): 2222 (GitLab SSH), 5050 (GitLab registry), 8000,
8081, 8082 — note that no frontend in the current config template listens on any of them,
only the ports are opened.

## Certificates

certbot with Cloudflare DNS-01 (`roles/certbot/`): one certificate per hostname above, plus
`lb.home.rottlr.de` (+ `lb1`). Deploy hook concatenates `fullchain.pem`+`privkey.pem` into
`/etc/haproxy/certs/<domain>.pem` and reloads HAProxy.
