# Improvement roadmap

Findings from a full audit of the manifests, done 2026-11-20, ranked by
how much cluster improvement they buy per hour of work. Items are removed
once they are done, so everything here is still open. New findings get
added at the bottom; the numbering only changes when an item is removed.

The one remaining item is being implemented as steps (2026-11-29 session,
decisions made together with the operator). Completed steps are removed,
with their outcomes folded into the Decisions section: on 2026-11-29 the
backup carve-out, the PVC conventions and the GPU benchmark were finished
and removed — they were steps 1–3, so the remaining steps are renumbered.
On 2026-12-02 the static PV pair (then step 1) landed in
`infrastructure/storage/` and was removed; the remaining steps renumbered
again.

## 1. Pod security standards: enforce baseline/restricted fleet-wide

Goal: label every namespace with the strongest applicable PSS level.
Today 12 namespaces run `enforce: privileged` (backup, git, hermes,
homepage, jellyfin, keycloak, nextcloud, observability, openwebui,
wiki-js, woodpecker, plus gundabad), 3 run `restricted`
(ansible, cert-manager, renovate). Two blockers were identified: app
data on hostPath volumes (baseline forbids them) and the two privileged
GPU pods — the GPU pods are accepted permanently after the benchmark
(decision 1), so hostPath storage is the remaining blocker.

The gundabad namespace is exempt by decision: it is managed in the
gundabad repo and stays `enforce: privileged` — "every namespace" does
not include it, and it remains the one namespace where any new pod is
admitted privileged. Cheap insurance: set `warn: baseline` on it (in the
gundabad repo ideally; a hand label also works — SSA only manages fields
it owns, so it survives gundabad applies, but is lost if the namespace
is ever recreated).

### Decisions (made with the operator, 2026-11-29)

1. GPU: benchmarked 2026-11-29 — kept. Single 1080p HEVC → AV1
   transcode (4 Mbps cap to force the transcode): VAAPI 21x realtime at
   245m CPU; software `libsvtav1` 9.76x realtime at 6.7 CPU cores; zero
   dropped frames either way. Software would be fine for one stream but
   parks ~6.7 of 12 threads, and gaming runs on the host (KVM)
   concurrently — VAAPI does the job off the CPU entirely. jellyfin
   stays `privileged: true` (devices-cgroup wall,
   [jellyfin.md](jellyfin.md)), device-metrics-exporter stays, hardware
   acceleration stays enabled (VAAPI, `/dev/dri/renderD128`); software
   remains the automatic fallback. The device-plugin route is not
   taken; security.md's rejection trade stands unchanged.
2. Media tree (1.4T, shared by jellyfin, nextcloud and gundabad):
   static hostPath-backed PV pair consumed via PVCs. PSA
   admission only inspects the pod spec's volume types, never the PV
   backing, so pods pass baseline/restricted. Zero data movement,
   stable path (no gundabad changes, no random-uid coupling), outside
   the provisioner's Delete-reclaim lifecycle. App-owned state gets
   dynamic PVCs. The pair landed 2026-12-02 (`infrastructure/storage/`):
   both PVs `Retain` + prune-disabled, pre-bound to their PVCs; the
   PVCs sit idle until the per-app migrations flip the deployments.
3. node-exporter and alloy (the remaining hostPath consumers in
   observability): leave the cluster entirely, run as NixOS host
   services (`services.prometheus.exporters.node`, `services.alloy`).
   More secure than privileged pods: no k8s ServiceAccount token, no
   image supply chain, NixOS systemd sandboxing, upgrades from the
   pinned nixpkgs rev. Removes the last observability blockers and the
   planned `node-agents` namespace with it.
4. Target: `restricted` wherever pods already run non-root; `baseline`
   only where images require root starts (linuxserver s6, hermes
   bootstrap).
5. Storage root and backup: the provisioner root stays at
   `/data/crypt/k3s/storage`, inside the k3s data-dir. The blanket
   restic exclude `/data/k3s/` is replaced by enumerating the state
   children (`agent`, `data`, `server`) so PVC data becomes covered —
   restic cannot re-include inside an excluded directory (gitignore
   semantics), so this is a replacement, not a hole punched in the
   blanket. Grounded in a tower audit of the data-dir: `agent` =
   certs/kubeconfigs/containerd (re-pullable), `data` = per-version
   asset cache (re-extractable), `server` = live kine/sqlite + tls
   (a live-copied sqlite restores as a corrupt-state trap; rebuild
   from git), `storage` = PV data (the app data to cover). The
   prometheus TSDB PVC gets one churn-control exclude; grafana,
   alertmanager and loki are covered (grafana's DB is the only
   non-regenerable observability content). Accepted cost: re-verify
   the exclude list after every k3s upgrade — the comment beside the
   list in `infrastructure/backup/cronjob.yaml` marks the duty where
   the list lives. The root itself needs no change: k3s derives the
   local-path root as `<data-dir>/storage` from `--data-dir` (verified
   in the k3s source, pkg/cli/server/server.go), so the hand-edited CM
   is content-identical to what k3s renders — no flag, no restart.

