# AGENTS.md

State repo for a single node K3s cluster (tower.khazadum.net).
GitOps components: Forgejo, Woodpecker CI, Flux CD.
Observability: Grafana, Prometheus, Alertmanager, Loki, Alloy.
Security: SOPS/age, cert-manager, Keycloak.
Backups: restic & rclone.

## Rules

- Never git commit or push, everything is reviewed by the user.
- Propose a conventional commits message after every change.
- Prefer flux reconcile ks app --with-source over kubectl apply.
- Never delete a Flux KS to roll back because prune: true.
- Always resume a suspended flux app before deletion (for cleanup).
- Never hand-edit a digest or version, modify the renovate policy.
- When using Helm, prefer OCI charts for digest pinning.
- RollingUpdate deadlocks on single node, use Recreate + replicas: 1.
- CI-built images: pin `latest@sha256:<digest>`.
- Secrets are managed with SOPS/age, only the user can see them.
- Only the user can execute sops --encrypt or --decrypt.
- Always git pull --rebase at the beginning of a session.
- Every app goes in a separate namespace.
- NetworkPolicy is default-deny ingress with traefik allow.
- Resolve digest with docker buildx imagetools inspect <ref>.
- Namespace PSA labels enforce: restricted where possible.
- Privileged: true is required for pods with GPU access.
- Persistent data is claimed through per-app PVCs.
- Data shared with host uses static hostPath PV pairs.
