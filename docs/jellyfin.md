# Jellyfin

Media server (linuxserver image, `latest@sha256:` pinned and updated by
Renovate, see [renovate.md](renovate.md)). Transcoding uses the host GPU via a
`/dev/dri` hostPath mount.

## Benchmark record (2026-11-29)

Single 1080p HEVC → AV1 transcode, browser client, 4 Mbps cap to force
the transcode: VAAPI 504 fps (21x realtime) at 245m CPU; software
`libsvtav1` 234 fps (9.76x realtime) at 6710m CPU. Zero dropped frames
either way. Software is viable for one stream but collides with host
workloads (gaming KVM runs concurrently) — hence the GPU stays. Two
concurrent software AV1 transcodes would saturate the 5600G.

## `privileged: true` is required: removing it breaks GPU device access

The devices cgroup is the kernel's per-container list of device files a
process may open. containerd/k3s does not add hostPath device nodes
(`/dev/dri/*`, `/dev/kfd`) to that allowlist for unprivileged pods, so the
kernel refuses every `open()` with EPERM, no matter what groups, caps or
uid the container runs as.

Three de-privileging attempts, all reverted on 2026-08-22, hit the
devices-cgroup wall:

1. `supplementalGroups: [303, 26]` + drop ALL caps.
   (`supplementalGroups` is a docker-runtime pattern that kubernetes doesn't
   wire into the device allowlist.)
2. Bounded caps for linuxserver's s6 init. Learned along the way: s6
   must start as root, and the ROCm exporter (AMD's GPU userspace stack)
   needs root-writable `/etc/metrics`, `/var/log`, `/var/run`.
3. Root + zero caps.

The same applies to device-metrics-exporter (ROCm/GPU exporter, lives in
this repo: `infrastructure/observability/device-metrics-exporter/`).

The device-plugin route (`rocm/k8s-device-plugin` advertising
`amd.com/gpu`) was considered and rejected: on a single exclusive GPU
it would de-privilege at most one pod, and the exporter needs
privileged `/dev/kfd` access for its metrics regardless. Both pods
stay privileged by decision; the reasoning is in
[security.md](security.md).

## Verification gotcha

ffmpeg listing `*_vaapi` encoders in the logs is build-time info, not
device access. Probe real device access in an exec shell:

```sh
kubectl -n jellyfin exec -it deployment/jellyfin -- sh -c ': < /dev/dri/renderD128 && echo OK'
```

## Other facts

- `PUID=1001` / `PGID=100` (linuxserver convention) for the media files on
  the hostPath volumes.
- Volumes: `/data/crypt/jellyfin` (config), `/data/crypt/media` (media,
  shared with nextcloud), `/dev/dri` (GPU).
- `strategy: Recreate` + `replicas: 1`.