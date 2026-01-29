# Capacitor Next (Admin + Read-Only) -- Build & Deploy

This repo ships two Flux-managed deployments:
- **Admin UI**: `gitops/apps/capacitor-next` (basic auth enabled)
- **Read-only UI**: `gitops/apps/capacitor-next-ro` (no auth)

## 1) Build and push the image
```bash
# from repo root
REGISTRY=registry.example.internal:32000
TAG=next-v0.5.0

docker build -f docker/capacitor-next/Dockerfile \
  -t ${REGISTRY}/capacitor-next:${TAG} \
  --build-arg CAP_VERSION=${TAG} \
  .

docker push ${REGISTRY}/capacitor-next:${TAG}
```

## 2) Deploy via Flux (already wired)
The manifests live under:
- `gitops/apps/capacitor-next/`
- `gitops/apps/capacitor-next-ro/`

Key files:
- `deploy.yaml` -- Deployment and image tag
- `service.yaml` -- ClusterIP service
- `ingress.yaml` -- Ingress host + TLS secret
- `certificate-*.yaml` -- cert-manager Certificate
- `secret-auth.yaml` -- SOPS-encrypted basic auth (admin UI)
- `kubeconfig-cm.yaml` / `*-ro-kubeconfig` -- in-cluster kubeconfig for the UI

## 3) Configure hostnames and TLS
Update the hostnames in:
- `gitops/apps/capacitor-next/ingress.yaml`
- `gitops/apps/capacitor-next-ro/ingress.yaml`

If you change hosts, also update the matching `certificate-*.yaml` files.

## 4) Basic auth (admin UI)
The admin Ingress uses NGINX basic auth with `capacitor-next-auth`.
Edit the SOPS secret in place:
```bash
sops -e -i gitops/apps/capacitor-next/secret-auth.yaml
```
Generate an htpasswd line:
```bash
htpasswd -bnBC 12 admin 'choose-a-strong-password'
```
Put the bcrypt line under `stringData.auth` in `secret-auth.yaml`.

## 5) Verification
```bash
kubectl -n flux-system get deploy,svc,ingress
kubectl -n flux-system rollout status deploy/capacitor-next
kubectl -n flux-system rollout status deploy/capacitor-next-ro
```

## Troubleshooting
- **Registry pull failures**: ensure nodes trust `REGISTRY` or configure HTTP registry mirrors.
- **Auth prompt missing**: verify the Ingress has `nginx.ingress.kubernetes.io/auth-*` annotations and the secret exists.
- **UI cannot talk to cluster**: verify the kubeconfig ConfigMap is mounted and the ServiceAccount has the expected RBAC.
