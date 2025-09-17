# Private CA + CA Portal (GitOps on MicroK8s)

**Goal:** Issue TLS certs from a local CA with cert‑manager, fan out the public CA using trust‑manager, and expose a small "CA Portal" web page so users can download & install the org CA on their devices.

This guide matches your repo layout and is **drop‑in ready**. Copy the files below into the stated paths, commit, and push. Then follow the short verification and post‑steps.

---

## Prerequisites

* MicroK8s cluster with NGINX Ingress enabled
* Flux bootstrap already present (`clusters/microk8s-prod/flux-system/...`)
* Local DNS entry you control (e.g. `ca.home.arpa`) resolving to your ingress address
* Repo layout as you shared (root contains `gitops/`)

---

## What you’ll add

* **Jetstack Helm repo** (so Flux can pull cert‑manager & trust‑manager)
* **cert‑manager app** (namespace, HelmRelease, CA bootstrap)
* **trust‑manager app** (HelmRelease + Bundle to publish CA into namespaces)
* **CA Portal app** (static site + generated downloads)
* **Flux Kustomizations** (already present in your tree; ensure the three Kustomizations point to these paths)

---

## 1) Add Jetstack HelmRepository

**File:** `gitops/clusters/microk8s-prod/infra/core/helmrepo-jetstack.yaml`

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

> If `clusters/microk8s-prod/infra/core/kustomization.yaml` explicitly lists resources, add this file to it.

---

## 2) cert‑manager app

**Dir:** `gitops/apps/cert-manager/`

**`namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cert-manager
```

**`release.yaml`**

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
      sourceRef:
        kind: HelmRepository
        name: jetstack
        namespace: flux-system
  install:
    createNamespace: true
  values:
    installCRDs: true
```

**`ca-bootstrap.yaml`**

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: bootstrap-selfsigned
spec:
  selfSigned: {}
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
  duration: 87600h     # ~10 years
  renewBefore: 720h    # 30 days
  privateKey:
    algorithm: RSA
    size: 4096
  issuerRef:
    name: bootstrap-selfsigned
    kind: ClusterIssuer
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: org-ca
spec:
  ca:
    secretName: org-root-ca-secret
```

**`kustomization.yaml`**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - release.yaml
  - ca-bootstrap.yaml
```

> Optional hardening: keep the **root CA offline** and use an **intermediate** in‑cluster. Client trust remains the same (trust the root); only the intermediate signs leaves.

---

## 3) trust‑manager app

**Dir:** `gitops/apps/trust-manager/`

**`release.yaml`**

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: trust-manager
  namespace: cert-manager
spec:
  interval: 10m
  chart:
    spec:
      chart: trust-manager
      version: v0.10.0
      sourceRef:
        kind: HelmRepository
        name: jetstack
        namespace: flux-system
```

**`bundle.yaml`**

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
        key: tls.crt
        namespace: cert-manager
  target:
    configMap:
      key: ca.crt
    namespaceSelector:
      matchLabels:
        trust-bundle: "true"
```

**`kustomization.yaml`**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - release.yaml
  - bundle.yaml
```

---

## 4) CA Portal app

**Dir:** `gitops/apps/ca-portal/`

**`namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ca-portal
  labels:
    trust-bundle: "true"   # receives the org-root-bundle ConfigMap
```

