# Private CA on MicroK8s (Flux GitOps)

**cert-manager + trust-manager + CA Portal**
*Final state: “Secure mode” (HTTPS + HSTS) with a clean base/overlays layout*

## 0) What you get

* **Local Root CA** (cert-manager) and **ClusterIssuer** for internal TLS
* **trust-manager** bundle that fans the public root into labeled namespaces
* **CA Portal** website to download the CA in **PEM** and **DER**, with install steps
* **Overlays:** “bootstrap” (HTTP, no HSTS) and “secure” (HTTPS, HSTS). We run Secure in prod.

---

## 1) Prereqs

* MicroK8s with **NGINX Ingress** enabled
* Flux bootstrapped
* DNS for portal (e.g., `ca.core.home.arpa`) → Ingress address
* Repo layout under `gitops/` (examples below)

---

## 2) Repository layout (final, cycle-free)

```
gitops/
└─ apps/
   └─ ca-portal/
      ├─ base/
      │  ├─ deploy.yaml
      │  ├─ ingress.yaml         # HTTP-only; overlays patch TLS/HSTS
      │  ├─ kustomization.yaml   # generates ConfigMap from site/index.html
      │  ├─ namespace.yaml
      │  └─ site/index.html
      └─ overlays/
         ├─ bootstrap/
         │  └─ kustomization.yaml   # references ../../base (no TLS)
         └─ secure/
            ├─ certificate.yaml     # cert-manager Certificate (org-ca)
            ├─ kustomization.yaml   # references ../../base + patches
            └─ patch-ingress-secure.yaml
└─ infra/
   ├─ cert-manager/      # ns, HelmRelease, CA bootstrap (root + ClusterIssuer)
   ├─ trust-manager/     # HelmRelease (install/upgrade CRDs = Create)
   └─ trust-bundle/      # Bundle CR in separate Kustomization (no race)
└─ clusters/microk8s-prod/kustomizations/
   ├─ infra-cert-manager.yaml
   ├─ infra-trust-manager.yaml
   ├─ infra-trust-bundle.yaml   # dependsOn: infra-trust-manager
   └─ apps-ca-portal.yaml       # path -> ./gitops/apps/ca-portal/overlays/secure
```

> **Why this shape?** Keeping overlays **outside** the base prevents Kustomize parent/child cycles. Overlays point to `../../base`.

---

## 3) Helm repo (Jetstack)

`gitops/clusters/microk8s-prod/infra/core/helmrepo-jetstack.yaml`

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: jetstack
  namespace: flux-system
spec:
  interval: 1h
  url: https://charts.jetstack.io
```

---

## 4) cert-manager (app + CA bootstrap)

`gitops/infra/cert-manager/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata: { name: cert-manager }
```

`gitops/infra/cert-manager/release.yaml`

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: cert-manager
  namespace: cert-manager
spec:
  interval: 10m
  chart:
    spec:
      chart: cert-manager
      version: v1.15.3
      sourceRef: { kind: HelmRepository, name: jetstack, namespace: flux-system }
  install: { createNamespace: true }
  values: { installCRDs: true }
```

`gitops/infra/cert-manager/ca-bootstrap.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: bootstrap-selfsigned }
spec: { selfSigned: {} }
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: org-root-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: "Platform Internal Root CA"
  secretName: org-root-ca-secret
  duration: 87600h
  renewBefore: 720h
  privateKey: { algorithm: RSA, size: 4096 }
  issuerRef: { name: bootstrap-selfsigned, kind: ClusterIssuer }
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: org-ca }
spec:
  ca: { secretName: org-root-ca-secret }
```

`gitops/infra/cert-manager/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - release.yaml
  - ca-bootstrap.yaml
```

> Production hardening: keep root CA offline and use an in-cluster **intermediate**; clients still trust the root.

---

## 5) trust-manager (chart) + trust-bundle (CR)

**Split** chart and Bundle to avoid CRD race.

`gitops/infra/trust-manager/release.yaml`

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: trust-manager
  namespace: cert-manager
spec:
  interval: 10m
  install: { crds: Create }
  upgrade: { crds: Create }
  chart:
    spec:
      chart: trust-manager
      version: v0.10.0
      sourceRef: { kind: HelmRepository, name: jetstack, namespace: flux-system }
