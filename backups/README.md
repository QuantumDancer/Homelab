# Homelab Backups

Backup strategy for critical services. Snapshot date: **2026-07-10**, compiled from the
live systems (gitlab1, container1, proxmox-01) and `homelab-ansible` (commit `b945546`,
role `restic_backup`).

Everything lands on a **1 TB Hetzner Storage Box** (extendable). Account and sub-account
names are treated as secrets (half of a credential pair) and live only in the ansible-vault
file — this document refers to them as `<main>`, `<sub1>`, `<sub2>`, `<sub3>`.

## Strategy: two layers

| Layer                           | What                                                  | Tool                                                 | Cadence                               | Retention                      | Protects against                                                         |
| ------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- | ------------------------------------- | ------------------------------ | ------------------------------------------------------------------------ |
| 1 — application (primary)       | GitLab data + config, Paperless documents + metadata  | restic over SFTP (port 23), encrypted + deduplicated | daily (GitLab 02:00, Paperless 03:00) | 7 daily / 4 weekly / 3 monthly | data loss, bad migrations, accidental deletion — application-consistent  |
| 2 — full VM (disaster recovery) | gitlab1 (VMID 330), container1 (VMID 360) disk images | Proxmox vzdump → CIFS mount                          | weekly (Sat 04:00)                    | keep-last 4                    | host/disk loss; fast "restore VM, boot" recovery — crash-consistent only |

Both layers tolerate the Proxmox host being **powered off irregularly**: the restic jobs
are systemd timers with `Persistent=true` (missed runs fire shortly after next boot) and
the vzdump job has `repeat-missed` enabled. restic retention is snapshot-based, not
schedule-based, so irregular run times don't skew it.

**Proxmox Backup Server was deliberately ruled out**: a PBS datastore on a WAN-mounted
Storage Box (CIFS/SSHFS) is unsupported and known to hang during garbage collection; the
working PBS+Hetzner pattern needs an always-on PBS VPS at Hetzner, which isn't worth it
for two VMs.

```mermaid
graph LR
    subgraph proxmox-01
        gitlab1["gitlab1 (VMID 330)<br/>GitLab omnibus"]
        container1["container1 (VMID 360)<br/>Paperless-NGX (rootless podman)"]
        pve["PVE vzdump job<br/>sat 04:00, zstd, keep-last 4"]
    end
    subgraph "Hetzner Storage Box (1 TB)"
        r1["&lt;sub1&gt; · restic repo gitlab"]
        r2["&lt;sub2&gt; · restic repo paperless"]
        r3["&lt;sub3&gt; · vzdump images (CIFS)"]
    end
    gitlab1 -->|"restic sftp, daily 02:00"| r1
    container1 -->|"restic sftp, daily 03:00"| r2
    pve -->|"CIFS (SMB 445)"| r3
```

## Storage Box layout

One **sub-account per consumer**, each chrooted to its own directory with its own
credential, so a compromised host can only reach its own backups:

| Sub-account | Home                 | Auth                            | Used by                               |
| ----------- | -------------------- | ------------------------------- | ------------------------------------- |
| `<sub1>`    | `/backups/gitlab`    | SSH key (ed25519)               | gitlab1 (restic repo `restic`)        |
| `<sub2>`    | `/backups/paperless` | SSH key (ed25519)               | container1 (restic repo `restic`)     |
| `<sub3>`    | `/backups/proxmox`   | password (CIFS has no key auth) | proxmox-01 (PVE storage `storagebox`) |

The quota is shared box-wide across sub-accounts. Weekly full VM images dominate usage —
see [Capacity](#capacity).

## Capacity

Measured 2026-07-11, after the first automatic vzdump run and two restic snapshots per repo.
**Steady-state usage is ~150 GB of the 1 TB box (~15%).**

| Consumer          | Per unit                                     | Retention    | Steady state |
| ----------------- | -------------------------------------------- | ------------ | ------------ |
| vzdump (`<sub3>`) | 34 GB / run (gitlab1 27.05 + container1 7.0) | keep-last 4  | **~140 GiB** |
| restic gitlab     | repo 634 MB @ 2 snapshots                    | 7d / 4w / 3m | ~5 GB        |
| restic paperless  | repo 96 MB @ 2 snapshots                     | 7d / 4w / 3m | < 1 GB       |

The VM images are the entire budget; the restic repos are rounding errors, because restic
dedupes and each daily snapshot only adds the day's churn (the gitlab repo holds a ~975 MiB
first snapshot in 634 MB compressed).