**`site-configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ca-portal-site
  namespace: ca-portal
data:
  index.html: |
    <!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Install Internal Root CA</title>
    <style>body{max-width:840px;margin:40px auto;font:16px/1.5 system-ui,Segoe UI,Roboto}code{background:#f3f3f3;padding:2px 4px;border-radius:4px}pre{background:#f8f8f8;padding:10px;border-radius:8px;overflow:auto}.card{border:1px solid #eee;border-radius:12px;padding:18px;margin:14px 0}a.button{display:inline-block;padding:10px 14px;border:1px solid #ddd;border-radius:8px;text-decoration:none}</style>
    </head><body>
    <h1>Install Internal Root CA</h1>
    <div class="card"><h3>Downloads</h3>
    <p><a class="button" href="/downloads/org-root-ca.crt">PEM (.crt)</a>
       <a class="button" href="/downloads/org-root-ca.der">DER (.der)</a></p>
    <p><strong>SHA-256 (expected):</strong> <code>PASTE-FINGERPRINT</code></p></div>
    <div class="card"><h3>Verify</h3><pre>openssl x509 -noout -fingerprint -sha256 -in ~/Downloads/org-root-ca.crt</pre></div>
    <div class="card"><h3>Install</h3>
    <p><b>Ubuntu/Debian</b></p><pre>sudo cp ~/Downloads/org-root-ca.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates</pre>
    <p><b>RHEL/Rocky</b></p><pre>sudo cp ~/Downloads/org-root-ca.crt /etc/pki/ca-trust/source/anchors/ && sudo update-ca-trust</pre>
    <p><b>macOS</b></p><pre>sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ~/Downloads/org-root-ca.crt</pre>
    <p><b>Windows</b></p><pre>certutil -f -addstore "Root" "%USERPROFILE%\Downloads\org-root-ca.cer"</pre>
    </div></body></html>
```

**`deploy.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ca-portal
  namespace: ca-portal
spec:
  replicas: 1
  selector:
    matchLabels: { app: ca-portal }
  template:
    metadata:
      labels: { app: ca-portal }
    spec:
      initContainers:
        - name: make-der
          image: alpine:3.20
          command: ["/bin/sh","-c"]
          args:
            - set -euo pipefail
              cp /ca/ca.crt /work/org-root-ca.crt
              openssl x509 -outform der -in /ca/ca.crt -out /work/org-root-ca.der
          volumeMounts:
            - { name: ca-bundle, mountPath: /ca }
            - { name: downloads, mountPath: /work }
      containers:
        - name: nginx
          image: ghcr.io/nginxinc/nginx-unprivileged:alpine
          ports: [{ containerPort: 8080 }]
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
            items:
              - { key: ca.crt, path: ca.crt }
---
apiVersion: v1
kind: Service
metadata:
  name: ca-portal
  namespace: ca-portal
spec:
  selector: { app: ca-portal }
  ports:
    - port: 80
      targetPort: 8080
```

**`ingress.yaml`**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ca-portal
  namespace: ca-portal
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"  # keep HTTP for bootstrap
spec:
  ingressClassName: nginx   # use your actual IngressClass (often "nginx" or "public" on MicroK8s)
  rules:
    - host: ca.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ca-portal
                port:
                  number: 80
```

**`kustomization.yaml`**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - site-configmap.yaml
  - deploy.yaml
  - ingress.yaml
```

---

## 5) Flux Kustomizations (cluster‑level)

You already created these and updated `path:` values. Ensure they use **these exact paths**:

**`gitops/clusters/microk8s-prod/kustomizations/infra-cert-manager.yaml`**

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infra-cert-manager
  namespace: flux-system
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/apps/cert-manager
  prune: true
  wait: true
  dependsOn:
    - name: infra-crds
```

**`gitops/clusters/microk8s-prod/kustomizations/infra-trust-manager.yaml`**

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infra-trust-manager
  namespace: flux-system
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/apps/trust-manager
  prune: true
  wait: true
  dependsOn:
    - name: infra-cert-manager
```

**`gitops/clusters/microk8s-prod/kustomizations/apps-ca-portal.yaml`**

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps-ca-portal
  namespace: flux-system
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/apps/ca-portal
  prune: true
  wait: true
  dependsOn:
    - name: infra-trust-manager
```

> Ensure `gitops/clusters/microk8s-prod/kustomizations/kustomization.yaml` includes these three Kustomizations as resources.

---

## 6) Commit, push, and reconcile

```bash
# From your repo root (already contains gitops/)
git add gitops/clusters/microk8s-prod/infra/core/helmrepo-jetstack.yaml \
        gitops/apps/cert-manager \
        gitops/apps/trust-manager \
        gitops/apps/ca-portal

git commit -m "feat: local CA + trust-manager + CA portal"
git push

