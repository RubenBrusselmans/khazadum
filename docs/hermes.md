# Hermes

hermes-agent gateway (nousresearch/hermes-agent image, `latest@sha256:`
pinned, updated by Renovate, see [renovate.md](renovate.md)). Consumers:
openwebui talks to the gateway API server on 8642
(`allow-openwebui-api` NetworkPolicy), and the operator talks to the
agent through Matrix/Element (see below). De-rooted 2026-11-29 — the
dashboard and the traefik ingress were removed in the same change.

## Matrix platform

The Matrix adapter runs in-process inside the gateway (`hermes gateway
run`); the operator talks to it from Element. It is configured entirely
by `MATRIX_*` keys (homeserver, access token, user id, E2EE recovery
key, allowed users) in `/opt/data/.env` on the data volume — no k8s
secret, nothing in the Deployment. The E2EE crypto store lives at
`/opt/data/platforms/matrix/store`. The connection is outbound to the
homeserver, so the default-deny-ingress NetworkPolicy (ingress-only)
and the 2026-11-29 ingress removal don't touch it; the adapter's files
are all 10000-owned and survive the de-root as-is.

## Constraints

- `strategy: Recreate` + `replicas: 1` — hostPath volume at
  `/data/crypt/hermes` (mounted at `/opt/data`).
- `runAsUser`/`runAsGroup` must stay 10000: the image's bootstrap script
  hard-rejects any non-root uid other than the baked `hermes` uid
  (10000). The data tree is owned 10000:10000.
- The container carries the full hardening (`allowPrivilegeEscalation:
  false`, `capabilities: drop: [ALL]`); nothing it runs needs caps.

## De-root record (2026-11-29)

The stock image is s6-overlay based, `USER root`, with no rootless
variant. The image itself ships a supported non-s6 path:
`entrypoint-dispatch.sh` detects runtimes where the image entrypoint is
not PID 1 (Fly Machines, `docker run --init`, some k8s setups) and
skips `/init` entirely — it runs `docker/stage2-hook.sh` (bootstrap)
then `docker/main-wrapper.sh` (execs the CMD). Both scripts are written
for this: `stage2`'s chowns degrade to "rootless container?" warnings
and only run when ownership is actually wrong, and every
`s6-setuidgid` drop (main-wrapper, service run scripts) is skipped when
the process is already non-root.

Decision: run as uid 10000 and bypass s6 deterministically via a
command override —
`sh -c 'stage2-hook.sh && exec main-wrapper.sh gateway run'` — over the
image's own dispatcher detection (rejected: in k8s the entrypoint is
always PID 1, so the dispatcher would always pick the s6 path;
shareProcessNamespace to fake non-PID-1 was considered and rejected:
cross-container process visibility for nothing), over keeping root
(rejected: s6's supervision tree needs root capabilities), and over a
CI-built wrapper image (rejected: the whole keycloak-style build chain
for a change the stock image already supports).

Bootstrap facts the design rests on: the baked `hermes` user is
uid/gid 10000 with home `/opt/data`; the data tree (hostPath
`/data/crypt/hermes`) was already owned 10000:10000, so no operator
chown was needed and `stage2`'s ownership repair blocks are quiet
no-ops on warm boots; config seeding and the `API_SERVER_KEY`
generation only fire when the target files are missing; skills sync
runs fine as uid 10000. `HERMES_DASHBOARD=1` was dropped with the
dashboard (below).

What s6 was doing here and where it went:

- PID 1 / supervision / reaping: the exec'd `hermes gateway run`
  python process is PID 1 now. Python reaps children it spawns itself;
  detached grandchildren can in principle zombify. Fallback fix if
  ever observed: `shareProcessNamespace: true` (pause reaps).
- Dashboard service (port 9119): the fallback path never starts it,
  and the s6 run script refuses non-loopback binds without an auth
  provider anyway. Removed: ingress `hermes.khazadum.net` deleted,
  service reduced to the `api` 8642 port, `allow-traefik-ingress`
  NetworkPolicy deleted (its only port was 9119). The readiness/
  liveness probes moved to tcpSocket on 8642.
- Per-profile gateway supervision (nested s6-svscan): unused here —
  the gateway runs as the container's main process; k8s restarts it.

Fragility: the command override depends on upstream keeping
`stage2-hook.sh` and `main-wrapper.sh` at those paths with that
contract. A Renovate digest bump that breaks it flips the KS not-Ready
(Matrix alert within minutes); fix is a git revert.