**The number that moves is the vzdump size, and it tracks real disk usage inside the VMs,
not their provisioned size.** gitlab1 is allocated 150 GB but only ~40 GB is non-zero
(the last run reported 73% zero data; container1, 76%), and zstd compresses the remainder
~1.5:1. If GitLab ever fills its 100 GB data disk, its archive grows to roughly 50–60 GB
and the four retained copies to ~250 GB — still fine, but headroom is a function of GitLab's
growth rather than a fixed margin. Re-check this table if `du -sh` on `<sub3>` passes ~300 GB.

## Layer 1: restic (Ansible role `restic_backup`)

Generic job-driven role in `homelab-ansible`; jobs are defined in
`inventories/group_vars/gitlab/backup.yml` and
`inventories/host_vars/container1.home.rottlr.de/backup.yml`, wired into `playbooks/gitlab.yml`
and `playbooks/container.yml` under the `backup` tag. Per job it deploys: SSH key + a
`Host` alias in the job user's `~/.ssh/config`, repo password file, env file, a
`restic-<job>` CLI wrapper, the backup script, and a systemd service+timer
(`RandomizedDelaySec=15m`). Backup script flow: init repo once → service-specific
`pre_commands` → `restic backup` → `restic forget --prune` (7d/4w/3m) → `post_commands`.
`set -euo pipefail`: a failing dump aborts before a partial snapshot is taken.

### GitLab job (root, system-scoped timer, 02:00)

- `gitlab-backup create SKIP=registry,artifacts STRATEGY=copy CRON=1` — registry images
  and CI artifacts are excluded because all projects are GitOps/reproducible.
- `gitlab-ctl backup-etc` — captures `/etc/gitlab` including **`gitlab-secrets.json`**,
  without which a restored data backup loses CI variables and 2FA. Storing it in the same
  (encrypted) restic repo is an accepted trade-off vs. GitLab's "separate locations" advice.
- restic paths: `/var/opt/gitlab/backups` + `/etc/gitlab/config_backup`; local staging is
  pruned after 2 days (`backup_keep_time`, and a `find -delete` post-command for the
  config archives, which have no retention of their own).
- First snapshot: ~975 MiB.

### Paperless job (rootless `paperless-ngx` user, user-scoped timer, 03:00)

- `podman exec paperless-ngx-webserver document_exporter ../export --delete
--no-progress-bar` — exports documents, metadata and DB content in a database-agnostic,
  version-tolerant format into the bind mount `/var/lib/paperless-ngx/data/export`.
- Then `podman unshare chown -R root:root` on the export dir — see gotchas.
- restic path: `/var/lib/paperless-ngx/data/export`. First snapshot: ~106 MiB.
- The exporter warns "sensitive fields will be in plaintext" (password hashes etc.);
  acceptable because the restic repository itself is encrypted. Don't copy the raw export
  dir elsewhere.

### Secrets

All in `homelab-ansible` → `inventories/group_vars/all/ansible_vault.yml`: repo passwords,
SSH private keys, Storage Box hostname and sub-account usernames
(`restic_backup_storagebox_host`, `restic_{gitlab,paperless}_storagebox_user`, …).
**The restic repo passwords are the backup of last resort — losing the vault password file
(`~/.ansible-vault-pass`) means losing access to all restic backups.** Keep an offline copy.

## Layer 2: Proxmox vzdump

Configured **directly on proxmox-01** (via `pvesm`/`pvesh`), _not_ managed by any repo:

- Storage: `pvesm add cifs storagebox --server <main>.your-storagebox.de --share <sub3>
--username <sub3> --content backup --smbversion 3` (password in `/etc/pve/priv/`).
- Job: `sat 04:00`, VMIDs `330,360`, snapshot mode, zstd, `keep-last=4`, `repeat-missed=1`.
- Snapshot mode = **crash-consistent**, not application-consistent — GitLab's Postgres may
  need recovery on boot from such an image. That's why restic is the primary layer; the
  VM images are for fast disaster recovery of OS + config.
- Run history: PVE UI → Datacenter → Backup, or `/var/log/vzdump/qemu-<vmid>.log`.