```

`gitops/infra/trust-manager/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [ release.yaml ]
```

`gitops/infra/trust-bundle/bundle.yaml`

```yaml
apiVersion: trust.cert-manager.io/v1alpha1
kind: Bundle
metadata:
  name: org-root-bundle
  namespace: cert-manager
spec:
  sources:
    - secret:
        name: org-root-ca-secret
        key: tls.crt      # no namespace field here
  target:
    configMap: { key: ca.crt }
    namespaceSelector:
      matchLabels: { trust-bundle: "true" }
```

`gitops/infra/trust-bundle/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [ bundle.yaml ]
```

---

## 6) CA Portal (base)

`gitops/apps/ca-portal/base/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ca-portal
  labels: { trust-bundle: "true" }
```

`gitops/apps/ca-portal/base/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - deploy.yaml
  - ingress.yaml
configMapGenerator:
  - name: ca-portal-site
    namespace: ca-portal
    files:
      - index.html=site/index.html
generatorOptions:
  disableNameSuffixHash: true
```

`gitops/apps/ca-portal/base/deploy.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: ca-portal, namespace: ca-portal }
spec:
  replicas: 1
  selector: { matchLabels: { app: ca-portal } }
  template:
    metadata: { labels: { app: ca-portal } }
    spec:
      initContainers:
        - name: make-der
          image: alpine:3.20
          command: ["/bin/sh","-c"]
          args:
            - |
              set -euo pipefail
              apk add --no-cache openssl
              cp /ca/ca.crt /work/org-root-ca.crt
              openssl x509 -outform der -in /ca/ca.crt -out /work/org-root-ca.der
          volumeMounts:
            - { name: ca-bundle, mountPath: /ca }
            - { name: downloads, mountPath: /work }
      containers:
        - name: nginx
          image: ghcr.io/nginxinc/nginx-unprivileged:alpine
          ports: [ { containerPort: 8080 } ]
          volumeMounts:
            - { name: site, mountPath: /usr/share/nginx/html }
            - { name: downloads, mountPath: /usr/share/nginx/html/downloads }
      volumes:
        - name: site
          configMap: { name: ca-portal-site }
        - name: downloads
          emptyDir: {}
        - name: ca-bundle
          configMap:
            name: org-root-bundle
            items: [ { key: ca.crt, path: ca.crt } ]
---
apiVersion: v1
kind: Service
metadata: { name: ca-portal, namespace: ca-portal }
spec:
  selector: { app: ca-portal }
  ports: [ { port: 80, targetPort: 8080 } ]
```

`gitops/apps/ca-portal/base/ingress.yaml` (HTTP; overlays patch it)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ca-portal
  namespace: ca-portal
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "false"
    nginx.ingress.kubernetes.io/hsts: "false"
    nginx.ingress.kubernetes.io/hsts-include-subdomains: "false"
    nginx.ingress.kubernetes.io/hsts-preload: "false"
spec:
  ingressClassName: nginx
  rules:
    - host: ca.core.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: ca-portal, port: { number: 80 } }
```

`gitops/apps/ca-portal/base/site/index.html`
*(short page with download links + install steps and a placeholder `SHA256: <fingerprint>` line)*

---

## 7) CA Portal overlays

**Bootstrap (HTTP only)**
`gitops/apps/ca-portal/overlays/bootstrap/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [ ../../base ]
# Defensive removal if tls ever sneaks in
patches:
  - target: { group: networking.k8s.io, version: v1, kind: Ingress, name: ca-portal, namespace: ca-portal }
    patch: |
      - op: remove
        path: /spec/tls
```

**Secure (HTTPS + HSTS)**
`gitops/apps/ca-portal/overlays/secure/certificate.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: ca-portal-tls, namespace: ca-portal }
spec:
  secretName: ca-portal-tls
  dnsNames: [ "ca.core.home.arpa" ]
  issuerRef: { name: org-ca, kind: ClusterIssuer }
```

