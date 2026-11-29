# Improvement roadmap

Findings from a full audit of the manifests, done 2026-11-20, ranked by
how much cluster improvement they buy per hour of work. Items are removed
once they are done, so everything here is still open. New findings get
added at the bottom; the numbering only changes when an item is removed.

The one remaining item has been expanded into a full implementation plan
(2026-11-29 session, decisions made together with the operator) and
survived an external review the same day; the review's corrections are
incorporated below. Status: ready to implement. Work the steps in order.

## 1. Pod security standards: enforce baseline/restricted fleet-wide

Goal: label every namespace with the strongest applicable PSS level.
Today 12 namespaces run `enforce: privileged` (backup, git, hermes,
homepage, jellyfin, keycloak, nextcloud, observability, openwebui,
wiki-js, woodpecker, plus gundabad), 3 run `restricted`
(ansible, cert-manager, renovate). Two blockers: app data on hostPath
volumes (baseline forbids them) and the two privileged GPU pods.

The gundabad namespace is exempt by decision: it is managed in the
gundabad repo and stays `enforce: privileged` — "every namespace" does
not include it, and it remains the one namespace where any new pod is
admitted privileged. Cheap insurance: set `warn: baseline` on it (in the
gundabad repo ideally; a hand label also works — SSA only manages fields
it owns, so it survives gundabad applies, but is lost if the namespace
is ever recreated).

### Decisions (made with the operator, 2026-11-29)

1. GPU: benchmark software vs VAAPI transcoding first; expected outcome
   is dropping GPU transcoding and the device-metrics-exporter entirely.
   Fallback if the GPU earns its keep: rocm/k8s-device-plugin for
   jellyfin (requests `amd.com/gpu`, the kubelet adds the device nodes
   to the cgroup allowlist, no `privileged` needed) and the exporter in
   its own tiny privileged namespace. This changes the rejection trade
   in [security.md](security.md), it does not settle it — see step 3.
2. Media tree (1.4T, shared by jellyfin, nextcloud and gundabad):
   static hostPath-backed PV pair consumed via PVCs. PSA
   admission only inspects the pod spec's volume types, never the PV
   backing, so pods pass baseline/restricted. Zero data movement,
   stable path (no gundabad changes, no random-uid coupling), outside
   the provisioner's Delete-reclaim lifecycle. App-owned state gets
   dynamic PVCs.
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
   the exclude list after every k3s upgrade (recheck line,
   [reboot-cluster.md](reboot-cluster.md)). Step 1 additionally makes
   the root k3s-owned via the flag, defusing the CM objectset bomb.

### Verified groundwork (cluster facts, 2026-11-29)

- The k3s local-path provisioner roots at `/data/crypt/k3s/storage`,
  inside the k3s data-dir (`--data-dir=/data/crypt/k3s`; layout
  agent/data/server/storage). Decision 5 keeps it there and covers it
  in backups instead of relocating it; step 1 makes it k3s-owned.
- PSA admission validates only the pod spec; PVC→PV backing is not
  followed (documented behavior). A hostPath-backed static PV is
  invisible to PSA behind its PVC.
- local-path: no volume expansion, `reclaimPolicy: Delete`. Sizes must
  be generous up front; PVC deletion destroys data → every PVC and
  static PV gets `kustomize.toolkit.fluxcd.io/prune: "disabled"` (with
  `prune: true` on every app KS this is load-bearing, not decorative).
- restic mounts host `/data/crypt` at `/data`, so all exclude paths
  are container-internal; the blanket `/data/k3s/` exclude is replaced
  per decision 5.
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

### Step 1: flag-owned storage root + backup carve-out (operator host task + backup PR)

The root stays at `/data/crypt/k3s/storage` (decision 5). Two changes
make PVC data safe here: the backup swap below covers `storage/`, and
the flag makes the root k3s-owned instead of a hand edit defying an
objectset.