### Verified groundwork (cluster facts, 2026-11-29)

- The k3s local-path provisioner roots at `/data/crypt/k3s/storage`,
  inside the k3s data-dir (`--data-dir=/data/crypt/k3s`; layout
  agent/data/server/storage). Decision 5 keeps it there and covers it
  in backups instead of relocating it. No host change needed: k3s
  derives the root as `<data-dir>/storage` (source-verified), so the
  hand-edited `local-path-config` CM (last writer `deploy@tower`, but
  content-identical to k3s's render) is correct as-is.
- PSA admission validates only the pod spec; PVC→PV backing is not
  followed (documented behavior). A hostPath-backed static PV is
  invisible to PSA behind its PVC.
- local-path: no volume expansion, `reclaimPolicy: Delete`. Sizes must
  be generous up front; PVC deletion destroys data → every PVC and
  static PV gets `kustomize.toolkit.fluxcd.io/prune: "disabled"` (with
  `prune: true` on every app KS this is load-bearing, not decorative).
- restic mounts host `/data/crypt` at `/data`, so all exclude paths
  are container-internal; the blanket `/data/k3s/` exclude was replaced
  per decision 5 (live and verified since 2026-11-29).
- Capacity, verified on tower via ssh: `/data/crypt` 2.9T total, 950G
  free; media tree 1.4T → copying media is impossible; only a
  same-dataset `mv` would work (not needed with decision 2).
- Hard caps: jellyfin (linuxserver s6 must start as root) and hermes
  (the root bootstrap initContainer is load-bearing,
  [hermes.md](hermes.md)) can never reach `restricted`; backup can
  never leave `privileged` (restic runs as root with DAC_READ_SEARCH
  over the `/data/crypt` hostPath). node-exporter (hostPID,
  hostNetwork, `/proc /sys /` hostPaths) and alloy (`/var/log`
  hostPath) can never pass `baseline` as pods — hence decision 3.
- flux-system controllers are non-root with emptyDir only, but gotk
  files are do-not-edit: flux-system stays `warn: restricted` only.
  kube-system stays unlabeled — svclb-traefik uses hostPorts 80/443
  (not hostNetwork), which baseline also forbids.

### Step 1: per-app storage migration (one PR each, easy → hard)

Mechanics per app are documented in
[deploying-apps.md](deploying-apps.md) ("Migrating an app from hostPath
to PVC"); the invariant — no migrated app may be a HelmRelease — is
recorded there too. Per-app specifics:

| # | app | PVCs (size) | uid fix | label | notes |
|---|-----|-------------|---------|-------|-------|
| 1 | jellyfin | config 10Gi, media → static PV | PUID 1001 tree untouched | baseline | GPU kept; s6 caps at baseline |

Batch done 2026-12-02 (homepage pilot + openwebui, wiki-js, keycloak in
one session): every pod spec was already restricted-compliant, so each
PR was volume+label only. git done 2026-12-04 (Flux's own source: the
flip revision is pushed while the KS is suspended, Forgejo comes back
up on the old hostPath, then the resume applies the flip — two outage
windows, ~1 min copy + seconds roll; the git-data PVC was hand-applied
while suspended and adopted cleanly on resume). hermes done 2026-12-04
(2.4G/118k files incl. the dependency environment; stage2 bootstrap ran
clean on the copy; label baseline — the root bootstrap initContainer
stays, [hermes.md](hermes.md)). Gotchas learned, applying to the
remaining apps:

- local-path is WaitForFirstConsumer: a freshly pushed PVC sits Pending
  until its first consumer mounts it — expect a brief KS not-Ready blip
  (possible Matrix alert) between the PVC commit and the migration Job
  binding it.
- `flux reconcile ks <app> --with-source --timeout=30s` can abort
  *before* the apply while the shared artifact is still building — and
  app KS `dependsOn` chains make the dependent reconciles fail
  outright (openwebui/wiki-js depend on keycloak). Check the PVC
  exists after each reconcile; resume+suspend again if not. Note the
  CLI timeout does not cancel the server-side reconcile — the apply
  can land seconds later; re-check before retrying.
- Suspending a KS before its PVC commit lands inverts the creation
  order (git needed a hand-applied PVC). Standard order: push PVC
  commit → reconcile → verify PVC exists → *then* suspend.
- `flux resume ks <app>` applies whatever artifact the source has
  *right now* — it can race the artifact refresh and apply the
  pre-flip revision (nextcloud's resume applied commit A while commit
  B was already pushed; the stale pod reseeded a fresh nextcloud into
  the emptied hostPath tree). Always follow a resume with
  `flux reconcile ks <app> --with-source`, and verify the applied
  revision hash matches the flip commit before trusting the state.
- busybox quirks inside migration Jobs: `mv src/. dst/` is a GNU-ism
  and fails outright; `find -exec ... +` and `-uid` are unsupported.
  `find -exec ... ';'` works. Tool differences burned real time —
  prefer GNU coreutils/findutils host-side for anything moving data.
- Jobs need a longer `ttlSecondsAfterFinished` (keycloak's migration
  Job self-deleted with its logs after 1h; verify logs immediately or
  set 6h — later Jobs use 6h).
- `du` comparisons across the app trees vs `k3s/storage` are misleading
  (per-dataset ZFS compression/recordsize) — file counts are the copy
  signal; restic's stored size is the real content size.
- **One boot per migration, never a storm.** hermes' data migration
  (2026-12-04) involved 3–4 rapid pod boots; the restart storm drained
  the operator's Element one-time-key pool, hermes' outbound Megolm
  session got wedged ("marked shared, keys never delivered"), and E2EE
  broke one-way until the wedge was cleared (Element restart to
  re-upload OTKs + one clean hermes restart). The copied crypto store
  was never at fault — content was verified identical. The hermes
  verification gate (Matrix round-trip from Element) exists exactly for
  this; it is load-bearing and must not be waived. Backup gates for
  git (`14bc85a3`, 337 MiB raw) and hermes (`59a807aa`, 118k files)
  both passed. woodpecker done 2026-12-04 (whole tree was 2 files:
woodpecker.sqlite + agent.conf; the shared hostPath tree was split into
a server PVC [agent subtree excluded] and an agent PVC; the kaniko
keycloak pipeline ran clean under `baseline`, proving CI step pods
admit — the CI-pod gate; backup snapshot `73d476d6`). nextcloud done
2026-12-04, the last dynamic migration (mariadb/redis/dumps/html moved
by **host-side `mv`** — same-dataset rename, instant even for the 88G
html tree; the `media` mount flipped to the pre-bound static PV with
zero data movement; label `restricted`; `occ status` clean). Deviations
recorded: with `mv`, the old trees are gone immediately — rollback is
revert + `mv` back, and the "3 backups then delete" step is moot for
moved paths; renames are refused across bind mounts (busybox `mv`
silently falls back to copy), so the move must happen host-side, not
inside a Job.

The old hostPath trees are deleted only after 3 consecutive good
backups (recipe step 6).

Restic exclude remap (spread over the PRs; restic glob semantics: `*`
does not cross `/`):

- `/data/k3s/agent`, `/data/k3s/data`, `/data/k3s/server` stay
  excluded forever (decision 5: state children); app PVC data under
  `storage/` is simply covered. After every k3s upgrade, re-check that
  new data-dir children are excluded too (note in cronjob.yaml).
- `/data/jellyfin/cache` and `/data/jellyfin/.cache` →
  `/data/k3s/storage/pvc-*_jellyfin_jellyfin-config/cache` and
  `.../pvc-*_jellyfin_jellyfin-config/.cache`
- `/data/nextcloud/mariadb` →
  `/data/k3s/storage/pvc-*_nextcloud_mariadb-data`
- done 2026-12-02: `/data/ai/openwebui/cache` →
  `/data/k3s/storage/pvc-*_openwebui_openwebui-data/cache` (live and
  verified — the batch backup showed no cache blob)
- `/data/backups`, `/data/media`, `/data/gaming`, `/data/unifictl/...`
  unchanged (host-side, not k8s)

### Step 2: observability + node-agent exit

- kube-prometheus-stack values: `prometheus-node-exporter.enabled:
  false`; delete the alloy HelmRelease (keep the grafana
  HelmRepository).
- Operator NixOS tasks: `services.prometheus.exporters.node` + firewall
  rule (pod CIDR → 9100); `services.alloy` using the
  `/etc/rancher/k3s/k3s.yaml` kubeconfig and a stable loki endpoint
  (NodePort or internal Traefik route — settle during implementation).
- kube-prometheus-stack values: `additionalScrapeConfigs` job named
  `node-exporter` → `192.168.10.2:9100`, so the existing
  node-exporter alert/recording rules (job-name match) and grafana
  dashboard 1860 keep working.
- Path to `restricted` (verified from the live STS specs): prometheus,
  alertmanager and loki are already restricted-compliant (runAsNonRoot,
  drop ALL, RuntimeDefault seccomp, readOnlyRootFilesystem). The real
  blocker is grafana's `init-chown-data` initContainer (root,
  CHOWN+DAC_OVERRIDE) → `initChownData.enabled: false` (fsGroup 472 is
  already set) plus explicit `runAsNonRoot: true` on the grafana pod.
  Expect warn hits from kube-state-metrics and the prometheus-operator
  until they get explicit `runAsNonRoot` values; matrix-receiver is
  already clean. Set `warn: restricted` first, observe a few days,
  then `enforce: restricted`; settle for baseline only if the charts
  resist.

### Step 3: final labels + docs

- `warn: restricted` on all baseline namespaces (continuous violation
  visibility).
- flux-system: stays `warn: restricted` only (controllers are non-root
  with emptyDir only; gotk files are do-not-edit). kube-system: stays
  unlabeled (svclb hostPorts).
- Docs: security.md (PSA matrix rewrite, static-PV exception), this
  file (remove the item), [backup.md](backup.md) (exclude story).

### End state

- `restricted`: ansible, cert-manager, renovate, homepage, openwebui,
  wiki-js, keycloak, git, nextcloud, observability (if the charts
  comply; device-metrics-exporter blocks this until the GPU item below
  lands)
- `baseline`: hermes, woodpecker
- `privileged`: backup (restic's `/data/crypt` hostPath) and jellyfin
  (GPU devices-cgroup wall, decision 1 — both documented permanent
  exceptions unless the GPU item below lands)
- external: gundabad (their repo, `warn: baseline` as
  insurance); unlabeled: flux-system (warn only), kube-system

### Risks

- Label flip ahead of pod compliance = admission outage → always flip
  label and volumes in the same commit.
- Silent storage-root revert after a k3s upgrade = unexcluded,
  unsnapshotted data → theoretical only (the root is data-dir-derived,
  source-verified); the exclude-list note in the cronjob covers list
  drift.
- forgejo restart blips Flux's git source; running apps unaffected.
- `kubectl delete pvc` destroys data (Delete reclaim) → prune
  annotations + a docs warning; never delete PVCs by hand.
- Renovate races pushes → `git pull --rebase`.
- Every PR verified via: KS Ready, pods 1/1, app functional check,
  manual backup job + restic size-delta gate for migrated apps,
  `flux get ks` all green.

Suggested split: roughly one app per session (step 1), steps 2–3 as the
closing session.

## 2. GPU without privileged pods (reopens the PSS end state)

New finding 2026-12-04 (external review + this repo's own
[security.md](security.md) "real fix" note). The devices-cgroup wall
that forced `privileged: true` on jellyfin (and blocks
device-metrics-exporter) can be unblocked without weakening PSA:
kubelet-mediated device access. Two viable shapes on this cluster
(containerd 2.2.7, k8s 1.35):

- **CDI** (leanest): a declarative CDI spec on the host (NixOS config)
  declaring `/dev/dri/renderD128` + the device-cgroup rule; jellyfin
  requests it via a `cdi.k8s.io/*` annotation; containerd injects
  device + cgroup rule at container creation. No DaemonSet, no new
  image supply chain.
- **`rocm/k8s-device-plugin`** (upstream): DaemonSet advertising
  `amd.com/gpu` (render + kfd pairs). Needed only if
  device-metrics-exporter stays in-cluster — its metrics require
  `/dev/kfd`, which CDI-for-jellyfin deliberately does not expose.

Plan sketch: move device-metrics-exporter to a NixOS host service
(decision-3 playbook — it reads host GPU state, needs no k8s
privileges); pick CDI or plugin for jellyfin; drop `privileged: true`,
add `supplementalGroups` with the host render GID; re-run the 2026-11-29
VAAPI benchmark as the gate (1080p HEVC→AV1, 4 Mbps, zero dropped
frames, CPU stays low); then jellyfin flips `restricted` and the end
state above completes. This reverses decision 1 deliberately — the
three earlier de-privileging attempts failed on the cgroup wall, which
only kubelet-mediated access (CDI/plugin) removes.
