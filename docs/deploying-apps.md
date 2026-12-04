# Deploying apps

Conventions that apply to every app:

- Every app owns its namespace (`apps/<app>/namespace.yaml`, deploys into it).
- Persistent data is claimed through per-app PVCs (`apps/<app>/pvc.yaml`,
  `storageClassName: local-path`). The provisioner creates the directory
  under `/data/crypt/k3s/storage/` (derived from the k3s data-dir) and
  restic covers it. Sizes are generous up front — local-path has no
  volume expansion. Every PVC carries the
  `kustomize.toolkit.fluxcd.io/prune: "disabled"` annotation: reclaim is
  Delete, so `kubectl delete pvc` destroys data and the annotation keeps
  Flux prune from ever touching it. Exception: shared host-owned data
  (the media tree) uses static hostPath-backed PV pairs — see below.
- Image refs are digest-pinned (`repo:tag@sha256:<digest>`) and updated by
  Renovate ([renovate.md](renovate.md)). Resolve a digest once with
  `docker buildx imagetools inspect <ref>`.
- Single-writer / hostPort apps need `strategy: Recreate` + `replicas: 1`
  (single node: `RollingUpdate` deadlocks two pods on one host port or one
  shared SQLite/TSDB file → new pod stays `Pending`).
- Every container declares resource requests (sized from Prometheus history:
  memory ≈ 14-day p95, CPU = a fairness weight, no CPU limits). Memory
  limits only where a runaway is plausible. Never leave a container without
  requests — BestEffort pods are evicted first under memory pressure.
- Every app ships a `networkpolicy.yaml`: a default-deny ingress policy
  plus an `allow-traefik-ingress` rule for the service's port(s).
- Secrets go into `apps/<app>/secret.yaml`, encrypted. See
  [secrets.md](secrets.md).

## Steps

1. Create application manifests, and add them to `apps/app_name/` with a
   `kustomization.yaml`:
   ```yaml
   apiVersion: kustomize.config.k8s.io/v1beta1
   kind: Kustomization
   resources:
     - namespace.yaml
     - networkpolicy.yaml
     - deployment.yaml
     - service.yaml
     - ingress.yaml
   ```
2. Tell flux how to manage the application with
   `clusters/khazadum/apps/app_name.yaml`:
   ```yaml
   apiVersion: kustomize.toolkit.fluxcd.io/v1
   kind: Kustomization
   metadata:
     name: app_name
     namespace: flux-system
   spec:
     interval: 10m0s
     path: ./apps/app_name
     sourceRef: { kind: GitRepository, name: flux-system }
     prune: true                       # delete cluster objects removed from git
     force: true                       # take over hand-applied objects
     # decryption:                     # if SOPS secrets are used (secret.yaml)
     #   provider: sops
     #   secretRef: { name: sops-age }
   ```
3. Add the application to `clusters/khazadum/apps/kustomization.yaml` so flux
   will deploy it:
   ```yaml
   apiVersion: kustomize.config.k8s.io/v1beta1
   kind: Kustomization
   resources:
     - existing_app.yaml
     - app_name.yaml  # new app added here
   ```
4. Commit, push, reconcile:
   ```sh
   git add -A
   git commit -m "deploy app_name"
   git push
   # force reconciliation (optional, happens automatically)
   flux reconcile kustomization flux-system --with-source   # update the operator first
   flux reconcile kustomization app_name --with-source      # next apply app_name
   ```
5. Verify deployment:
   ```sh
   # check flux status
   flux get kustomization app_name

   # check application pods
   kubectl -n namespace get pods

   # check application logs
   kubectl -n namespace logs deployment/app_name
   ```

Wiring a new app is two edits (the Flux Kustomization in
`clusters/khazadum/apps/` + the entry in that folder's `kustomization.yaml`)
plus the manifest folder. Infra apps use `clusters/khazadum/infrastructure/`
instead.

## Static PVs (shared, host-owned data)

Dynamic PVCs are for app-owned state. Data that predates the cluster, is
shared across namespaces or repos, and has its own backup story (the
media tree) uses a static hostPath-backed PV pair instead: a
cluster-scoped PV pointing at the host directory plus a PVC pre-bound to
it. Pods reference only the PVC, so pod specs stay
baseline/restricted-compliant — PSA admission inspects only the pod
spec's volume types, never the PV backing.

Static PV pair checklist:

- `storageClassName: ""` on both PV and PVC.
- `spec.volumeName` pin on the PVC and `spec.claimRef` on the PV
  (pre-binding).
- `hostPath.type: Directory` on the PV (fails loudly if the directory is
  missing — never `DirectoryOrCreate`, which silently recreates empty).
- `persistentVolumeReclaimPolicy: Retain` on the PV.
- `kustomize.toolkit.fluxcd.io/prune: "disabled"` annotation on both
  (with `prune: true` on every KS this is load-bearing).

## Migrating an app from hostPath to PVC

Per-app recipe. Raw-manifest apps only — `flux suspend ks` protects the
scale-down for these; if an app ever becomes a HelmRelease, this recipe
needs rework before use.

1. Add `pvc.yaml` (+ prune annotation) and reference it from the
   deployment.
2. `flux suspend ks <app>` → `kubectl -n <ns> scale deploy <app>
   --replicas=0` → one-off migration Job (`ttlSecondsAfterFinished:
   3600`, deliberately outside the KS inventory so Flux never touches
   it) mounts the old hostPath and the new PVC, `cp -a`, chowns to the
   target uid. Databases are cold-copied only while scaled to zero.
3. One commit flips hostPath→PVC and the namespace PSA label together
   (the new pods are admitted under the new label).
4. `flux resume ks <app>` + `flux reconcile ks <app> --with-source`;
   verify pod 1/1, app functional, KS Ready.
5. Hard gate: run one manual backup job
   (`kubectl -n backup create job --from=cronjob/backup manual-<app>`)
   and compare `restic stats latest --mode raw-data` before/after — an
   unexplained jump means an un-excluded path crept in.
6. Delete the old `/data/crypt/<app>` tree only after 3 consecutive
   green backup runs; until then the `cp -a` original is the rollback.

Gotchas from the 2026-12 migration round:

- local-path is WaitForFirstConsumer: a fresh PVC stays Pending until
  its first consumer mounts it — expect a brief KS not-Ready blip
  between the PVC commit and the migration Job binding it.
- `flux reconcile ks <app> --with-source --timeout=…` can abort before
  the apply (shared artifact still building; `dependsOn` chains make
  dependent reconciles fail outright). The CLI timeout does not cancel
  the server-side reconcile — re-check before retrying. After any
  resume, verify the applied revision hash matches the flip commit: a
  stale artifact applies the pre-flip revision and lets the app boot
  on its emptied old tree (nextcloud reseeded a fresh install).
- Order: push PVC commit → reconcile → verify PVC exists → suspend →
  scale 0 → move data → flip commit → resume + reconcile
  `--with-source`.
- Moving data: renames are refused across bind mounts (busybox `mv`
  silently falls back to a full copy) — move host-side with
  `find <src> -mindepth 1 -maxdepth 1 -exec mv {} <pvc-dir> ';'`
  (instant same-dataset renames). With `mv` the old tree is gone
  immediately: rollback = revert + `mv` back, and step 6 is moot.
- busybox in Jobs: no `mv src/. dst/`, no `find -exec … +`, no `-uid`.
- One boot per migration, never a storm: rapid restarts wedge E2EE
  sessions (hermes 2026-12-04 — drained the operator's OTK pool; fix
  was Element restart + one clean app restart). The app's real
  functional gate (Matrix round-trip etc.) is load-bearing, never
  waive it.