The current root is set in the hand-edited `local-path-config`
ConfigMap (kube-system). That CM is not ownerless: it carries
`objectset.rio.cattle.io` annotations with owner
`k3s.cattle.io/v1, Kind=Addon, name=local-storage` and the objectset
hash `183f35c65ffbc3064603f43f1580d8c68a2dabd4`, shared with the
provisioner Deployment; the last writer was `deploy@tower` (the hand
edit). What k3s would re-assert on restart is unknowable from the
cluster side (the stored applied blob is truncated mid-value, and the
bundled manifest under `server/manifests/` is not readable as the
operator's normal ssh user). Treat it as a time bomb: the flag makes
the desired path the k3s-owned truth instead of an edit living in
defiance of an objectset.

- Change (host): add
  `--default-local-storage-path=/data/crypt/k3s/storage` beside
  `--data-dir` in the NixOS k3s config → rebuild → `systemctl cat
  k3s` must show the flag in the generated unit → restart k3s (brief
  apiserver blip; workloads keep running; the ExecStartPre mountpoint
  guard on `/data/crypt` already exists).
- Change (backup): in `infrastructure/backup/cronjob.yaml`, replace
  `--exclude=/data/k3s/` with `--exclude=/data/k3s/agent`,
  `--exclude=/data/k3s/data`, `--exclude=/data/k3s/server` and
  `--exclude=/data/k3s/storage/pvc-*prometheus-db*` (TSDB churn
  control). Independent of the host task; verify with a manual backup
  job — `restic ls latest` shows the storage PVC dirs except
  prometheus.
- Proof gates, mandatory and in order:
  1. CM readback: `config.json` shows `/data/crypt/k3s/storage` and
     managedFields manager is the k3s deploy controller, no longer
     `deploy@tower`.
  2. End-to-end provisioning: scratch namespace + throwaway PVC + a
     consumer pod (local-path is `WaitForFirstConsumer` and will not
     bind without one) → the resulting PV's `spec.local.path` starts
     with `/data/crypt/k3s/storage` → delete all three. Config state
     alone proves nothing.
  3. Recheck line in [reboot-cluster.md](reboot-cluster.md): after
     every k3s upgrade, re-confirm the CM path, the flag, and that all
     non-storage children of the data-dir are still restic-excluded.
     Embedded addon re-rendering can revert the CM; the failure is
     silent — new PVCs land at `/var/lib/rancher/k3s/storage`
     (unencrypted, unsnapshotted, outside restic's `/data` source, on
     the 93%-full nvme) and would be discovered by absence, months
     later. A k3s upgrade can also add data-dir children the exclude
     list does not know (silent backup bloat).
- Fallback if the flag does not regenerate the CM: keep the existing
  hand edit (the mechanism already used once); the recheck line then
  covers it.
- The four existing observability PVs are untouched: PVs embed absolute
  `spec.local.path` and keep serving from the current root — zero
  migrations. Once the exclude flip lands they are restic-covered
  except the prometheus TSDB (churn glob); grafana's DB — the only
  non-regenerable observability content — gains backup coverage.

### Step 2: PVC conventions in git (small PR)

- [deploying-apps.md](deploying-apps.md) and AGENTS.md: per-app
  `pvc.yaml`, `storageClassName: local-path`, generous sizes (no
  expansion exists), prune-disabled annotation on every PVC.
- Carve out the static-PV exception explicitly (step 4): static PVs
  use `storageClassName: ""` on PV and PVC, a `volumeName` pin on the
  PVC, `type: Directory` (fail if absent), and explicit
  `reclaimPolicy: Retain`.
- Document the migration recipe (step 5 mechanics) so every app PR is
  mechanical.
- Write down the invariant: no migrated app is a HelmRelease —
  `flux suspend ks` protects the scale-down only for raw-manifest
  apps; if an app ever becomes a HelmRelease, the recipe needs rework.

### Step 3: GPU benchmark (operator-run, gates jellyfin + observability)

- Play the heaviest representative item twice: VAAPI on (current), then
  with hardware acceleration disabled in the jellyfin transcode
  settings. Record `kubectl top pod -n jellyfin`, transcode fps
  (jellyfin dashboard), and quality. 5600G expectation: 1–2 concurrent
  1080p software transcodes are fine; 4K HEVC tone-mapping is the
  stress case.
- If CPU suffices (expected): delete device-metrics-exporter
  (deployment, service, ServiceMonitor block in the
  kube-prometheus-stack values), drop `/dev/dri` + `privileged` from
  jellyfin, disable hardware acceleration in the jellyfin settings,
  remove the grafana dashboards/panels referencing device metrics,
  update [jellyfin.md](jellyfin.md) and [security.md](security.md).
  The GPU idles.
- If the GPU earns its keep: the plugin route changes the
  [security.md](security.md) trade, it does not settle it — the cost
  leg worsens: a permanent plugin DaemonSet plus a second privileged
  namespace for the exporter, and the sole-consumer constraint is real
  (RDNA3 is unpartitionable, jellyfin would be the only `amd.com/gpu`
  requester). The prepared groundwork there (exclusive allocation,
  stale chart image, `/sys` readOnly gotcha, Recreate-required,
  one-commit rollback) applies; verify those claims when implementing.
  If taken, security.md's rejection paragraph and its "do not strip it
  piecemeal" line must be rewritten in step 7.

### Step 4: static PV pair for the media tree (small PR)

- New `infrastructure/storage/` (added to
  `clusters/khazadum/infrastructure/kustomization.yaml`): `media` →
  `/data/crypt/media` (jellyfin) and `media-nextcloud` →
  `/data/crypt/media/media` (nextcloud), both `hostPath`,
  nodeAffinity `tower`, `storageClassName: ""`, pre-bound via
  `claimRef` + `volumeName`, `type: Directory`, `reclaimPolicy:
  Retain`, prune-annotated.
- Media path, restic exclude `/data/media` and gundabad stay untouched.
- Can land any time before the nextcloud and jellyfin migrations.

### Step 5: per-app storage migration (one PR each, easy → hard)

Mechanics, identical for every app:

1. Add `pvc.yaml` (+ prune annotation).
2. `flux suspend ks <app>` → `kubectl scale deploy --replicas=0` →
   one-off migration **Job** (`ttlSecondsAfterFinished: 3600`,
   deliberately outside the KS inventory so Flux never touches it;
   namespace still `privileged` at this point) mounts the old hostPath
   and the new PVC, `cp -a`, chowns to the target uid. Databases are
   cold-copied only while scaled to zero.
3. Single commit: hostPath→PVC **and** PSA label flip together (the
   new pods are admitted under the new label).
4. `flux resume` + `flux reconcile ks <app> --with-source`; verify pod
   1/1, app functional, KS Ready.
5. Hard gate: run one manual backup job
   (`kubectl -n backup create job --from=cronjob/backup manual-<app>`)
   and compare `restic stats latest --mode raw-data` before/after —
   any unexplained size jump means something un-excluded crept in.
   This is the control that catches exclude mistakes; it is a gate,
   not a suggestion.
6. Cleanup: delete the old `/data/crypt/<app>` tree only after 3
   consecutive green backup runs (the `cp -a` original is the
   rollback until then). ~140G of duplicates otherwise accumulate on a
   pool with 950G free.

| # | app | PVCs (size) | uid fix | label | notes |
|---|-----|-------------|---------|-------|-------|
| 1 | homepage | config 1Gi | — (1000) | restricted | pilot |
| 2 | openwebui | data 10Gi | — (1000) | restricted | cache exclude below |
| 3 | wiki-js | pg 5Gi | chown 70:70 | restricted | PGDATA subdir |
| 4 | keycloak | pg 10Gi | chown 999 | restricted | |
| 5 | git | data 10Gi | — (1000) | restricted | Flux's own git source: brief fetch outage, pick a quiet moment, verify `flux get sources git` |
| 6 | hermes | data 5Gi | — (10000) | baseline | root bootstrap init stays ([hermes.md](hermes.md)) |
| 7 | woodpecker | server 10Gi, agent 1Gi | — (1000) | baseline | CI pods are PVC-workspaced, no hostPath; run one pipeline (kaniko) after the flip |
| 8 | nextcloud | mariadb 20Gi, redis 2Gi, dumps 10Gi, html 50Gi, media → static PV | chown 999 / 999 / — / 33:33 (dumps: none — db-dump already runs as 999) | restricted | 5 mounts incl. the ro nginx share of the html PVC; mariadb exclude below (dumps stay the DB backup); most complex, last of the dynamic ones |
| 9 | jellyfin | config 10Gi, media → static PV | PUID 1001 tree untouched | baseline | gated on step 3; s6 caps at baseline |

Restic exclude remap (spread over the PRs; restic glob semantics: `*`
does not cross `/`):

- `/data/k3s/agent`, `/data/k3s/data`, `/data/k3s/server` stay
  excluded forever (decision 5: state children); app PVC data under
  `storage/` is simply covered. After every k3s upgrade, re-check that
  new data-dir children are excluded too (recheck line).
- `/data/nextcloud/mariadb` →
  `/data/k3s/storage/pvc-*_nextcloud_mariadb-data`
- `/data/jellyfin/cache` and `/data/jellyfin/.cache` →
  `/data/k3s/storage/pvc-*_jellyfin_jellyfin-config/cache` and
  `.../pvc-*_jellyfin_jellyfin-config/.cache`
- `/data/ai/openwebui/cache` →
  `/data/k3s/storage/pvc-*_openwebui_openwebui-data/cache`
- `/data/backups`, `/data/media`, `/data/gaming`, `/data/unifictl/...`
  unchanged (host-side, not k8s)

### Step 6: observability + node-agent exit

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

### Step 7: final labels + docs

- `warn: restricted` on all baseline namespaces (continuous violation
  visibility).
- flux-system: stays `warn: restricted` only (controllers are non-root
  with emptyDir only; gotk files are do-not-edit). kube-system: stays
  unlabeled (svclb hostPorts).
- Docs: security.md (PSA matrix rewrite, static-PV exception, GPU
  outcome — including the device-plugin rejection rewrite if the
  keep-GPU branch was taken), this file (remove the item),
  deploying-apps.md + AGENTS.md (PVC replaces hostPath as the
  convention), [backup.md](backup.md) (exclude story),
  [jellyfin.md](jellyfin.md) (GPU outcome),
  [reboot-cluster.md](reboot-cluster.md) (post-upgrade recheck from
  step 1).

### End state

- `restricted`: ansible, cert-manager, renovate, homepage, openwebui,
  wiki-js, keycloak, git, nextcloud, observability (if the charts
  comply)
- `baseline`: jellyfin, hermes, woodpecker
- `privileged`: backup only (restic's `/data/crypt` hostPath —
  documented permanent exception)
- external: gundabad (their repo, `warn: baseline` as
  insurance); unlabeled: flux-system (warn only), kube-system

### Risks

- Label flip ahead of pod compliance = admission outage → always flip
  label and volumes in the same commit.
- Silent storage-root revert after a k3s upgrade = unexcluded,
  unsnapshotted data → proof gates + recheck line (step 1).
- forgejo restart blips Flux's git source; running apps unaffected.
- `kubectl delete pvc` destroys data (Delete reclaim) → prune
  annotations + a docs warning; never delete PVCs by hand.
- Renovate races pushes → `git pull --rebase`.
- Every PR verified via: KS Ready, pods 1/1, app functional check,
  manual backup job + restic size-delta gate for migrated apps,
  `flux get ks` all green.

Suggested split: steps 1–3 in the first session (host task, git
conventions, benchmark), then roughly one app per session, steps 6–7 as
the closing session.
