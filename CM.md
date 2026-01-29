# CM Static Site Deployment Guide

This guide documents the **CM** static site deployment managed by Flux.

## Overview
- **Namespace:** `web`
- **Image:** `registry.example.internal:32000/cm:latest`
- **Ingress host:** `cm.example.internal` (TLS)
- **Replicas:** 2 (RollingUpdate)

All manifests live under `gitops/apps/cm/`.

## Repo structure
```
gitops/apps/cm/
--- kustomization.yaml
--- namespace.yaml
--- deployment.yaml
--- service.yaml
--- ingress.yaml
```

## Update the image tag
```bash
yq -i '.spec.template.spec.containers[0].image = "registry.example.internal:32000/cm:2025.01.15-1"' \
  gitops/apps/cm/deployment.yaml
```

Commit and let Flux reconcile.

## Verify
```bash
kubectl -n web get deploy,svc,ingress,pods
kubectl -n web rollout status deploy/cm
```

## Notes
- TLS settings are defined in `gitops/apps/cm/ingress.yaml`.
- Resource requests/limits are defined in `gitops/apps/cm/deployment.yaml`.
