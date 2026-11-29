# Nextcloud

Single-pod stack: mariadb + redis + nextcloud (php-fpm) + nginx + cron +
db-dump sidecars share one pod (localhost networking between them; nginx
serves the static tree and proxies FastCGI to fpm on 9000). External URL:
cloud.khazadum.net (ingress.yaml).

## Constraints

- `strategy: Recreate` + `replicas: 1` is required: mariadb runs on
  a hostPath volume, and `RollingUpdate` deadlocks two pods on the same
  database files.
- mariadb is constrained to `^11` in `renovate.json` (nextcloud support
  matrix). Do not widen it casually: nextcloud major releases dictate the
  supported mariadb line.
- All images are digest-pinned and updated by Renovate
  ([renovate.md](renovate.md)). Never hand-edit digests.

## Running as non-root (de-rooted 2026-11-28)

The whole pod is non-root: nextcloud, nginx and cron run as uid/gid 33
(www-data, the debian fpm image's own user), db-dump as 999. Decision
record below.

- The entrypoint runs as www-data and does not chown: the html tree on
  the host (`/data/crypt/nextcloud/nextcloud`) must stay owned 33:33.
- `REDIS_HOST` is deliberately unset: with it set, the entrypoint writes
  `conf.d/redis-session.ini`, which fails as non-root. Redis session
  storage comes from php-overrides.yaml, the `memcache.*`/`redis`
  settings from config.php.
- Background jobs run in a shell loop (`php -f /var/www/html/cron.php`
  every 5 min, failures logged), not crond — busybox crond cannot run as
  non-root.
- nginx (`nginx:alpine`, digest-pinned) runs with pid/temp paths under
  /tmp, logs on stdout/stderr, and `absolute_redirect off` so redirects
  don't leak the internal :8080 port.
- Service targetPort and the traefik NetworkPolicy port are 8080 (nginx),
  not 80.
- `/.well-known/carddav|caldav` for the primary public host
  (cloud.khazadum.net) is answered by the OPNsense Caddy edge before the
  cluster; the in-pod nginx rules serve the nextcloud./wolkje. aliases.

## De-root record (2026-11-28)

Decision: run everything as uid 33 via the debian fpm image plus an
nginx sidecar, over keeping the apache image as uid 33 with a single
`NET_BIND_SERVICE` capability (rejected: log-dir workarounds and one
capability on the user-data container) or accepting root (rejected:
least hardening on the most exposed app). The official nextcloud helm
chart and all-in-one were evaluated as migration targets and rejected —
neither de-roots by default (both keep a root wrapper or root crond),
the chart wants bitnami-legacy subchart databases instead of our
sidecars and is HTTP-chart-only. They served as the pattern reference:
uid 33 everywhere, cron as a non-root job, an owned nginx config.

Upstream facts the design rests on: the official image's entrypoint
explicitly supports non-root runs (no chown, no su when uid ≠ 0), its
cron script is a root-only busybox crond, and with `REDIS_HOST` set it
writes into root-owned `conf.d` — hence the env is unset and the
session config lives in php-overrides.

Migration performed: operator chowns (`33:33` html tree, `999:999`
dumps), digest resolve for `nextcloud:35.0.3-fpm` and `nginx:alpine`,
manifest edits, one Recreate rollout, verification (uids/gids, occ,
redirects, uploads, cron). Two fixes landed on the way in: the first
nginx.conf missed its `server { }` wrapper, and `absolute_redirect
off` was needed because nginx otherwise absolutizes relative Locations
against the internal :8080. `runAsGroup` (33/999) was added during
verification: k8s defaults the primary gid to 0, which would have
drifted new files off the tree's 33:33 / 999:999 ownership model.

## php-overrides (php-overrides.yaml)

ConfigMap mounted as `/usr/local/etc/php/conf.d/zz-session-override.ini`:

- Redis session storage (`session.save_handler`/`save_path` on the
  pod-local redis): since the de-root this file is the only session
  config (see De-root record above).
- Redis session locking disabled (`redis.session.locking_enabled = 0`):
  the stock image ships `locking_enabled=1` with `lock_retries=-1` and no
  lock_expire (infinite hold), so every parallel request of one user
  serializes on the Redis session lock. The symptom was Nextcloud feeling
  single-threaded per user.
- opcache + APCu headroom (AIO-style values): opcache 256M / 20000 files /
  64 interned strings buffer, APCu 128M + CLI enabled.

The ini is mounted per-file via subPath: ConfigMap edits are NOT picked
up by the running pod — restart the deployment after editing it.

## Readiness probe

The probe execs into `config.php` and fails while `maintenance` mode is on.
A pod stays not-Ready after a failed upgrade instead of serving broken
pages. If the pod is not-Ready after an update, check maintenance mode first:

```sh
kubectl -n nextcloud logs deployment/nextcloud -c nextcloud | tail
```

Clear it via `occ` if stuck (exec into the nextcloud container).

## Database dumps (db-dump sidecar)

- Dumps daily at 02:30 (before the 03:00 restic backup), gzip to
  `/data/crypt/nextcloud/dumps` (`nextcloud-YYYY-MM-DD.sql.gz`), keeps the
  14 most recent.
- The dumps ride the encrypted backup to Proton Drive
  ([backup.md](backup.md)).
- Restore: restic restore the dump, then `mariadb` client import (use the
  restore pod from [backup.md](backup.md)).

## Secrets

`secret.yaml` (SOPS): `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`. Verify by
DATA-key count only. Values are operator-confidential.

## Data on the host

`/data/crypt/nextcloud/{mariadb,redis,nextcloud,dumps}` plus the shared
`/data/crypt/media` volume (same media jellyfin serves, mounted at
`/media`). The mount is declared read-write, but the host tree is owned
by jellyfin (1001:100, mode 0755), so uid 33 can only read — media is
effectively read-only for nextcloud.
