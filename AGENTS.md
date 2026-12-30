# AGENTS.md

State repo for a single node K3s cluster (tower.khazadum.net), managed by Flux.
Component list: [README.md](README.md).

## Rules

- Never `git commit` or push, everything is reviewed by the user.
- Propose a conventional commits message after every change.
- Always `git pull --rebase` at the beginning of a session.
- Prefer `flux reconcile ks app --with-source` over `kubectl apply`.
- Never `kubectl apply` a resource Flux owns (field-manager conflicts).
- Never delete a Flux KS to roll back because `prune: true`.
- Always resume a suspended flux app before deletion (for cleanup).
- Never hand-edit a digest or version, modify the renovate policy.
- Never add `image:` overrides to HelmRelease values (unfixable formats).
- When using Helm, prefer OCI charts for digest pinning.
- CI-built images: pin `latest@sha256:<digest>`.
- Resolve digest with `docker buildx imagetools inspect <ref>`.
- RollingUpdate deadlocks on single node, use Recreate + `replicas: 1`.
- Every app goes in a separate namespace.
- NetworkPolicy is default-deny ingress with traefik allow.
- Namespace PSA labels enforce: restricted where possible.
- GPU pods: use `dri.khazadum.net/gpu` (device plugin in
  `infrastructure/gpu/`), not `privileged: true`. s6 images must run as root — PSA baseline is their ceiling.
- Persistent data is claimed through per-app PVCs.
- Data shared with host uses static hostPath PV pairs.
- Secrets are managed with SOPS/age, only the user can see them.
- Only the user can execute `sops --encrypt` or `--decrypt`.

## Verify before and after every push

YAML parse-check (same as CI, `.woodpecker/validate.yaml`):

```sh
python3 - <<'EOF'
import yaml, glob, sys
bad = 0
for f in sorted(sum((glob.glob(p + "/**/*.yaml", recursive=True)
                     for p in ("apps", "infrastructure", "clusters", ".woodpecker")), [])):
    try:
        list(yaml.safe_load_all(open(f)))
    except yaml.YAMLError as e:
        bad = 1
        print(f"FAIL {f}: {e}")
sys.exit(bad)
EOF
```

After push: `flux get ks`, `flux reconcile ks <app> --with-source`,
`kubectl -n <ns> get pods`.
