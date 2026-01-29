# Observability Stack (Public Overview)

This repo manages the observability stack with Flux. All credentials are **SOPS-encrypted** and must be edited via `sops`.

## Components
- **kube-prometheus-stack** (Prometheus, Alertmanager, Grafana)
- **Loki** (logs)
- **Tempo** (traces)
- **Mimir** (metrics long-term storage)
- **Alloy** (agent/collector)
- **MinIO** (object storage backend)

## Repo layout
- `gitops/apps/kube-prometheus-stack/`
  - `release.yaml`, `ingress.yaml`, `certificate-grafana.yaml`
  - `secret-grafana-admin.yaml` (SOPS)
  - `dashboards/` (Grafana dashboards)
- `gitops/apps/minio/` (SOPS root secret + HelmRelease)
- `gitops/apps/mimir/`, `gitops/apps/loki/`, `gitops/apps/tempo/`
- `gitops/apps/alloy/`

## Secrets (SOPS)
Edit in place:
```bash
sops -e -i gitops/apps/minio/secret-root.yaml
sops -e -i gitops/apps/mimir/secret-s3.yaml
sops -e -i gitops/apps/kube-prometheus-stack/secret-grafana-admin.yaml
```

## Verification
```bash
kubectl get pods -n monitoring
kubectl get pods -n loki
kubectl get pods -n tempo
kubectl get pods -n mimir
kubectl get pods -n minio

flux get kustomizations -A
flux get helmreleases -A
```

## Notes
- Object storage credentials are shared across Loki/Mimir/Tempo via SOPS secrets.
- Grafana dashboards live under `gitops/apps/kube-prometheus-stack/dashboards/`.
- Ingress/TLS settings are defined in the per-app `ingress.yaml` and certificate manifests.
