# Improvement roadmap

Findings from a full audit of the manifests, done 2026-11-20, ranked by
how much cluster improvement they buy per hour of work. Items are removed
once they are done, so everything here is still open. New findings get
added at the bottom; the numbering only changes when an item is removed.

## 1. Hermes de-root: research

The hermes-agent image is s6-overlay based with no published rootless
variant. Options: request one upstream, build a wrapper image, or
accept root. Low priority — single internal-facing workload, digests
pinned, network default-deny.

## 2. Migrate app data from hostPath to PVCs

The storage-model change that lifts the hostPath blocker: PSA baseline
forbids hostPath volumes, so the eleven `enforce: privileged`
namespaces cannot be lowered until their data moves to PVCs (k3s
local-path provisioner would do). Biggest scope of all the items —
worth splitting per-app once started — but it unlocks `baseline` for
most of the fleet and makes the single-node storage story inspectable
via kubectl instead of ssh.

