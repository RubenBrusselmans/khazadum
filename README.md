# Khazad-dûm

>*The stone doors slowly swing open, rumbling deeply. The Fellowship enters Moria. Gandalf places a crystal onto the top of his staff; Aragorn follows last, casting a last glance at the water. Moonlight floods into the shadowy chamber.*
>
>Gimli: "Soon, Master Elf, you will enjoy the fabled hospitality of the Dwarves! Roaring fires, malt beer, ripe meat off the bone. This, my friend, is the home of my cousin, Balin."
>
>*Gandalf brings his hand around his staff, blowing upon the crystal. It glows.*
>
>Gimli: "And they call it a mine. A mine!"
>
>Boromir: "This is no mine, it's a homelab!"

## Repository

The GitHub repository is a read-only mirror. This project is self-hosted with [Forgejo](https://forgejo.org/).

## Components

- Kubernetes: [K3s](https://k3s.io/)
- Git: [Forgejo](https://forgejo.org/)
- CI: [Woodpecker](https://woodpecker-ci.org/)
- CD: [Flux CD](https://fluxcd.io)
- Certificates: [cert-manager](https://cert-manager.io/)
- Secrets: [SOPS](https://getsops.io/) + [age](https://github.com/FiloSottile/age)
- Monitoring: [kube-prometheus-stack](https://github.com/prometheus-operator/kube-prometheus)
- Logging: [Loki](https://grafana.com/oss/loki/) + [Alloy](https://grafana.com/oss/alloy-opentelemetry-collector/)
- Alerting: [matrix-alertmanager-receiver](https://github.com/metio/matrix-alertmanager-receiver)
- Backups: [restic](https://restic.net/) to [Proton Drive using rclone](https://rclone.org/protondrive/)
- SSO: [Keycloak](https://www.keycloak.org/)

## Layout

```
apps/               # application manifests
clusters/khazadum/  # flux configuration
infrastructure/     # infrastructure manifests
.woodpecker/        # pipeline
.sops.yaml          # secrets configuration
renovate.json       # automatic update config
```

## Reference

```sh
# list containers inside pod
kubectl get pods -n observability -o jsonpath='{.spec.containers[*].name}' \
 kube-prometheus-stack-grafana-5db86f7cc-hqr65

# list containers inside pod using deployment name
kubectl get -n observability -o jsonpath='{.spec.template.spec.containers[*].name}' \
 deployments/kube-prometheus-stack-grafana

# enter one of the containers in the pod
kubectl exec -it -n observability deployments/kube-prometheus-stack-grafana -c grafana -- /bin/sh

# common flux commands
flux get all -A                    # list all resources & status
flux get kustomizations -A         # list all kustomizations & status
flux get helmreleases -A           # list all Helm releases & status
flux get sources all -A            # list all sources & status
flux get sources git -A            # list git sources & status
flux get sources helm -A           # list helm sources & status
flux check                         # controllers & CRDs healthy?
flux suspend kustomization app     # pause reconciliation (troubleshooting)
flux resume kustomization app      # resume reconciliation

# trigger a reconciliation of sources and resources
flux reconcile kustomization flux-system --with-source  # update the parent / operator first
flux reconcile kustomization app_name --with-source     # next update / build the application

# show all flux objects that are not ready
flux get all -A --status-selector ready=false

# looking for controller errors
flux logs --all-namespaces --level=error

# show flux warning events
kubectl get events -n flux-system --field-selector type=Warning

# list all sources & status with kubectl
kubectl get gitrepositories.source.toolkit.fluxcd.io -A
kubectl get helmrepositories.source.toolkit.fluxcd.io -A

# list all kustomizations or Helm releases & status with kubectl
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A
kubectl get helmreleases.helm.toolkit.fluxcd.io -A
kubectl get helmcharts.source.toolkit.fluxcd.io -A
```

## Inspiration

https://github.com/awesome-selfhosted/awesome-selfhosted
