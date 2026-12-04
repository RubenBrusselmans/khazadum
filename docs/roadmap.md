# Improvement roadmap

Findings from a full audit (2026-11-20), ranked by improvement per
hour. Items are removed once done; new findings go at the bottom.

## 1. Pod security standards: finish the fleet-wide rollout

Storage migration is done (2026-12-02 → 2026-12-04): all apps run on
PVCs — dynamic for app state, static hostPath-backed PV pairs for the
media tree (infrastructure/storage/). Live PSA state:
    restricted : ansible, cert-manager, renovate, homepage, openwebui,
                 wiki-js, keycloak, git, nextcloud
    baseline   : hermes, woodpecker
    privileged : backup (restic hostPath), jellyfin (GPU devices-cgroup
                 wall), observability (device-metrics-exporter)
    unlabeled  : kube-system (svclb hostPorts); flux-system warn-only

Remaining:

- Delete the migrated apps' old hostPath trees under /data/crypt after
  3 consecutive good nightly backups; re-check the restic exclude list
  in infrastructure/backup/cronjob.yaml after every k3s upgrade.
- gundabad: set `warn: baseline` on its namespace in the gundabad repo
  (insurance; enforce stays privileged there by decision).
- Observability + node-agent exit: node-exporter and alloy become
  NixOS host services (services.prometheus.exporters.node +
  services.alloy; scrape config gains a node-exporter job →
  192.168.10.2:9100 so the existing rules and dashboard 1860 keep
  working); drop the in-cluster ones. Grafana: initChownData.enabled:
  false + runAsNonRoot. Then warn: restricted on observability,
  observe a few days, enforce — blocked only by device-metrics-exporter
  (privileged, GPU) until item 2 lands.
- Final labels + docs: warn: restricted on the baseline namespaces;
  rewrite security.md's PSA matrix (static-PV exception, jellyfin
  decision); remove this item.

## 2. GPU without privileged pods (unlocks the observability flip)

The devices-cgroup wall behind privileged: true (three failed
de-privileging attempts — security.md) is removable with
kubelet-mediated device access. Preferred shape on containerd 2.2.7: a
declarative CDI spec in the NixOS host config for /dev/dri/renderD128
plus its device-cgroup rule, requested by jellyfin via a cdi.k8s.io
annotation; VAAPI only, no /dev/kfd. Move device-metrics-exporter to a
NixOS host service either way (its metrics need /dev/kfd). Only if it
must stay in-cluster: rocm/k8s-device-plugin (exposes render + kfd).
Then: drop privileged: true, add supplementalGroups with the host
render GID, re-run the 2026-11-29 VAAPI benchmark as the gate (1080p
HEVC→AV1, zero dropped frames), flip jellyfin restricted. This
reverses decision 1 — record it in security.md when it lands.