# (Optional) Ask Flux to reconcile now
flux reconcile kustomization infra-cert-manager -n flux-system
flux reconcile kustomization infra-trust-manager -n flux-system
flux reconcile kustomization apps-ca-portal -n flux-system
```

Watch status:

```bash
flux get kustomizations -A
kubectl -n cert-manager get pods,certificate,clusterissuer
kubectl -n ca-portal get pods,svc,ingress,configmap
```

---

## 7) One‑time fingerprint step

After `org-root-ca-secret` is Ready, compute fingerprint and paste it into `site-configmap.yaml` (`PASTE-FINGERPRINT`):

```bash
kubectl -n cert-manager get secret org-root-ca-secret \
  -o jsonpath='{.data.tls\.crt}' | base64 -d > org-root-ca.crt
openssl x509 -noout -fingerprint -sha256 -in org-root-ca.crt
```

Commit the change and push. Users can now browse **`http://ca.home.arpa`**, download `.crt`/`.der`, verify, and install.

---

## 8) Upgrade the portal to HTTPS (after devices trust the CA)

**Add** `gitops/apps/ca-portal/certificate.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: ca-portal-tls
  namespace: ca-portal
spec:
  secretName: ca-portal-tls
  dnsNames:
    - ca.home.arpa
  issuerRef:
    name: org-ca
    kind: ClusterIssuer
```

**Patch** `gitops/apps/ca-portal/ingress.yaml` to enable TLS:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ca-portal
  namespace: ca-portal
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts: ["ca.home.arpa"]
      secretName: ca-portal-tls
  rules:
    - host: ca.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ca-portal
                port:
                  number: 80
```

**Add** to `gitops/apps/ca-portal/kustomization.yaml`:

```yaml
resources:
  - namespace.yaml
  - site-configmap.yaml
  - deploy.yaml
  - service.yaml
  - ingress.yaml
  - certificate.yaml
```

Commit & push; wait for the new TLS secret and Ingress to become Ready.

---

## 9) Use the CA for your services

Issue leaf certs via the cluster‑wide issuer and reference them in Ingresses:

**Example:** Grafana in `monitoring` namespace

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: grafana-tls
  namespace: monitoring
spec:
  secretName: grafana-tls
  dnsNames: ["grafana.home.arpa"]
  issuerRef:
    name: org-ca
    kind: ClusterIssuer
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: monitoring
spec:
  tls:
    - hosts: ["grafana.home.arpa"]
      secretName: grafana-tls
  rules:
    - host: grafana.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: grafana
                port:
                  number: 80
```

---

## 10) Validation & troubleshooting

* **IngressClass** name on MicroK8s can be `nginx` or `public` depending on addon/version:

  ```bash
  kubectl get ingressclass
  # adjust spec.ingressClassName accordingly
  ```
* **Bundle delivery:**

  ```bash
  kubectl -n ca-portal get configmap org-root-bundle -o yaml | grep -A2 data:
  ```

  Should contain `ca.crt` with a PEM root. If missing, ensure the `Bundle` exists and the namespace has label `trust-bundle: "true"`.
* **cert‑manager health:**

  ```bash
  kubectl -n cert-manager get pods
  kubectl get clusterissuer org-ca -o yaml | grep -i status -A3
  kubectl -n cert-manager describe certificate org-root-ca
  ```
* **Portal test:**

  ```bash
  curl -I http://ca.home.arpa/
  ```
* **Leaf cert test:**

  ```bash
  openssl s_client -connect grafana.home.arpa:443 -servername grafana.home.arpa </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
  ```

---

## 11) Notes & hardening

* The portal mounts **only the public cert** from `org-root-bundle`; it never has access to the private key.
* Consider **offline root + in‑cluster intermediate**; rotate intermediates without touching device stores.
* After enabling HTTPS on the portal, you can optionally add HSTS on the Ingress.
* If you lock down egress with NetworkPolicies, the portal needs **no egress**; cert‑manager may need egress for ACME only if you later adopt ACME flows.

---

## 12) Quick remove / cleanup

Delete the three app folders and their Kustomizations, then reconcile or let Flux prune:

```bash
git rm -r gitops/apps/ca-portal gitops/apps/trust-manager gitops/apps/cert-manager
# remove related Kustomizations under clusters/microk8s-prod/kustomizations/
# commit & push
```

---

**That’s it.** After this lands and you paste the fingerprint, your users can visit `http://ca.home.arpa`, install the CA, and your internal `*.home.arpa` services will be trusted via `ClusterIssuer org-ca`. Enjoy!

