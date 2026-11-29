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
- The runtime container's `runAsUser`/`runAsGroup` must stay 10000: the
  image's bootstrap script hard-rejects any non-root uid other than the
  baked `hermes` uid (10000). The data tree is owned 10000:10000.
- The runtime container carries the full hardening
  (`allowPrivilegeEscalation: false`, `capabilities: drop: [ALL]`);
  nothing it runs needs caps. Root exists only in the bootstrap
  initContainer, which exits before the gateway starts.

## De-root record (2026-11-29)

The stock image is s6-overlay based, `USER root`, with no rootless
variant. But the image already splits its life into a root bootstrap
and an unprivileged runtime — that is what s6-overlay is doing inside
the container: `/init` (root) runs the bootstrap
(`docker/stage2-hook.sh`: data-volume ownership, config seeding, skills
sync, dependency refresh), then every service and the CMD run as the
baked `hermes` user via `s6-setuidgid`, and `docker/main-wrapper.sh`
explicitly execs the CMD without any drop when it is already non-root.

Decision: keep exactly that two-phase model, sequenced by k8s instead
of s6. An initContainer (root, `allowPrivilegeEscalation: false`, same
image, exits after bootstrap) runs `stage2-hook.sh` with s6's own tool
dirs on PATH — the same `export PATH=/command:/package/admin/s6/command`
the image's non-PID-1 fallback uses, so the real s6 tooling works. The
main container (uid/gid 10000, caps dropped, probes on 8642) runs
`main-wrapper.sh gateway run` as its whole command. Rejected
alternatives: running stage2 as non-root uid 10000 in one container
(six `s6-setuidgid` calls in stage2 are unguarded — real s6-setuidgid
cannot even do the identity drop to 10000 without CAP_SETGID, so the
config-backend detection, config migration, dependency refresh and
default-plugins preflight silently skip; a PATH shim to fake it was
tried and discarded as hacky), adding CAP_SETGID to the runtime
container (hands the agent runtime — which executes agent-dispatched
commands — a real capability; worse than a brief root bootstrap), a
CI-built wrapper image (the whole keycloak-style build chain for a
change the stock image already supports), and accepting root.

The initContainer buys back what the one-container design lost: all
bootstrap steps run with the real tooling as upstream wrote them, and
on a fresh or restored volume stage2-as-root repairs the tree's
ownership to 10000:10000 by itself (a non-root stage2 could only warn).

Bootstrap facts the design rests on: the baked `hermes` user is
uid/gid 10000 with home `/opt/data`; the data tree (hostPath
`/data/crypt/hermes`) was already owned 10000:10000, so warm boots are
quiet no-ops in stage2's ownership repair blocks; config seeding and
the `API_SERVER_KEY` generation only fire when the target files are
missing; `HERMES_DASHBOARD=1` was dropped with the dashboard (below).

What s6 was doing here and where it went:

- Bootstrap sequencing: the initContainer runs stage2 to completion;
  k8s guarantees the runtime container starts only after it exits.
- PID 1 / supervision / reaping: the exec'd `hermes gateway run`
  python process is PID 1 of the runtime container. Python reaps
  children it spawns itself; detached grandchildren can in principle
  zombify. Fallback fix if ever observed:
  `shareProcessNamespace: true` (pause reaps).
- Dashboard service (port 9119): removed by decision — the s6 run
  script refuses non-loopback binds without an auth provider anyway.
  Ingress `hermes.khazadum.net` deleted, service reduced to the `api`
  8642 port, `allow-traefik-ingress` NetworkPolicy deleted (its only
  port was 9119). The readiness/liveness probes moved to tcpSocket on
  8642.
- Per-profile gateway supervision (nested s6-svscan): unused here —
  the gateway runs as the container's main process; k8s restarts it.

Rollout + verification (2026-11-29, single Recreate swap): bootstrap
initContainer logs show the dependency refresh and default-plugins
preflight running clean (`dependency environment: current`, no
s6-setuidgid errors), runtime container `id` = 10000 with the gateway
as PID 1, no root-owned processes, service 8642-only, and a confirmed
Matrix round-trip from Element. Zombie accumulation is checked after a
day of uptime; the fallback fix is `shareProcessNamespace: true`.

Fragility: the pod depends on upstream keeping `stage2-hook.sh` and
`main-wrapper.sh` at those paths with that contract. A Renovate digest
bump that breaks it flips the KS not-Ready (Matrix alert within
minutes); fix is a git revert. An upstream issue asking for the
unguarded `s6-setuidgid` calls to use the guarded `as_hermes()` helper
(rootless-uid-10000 boots) is worth filing regardless.