`gitops/apps/ca-portal/overlays/secure/patch-ingress-secure.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ca-portal
  namespace: ca-portal
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    nginx.ingress.kubernetes.io/hsts: "true"
    nginx.ingress.kubernetes.io/hsts-include-subdomains: "false"
    nginx.ingress.kubernetes.io/hsts-preload: "false"
spec:
  tls:
    - hosts: [ "ca.core.home.arpa" ]
      secretName: ca-portal-tls
```

`gitops/apps/ca-portal/overlays/secure/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
  - certificate.yaml
patchesStrategicMerge:
  - patch-ingress-secure.yaml
```

---

## 8) Flux Kustomizations (cluster level)

**Order matters**: cert-manager → trust-manager → trust-bundle → apps

* `infra-cert-manager` → `./gitops/infra/cert-manager`
* `infra-trust-manager` → `./gitops/infra/trust-manager` (depends on cert-manager)
* `infra-trust-bundle` → `./gitops/infra/trust-bundle` (**depends on trust-manager**)
* `apps-ca-portal` → `./gitops/apps/ca-portal/overlays/secure` (**depends on trust-bundle**)

---

## 9) Fingerprint step (one time)

After `org-root-ca-secret` is Ready:

```bash
kubectl -n cert-manager get secret org-root-ca-secret -o jsonpath='{.data.tls\.crt}' | base64 -d > org-root-ca.crt
openssl x509 -noout -fingerprint -sha256 -in org-root-ca.crt
```

Paste the **SHA256** into the portal’s `index.html`. Commit & push.

---

## 10) Issue leaf certs (example: Grafana)

`gitops/apps/kube-prometheus-stack/certificate-grafana.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: grafana-tls, namespace: monitoring }
spec:
  secretName: grafana-tls
  dnsNames: [ "grafana.core.home.arpa" ]
  issuerRef: { name: org-ca, kind: ClusterIssuer }
```

`ingress.spec.tls[].secretName = grafana-tls`

---

## 11) Verify

```bash
# Flux objects
flux get kustomizations -A

# cert-manager + CA
kubectl -n cert-manager get pods,certificate,clusterissuer
kubectl get crd bundles.trust.cert-manager.io

# trust bundle projected
kubectl -n ca-portal get configmap org-root-bundle -o yaml | sed -n '1,40p'

# Portal (secure)
curl -I https://ca.core.home.arpa/ | grep -i strict-transport-security

# Leaf matches secret
echo | openssl s_client -connect grafana.core.home.arpa:443 -servername grafana.core.home.arpa -showcerts 2>/dev/null \
  | openssl x509 -noout -subject -issuer -fingerprint -sha256
kubectl -n monitoring get secret grafana-tls -o jsonpath='{.data.tls\.crt}' | base64 -d >/tmp/grafana.crt
openssl x509 -in /tmp/grafana.crt -noout -subject -issuer -fingerprint -sha256
```

---

## 12) Common pitfalls (and fixes)

* **Kustomize cycle**: overlays must be **sibling** of base. In overlays’ `kustomization.yaml`, reference **`../../base`** (not `../` nor `../../` pointing at the folder that contains overlays).
* **Bundle schema**: don’t put `namespace:` under `spec.sources.secret` for trust-manager v0.10.0.
* **HSTS gotcha**: if you ever served the portal with HSTS, Chrome can force HTTPS while in bootstrap. Clear `chrome://net-internals/#hsts` for the host, or use the **bootstrap overlay** hostname temporarily.
* **Nginx “Fake Certificate”**: means the Ingress secret isn’t referenced/ready. Ensure `certificate` Ready, `secret` present, `ingress.spec.tls[].secretName` correct. If needed, `rollout restart deploy/ingress-nginx-controller`.

---

## 13) Cleanup

Remove app folders and Flux Kustomizations; Flux will prune:

```bash
git rm -r gitops/apps/ca-portal gitops/infra/trust-bundle gitops/infra/trust-manager gitops/infra/cert-manager
# and their cluster kustomizations
git commit -m "cleanup: remove private CA stack"
git push
```

---

### Notes

* The portal only ever mounts the **public** cert via ConfigMap; it never sees the private key.
* For fleets, consider enabling Chrome/Chromium **ImportEnterpriseRoots** policy or importing your CA into NSS with `certutil`.
* Prefer an **offline root + in-cluster intermediate** for long-term ops.
