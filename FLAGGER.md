# Flagger (NGINX + Prometheus)

This repo installs Flagger via Flux using the OCI chart.

## Files in this repo
- HelmRepository: `gitops/clusters/microk8s-prod/infra/core/helmrepo-flagger.yaml`
- App manifests: `gitops/apps/flagger/`
  - `namespace.yaml`
  - `release.yaml`
  - `kustomization.yaml`

Ensure `gitops/clusters/microk8s-prod/infra/core/kustomization.yaml` includes `helmrepo-flagger.yaml`, and `gitops/apps/kustomization.yaml` includes `flagger/`.

## Key settings
Edit `gitops/apps/flagger/release.yaml` to adjust:
- `values.meshProvider` (currently `nginx`)
- `values.metricsServer` (Prometheus URL)
- `values.extraArgs` (feature flags, Slack user, etc.)

## Verify
```bash
kubectl -n flagger-system get pods
flux get helmreleases -A | grep flagger
```

## Notes
- Prometheus must be reachable from the Flagger namespace.
- If you use NetworkPolicies, allow Flagger -> Prometheus on 9090.