## Restore

### GitLab

1. Provision a VM with the **same GitLab version** as the backup (tarball name contains
   the version; `gitlab-backup restore` refuses mismatches). `playbooks/gitlab.yml` installs
   the host, or restore the vzdump image for speed.
2. Pull the snapshot: `restic-gitlab restore latest --target /` (or restore to a temp dir
   and copy). Unpack the config archive from `/etc/gitlab/config_backup/` over `/etc/gitlab/`
   — `gitlab-secrets.json` must be in place **before** the data restore.
3. `gitlab-ctl reconfigure`, stop `puma`/`sidekiq`, then
   `gitlab-backup restore BACKUP=<timestamp>`, `gitlab-ctl restart`,
   `gitlab-rake gitlab:check SANITIZE=true`.
4. Empty the image cache (dependency proxy): the backup has the list of its images, but not
   the images. In the group that holds the cache → _Operate → Dependency Proxy_ → **Clear
   cache**. This only marks the images. A minute later, delete them on gitlab1:

   ```bash
   sudo gitlab-rails runner 'DependencyProxy::CleanupDependencyProxyWorker.new.perform'
   ```

   Repeat that if the page still lists images. This comes from GitLab's code for 19.7.0,
   nobody has tried it yet.

### Paperless

1. Fresh Paperless via `playbooks/container.yml` (role `paperless_ngx`).
2. `sudo -u paperless-ngx /var/lib/paperless-ngx/.local/bin/restic-paperless restore latest
--target /` → export lands back in `~/data/export`.
3. `podman exec paperless-ngx-webserver document_importer ../export`.

### Full VM

PVE UI → storage `storagebox` → backup → Restore (or `qmrestore`). Remember the images are
a week old at worst; replay the newer restic snapshot on top afterwards.

**A restore drill has not been performed yet** — do one before trusting this setup.

## Operations cheat sheet

```bash
# gitlab1 (as root)
systemctl start restic-backup-gitlab.service   # manual run
/usr/local/bin/restic-gitlab snapshots         # list restore points

# container1 (paperless-ngx has no login shell — plain sudo -u, not -iu)
sudo -u paperless-ngx XDG_RUNTIME_DIR=/run/user/$(id -u paperless-ngx) \
    systemctl --user start restic-backup-paperless.service
sudo -u paperless-ngx /var/lib/paperless-ngx/.local/bin/restic-paperless snapshots

# timers / logs
systemctl list-timers 'restic-*'               # (--user variant on container1)
journalctl -u restic-backup-gitlab.service     # (--user -u ... on container1)
```

## Gotchas

- **systemd services have no `$HOME`** — restic can't locate its default cache and dies
  with "neither $XDG_CACHE_HOME nor $HOME are defined". `RESTIC_CACHE_DIR` is pinned in
  each job's env file. (ssh is unaffected: it resolves `~/.ssh` via passwd, not `$HOME`.)
- **Rootless podman subuids**: the Paperless exporter writes files owned by container
  subuids that the host user cannot read; the `podman unshare chown` pre-command remaps
  them. Removing it silently produces empty snapshots (restic exits 3, files: 0).
- **Host keys are TOFU**: Hetzner doesn't publish Storage Box host keys, so ssh_config uses
  `StrictHostKeyChecking accept-new` — first contact pins the key.
- `/usr/local/bin` is not in sudo's `secure_path` on RHEL — use the full path for
  `restic-gitlab` in non-login contexts.
- restic `forget --keep-daily` keeps the **last snapshot per day**, so a failed/partial
  snapshot earlier the same day is pruned automatically once a good one exists.

## Not backed up (deliberately, for now)

- **Vault (vault1)**: raft snapshots not yet automated; config and secrets fully
  reproducible from `terraform-talos-cluster`
- GitLab runners, load balancers, media, packer: fully reproducible from
  `homelab-ansible`/`homelab-terraform`.
- Kubernetes clusters: GitOps-managed (ArgoCD); persistent volumes are out of scope here.

## Future work

- Failure alerting: restic job logs already flow via Alloy → Grafana Cloud; add an
  absence/error alert (or healthchecks-style dead-man pings).
- Restore drill for all three paths.
- Vault raft snapshot job (could reuse the `restic_backup` role with a `pre_command`).
