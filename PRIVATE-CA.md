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









---








Here are **two clean ways** to issue leaf certs for Grafana using your local `ClusterIssuer org-ca`. Pick **A (recommended)** for explicit control, or **B** if you prefer the Ingress-annotation flow.

---

# A) Recommended: **Explicit Certificate object** (no cert-manager annotations on Ingress)

1. Add a `Certificate` for Grafana:

```yaml path=platform-config/gitops/apps/kube-prometheus-stack/certificate-grafana.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: grafana-tls
  namespace: monitoring
spec:
  secretName: grafana-tls
  dnsNames:
    - grafana.core.home.arpa
  issuerRef:
    name: org-ca
    kind: ClusterIssuer
  privateKey:
    algorithm: RSA
    size: 2048
  # Optional tuning:
  # duration: 2160h        # 90d
  # renewBefore: 360h      # 15d
  # keystores:             # if you ever need JKS/PKCS12 for Java apps
  #   pkcs12:
  #     create: false
```

2. Update the Ingress to **remove** the cert-manager annotation and (optionally) use `spec.ingressClassName`:

```yaml path=platform-config/gitops/apps/kube-prometheus-stack/ingress.yaml mode=EDIT
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: monitoring
  annotations:
    # kubernetes.io/ingress.class: nginx   # (legacy) remove if you use spec.ingressClassName
    # cert-manager.io/cluster-issuer: git-local  # remove; Certificate handles issuance
spec:
  ingressClassName: nginx
  tls:
    - hosts: [grafana.core.home.arpa]
      secretName: grafana-tls
  rules:
    - host: grafana.core.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: kube-prometheus-stack-grafana
                port:
                  number: 80
```

3. Include the Certificate in your app kustomization:

```yaml path=platform-config/gitops/apps/kube-prometheus-stack/kustomization.yaml mode=EDIT
resources:
  # ...existing resources...
  - certificate-grafana.yaml
```

Flux will apply the `Certificate`, cert-manager will mint `grafana-tls` via `org-ca`, and the Ingress will serve it.

---

# B) Alternative: **Ingress annotation**-driven issuance

If you like the simpler “Ingress only” model, just switch the issuer annotation to `org-ca` and keep the TLS secret reference:

```yaml path=platform-config/gitops/apps/kube-prometheus-stack/ingress.yaml mode=EDIT
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: monitoring
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: org-ca   # <-- use your local CA
spec:
  tls:
    - hosts: [grafana.core.home.arpa]
      secretName: grafana-tls
  rules:
    - host: grafana.core.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: kube-prometheus-stack-grafana
                port:
                  number: 80
```

cert-manager will watch the Ingress and create/manage `grafana-tls` for you.

---

## Tips / patterns

* **Use one global ClusterIssuer** (`org-ca`) and point all app certs at it.

* If you have **multiple hosts** on the same Ingress, add them to `spec.dnsNames` (A) or to the TLS hosts list (B).

* A **wildcard** cert is fine for convenience:

  ```yaml
  dnsNames:
    - '*.core.home.arpa'
  ```

  then set `secretName: wildcard-core-home-arpa` and reuse it across Ingresses. (Wildcard covers one level only, not `a.b.core.home.arpa`.)

* Verify issuance:

  ```bash
  kubectl -n monitoring get certificate grafana-tls -o wide
  kubectl -n monitoring describe certificate grafana-tls
  kubectl -n monitoring get secret grafana-tls -o yaml | grep -E 'tls.crt|tls.key'
  ```

If you want, I can drop in ready-to-go certs for Prometheus and Alertmanager too (hostnames + files) to keep the whole kube-prometheus stack consistent.














Nice dump — this tells us exactly what’s wrong:

1. **trust-manager CRD isn’t present** yet, so applying your `Bundle` fails:

```
no matches for kind "Bundle" in version "trust.cert-manager.io/v1alpha1"
```

2. You tried `kubectl -n trust-manager …` but your HelmRelease installs **into `cert-manager`**. So looking in `trust-manager` ns will always be empty.
3. There’s a small race: you apply **`release.yaml` and `bundle.yaml` in the same Kustomization**. On a fresh install the CRD doesn’t exist when Flux dry-runs the Bundle.

Below is a **drop-in fix** that aligns paths + removes the CRD race.

---

# ️✅ What to change (minimal diffs)

## 1) Split trust-manager into two folders (release vs bundle)

**Move files:**

* keep `gitops/infra/trust-manager/release.yaml` where it is
* create a **new** folder for the Bundle only

```diff
gitops/infra/
- trust-manager/
-   kustomization.yaml        # will now include only release.yaml
-   release.yaml
-   bundle.yaml               # ← MOVE to new folder
+ trust-bundle/
+   kustomization.yaml
+   bundle.yaml
```

**A. Update `gitops/infra/trust-manager/kustomization.yaml` to only include the HelmRelease:**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - release.yaml
```

**B. Create `gitops/infra/trust-bundle/kustomization.yaml`:**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - bundle.yaml
```

**C. Move the file `gitops/infra/trust-manager/bundle.yaml` → `gitops/infra/trust-bundle/bundle.yaml` (contents unchanged).**

> Why: Flux will install the Helm chart first (which brings the CRD), then apply the Bundle from a **separate** Kustomization that *depends on* the first.

---

## 2) Make Helm CRDs explicit for trust-manager

Add the CRD handling knobs to the HelmRelease so Flux creates/updates CRDs cleanly:

```yaml
# file: gitops/infra/trust-manager/release.yaml  (ADD/EDIT these sections)
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: trust-manager
  namespace: cert-manager
spec:
  interval: 10m
  install:
    crds: Create     # <- ensure CRDs installed on first install
  upgrade:
    crds: Create     # <- ensure CRDs kept up to date on upgrades
  chart:
    spec:
      chart: trust-manager
      version: v0.10.0
      sourceRef:
        kind: HelmRepository
        name: jetstack
        namespace: flux-system
```

---

## 3) Wire up Flux Kustomizations (paths + dependencies)

Your repo tree shows these folders exist:

* `gitops/infra/cert-manager`
* `gitops/infra/trust-manager`
* `gitops/infra/trust-bundle` (new)
* `gitops/apps/ca-portal`

Make sure the **cluster** kustomizations point to those paths and depend in order:

**A. cert-manager (no change if you already have it right):**

```yaml
# gitops/clusters/microk8s-prod/kustomizations/infra-cert-manager.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infra-cert-manager
  namespace: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/infra/cert-manager
  prune: true
  wait: true
  interval: 10m
  dependsOn:
    - name: infra-crds
```

**B. trust-manager (HelmRelease only):**

```yaml
# gitops/clusters/microk8s-prod/kustomizations/infra-trust-manager.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infra-trust-manager
  namespace: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/infra/trust-manager
  prune: true
  wait: true
  interval: 10m
  dependsOn:
    - name: infra-cert-manager
```

**C. NEW: trust-bundle (the `Bundle` CR only):**

```yaml
# gitops/clusters/microk8s-prod/kustomizations/infra-trust-bundle.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infra-trust-bundle
  namespace: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/infra/trust-bundle
  prune: true
  wait: true
  interval: 10m
  dependsOn:
    - name: infra-trust-manager
```

**D. CA portal should wait for the bundle (so the ConfigMap exists):**

```yaml
# gitops/clusters/microk8s-prod/kustomizations/apps-ca-portal.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps-ca-portal
  namespace: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: platform-config
  path: ./gitops/apps/ca-portal
  prune: true
  wait: true
  interval: 10m
  dependsOn:
    - name: infra-trust-bundle      # <- was infra-trust-manager before
```

**E. Include the new kustomization in your root list:**

```yaml
# gitops/clusters/microk8s-prod/kustomizations/kustomization.yaml
resources:
  # ...existing entries...
  - infra-cert-manager.yaml
  - infra-trust-manager.yaml
  - infra-trust-bundle.yaml     # <- add this
  - apps-ca-portal.yaml
```

---

## 4) Grafana leaf certs (quick sanity)

You already added:

* `gitops/apps/kube-prometheus-stack/certificate-grafana.yaml`
* `gitops/apps/kube-prometheus-stack/ingress.yaml`

Make sure these align:

**`certificate-grafana.yaml`**

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: grafana-tls
  namespace: monitoring
spec:
  secretName: grafana-tls
  dnsNames:
    - grafana.core.home.arpa
  issuerRef:
    name: org-ca
    kind: ClusterIssuer
```

**`ingress.yaml`** (no cert-manager annotation needed when using a Certificate)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: monitoring
spec:
  ingressClassName: nginx           # or your class
  tls:
    - hosts: [grafana.core.home.arpa]
      secretName: grafana-tls
  rules:
    - host: grafana.core.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: kube-prometheus-stack-grafana
                port:
                  number: 80
```

**Ensure it’s included:**

```yaml
# gitops/apps/kube-prometheus-stack/kustomization.yaml
resources:
  # ...existing...
  - certificate-grafana.yaml
  - ingress.yaml
```

---

# ️🔎 Verify in-cluster

After you commit/push, run:

```bash
# Reconcile in order
flux reconcile kustomization infra-cert-manager -n flux-system
flux reconcile kustomization infra-trust-manager -n flux-system

# trust-manager pods & CRDs (note namespace!)
kubectl -n cert-manager get deploy,po | grep trust-manager
kubectl get crd bundles.trust.cert-manager.io

# Now the bundle
flux reconcile kustomization infra-trust-bundle -n flux-system
kubectl -n ca-portal get configmap org-root-bundle -o yaml | sed -n '1,80p'

# Portal can now proceed
flux reconcile kustomization apps-ca-portal -n flux-system

# Grafana cert should go Ready
kubectl -n monitoring get certificate grafana-tls -o wide
kubectl -n monitoring get secret grafana-tls
```

If `bundles.trust.cert-manager.io` shows up, the “no matches for kind Bundle” error will disappear on the next apply.

---

## ️Heads-up from your logs

* The repeated “Dependencies do not meet ready condition” for `apps-ca-portal` was because it depended on `infra-trust-manager` (chart), but the **Bundle CR** still wasn’t created. Switching the dependency to `infra-trust-bundle` fixes that.
* You looked for trust-manager in `-n trust-manager`. Your HelmRelease installs it into **`cert-manager`**. Always check that ns.

---

If you want, I can also add an **intermediate CA** flow (offline root + in-cluster intermediate) to the doc and wire a second ClusterIssuer (e.g., `org-intermediate`) without changing the portal.










Good news: trust-manager is up and the **Bundle CRD exists**. The remaining blocker is just the **schema on your Bundle**.

## What’s wrong (from your logs)

* `Bundle/cert-manager/org-root-bundle … .spec.sources[0].secret.namespace: field not declared in schema`
  → In trust-manager **v0.10.0**, the `secret` source does **not** support a `namespace` field. Sources are implicitly resolved **in the Bundle’s namespace** (yours is `cert-manager`), so you don’t need it anyway.

Everything else (CRD, controller pod, deps) looks fine.

---

## 1) Fix the Bundle manifest

**Edit** `gitops/infra/trust-bundle/bundle.yaml` (or wherever you moved the Bundle to) and **remove** the `namespace:` field under `spec.sources[0].secret`.

```diff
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
-       namespace: cert-manager
  target:
    configMap:
      key: ca.crt
    namespaceSelector:
      matchLabels:
        trust-bundle: "true"
```

Commit & push.

---

## 2) Reconcile in order

```bash
# Make sure the chart + CRDs are applied (already good in your logs, but harmless)
flux reconcile kustomization infra-trust-manager -n flux-system

# Now the Bundle itself
flux reconcile kustomization infra-trust-bundle -n flux-system
```

Expected result:

```bash
kubectl -n ca-portal get configmap org-root-bundle -o yaml | sed -n '1,40p'
# shows data.ca.crt: |-
```

(That ConfigMap will also appear in any other namespace labeled `trust-bundle: "true"`.)

---

## 3) Portal + leaf cert quick checks

```bash
# Portal depends on bundle; reconcile it next
flux reconcile kustomization apps-ca-portal -n flux-system

# Portal pods should run and have the downloads dir populated
kubectl -n ca-portal get pods
kubectl -n ca-portal exec deploy/ca-portal -- ls -l /usr/share/nginx/html/downloads

# Root cert presence inside the pod (mounted from ConfigMap via initContainer)
kubectl -n ca-portal exec deploy/ca-portal -- head -n 3 /usr/share/nginx/html/downloads/org-root-ca.crt
```

**Grafana leaf cert:**

```bash
kubectl -n monitoring get certificate grafana-tls -o wide
kubectl -n monitoring get secret grafana-tls
kubectl -n monitoring describe certificate grafana-tls | sed -n '1,120p'
```

If the `Certificate` isn’t Ready, check the CA and issuers:

```bash
kubectl -n cert-manager get certificate org-root-ca
kubectl get clusterissuer org-ca -o yaml | sed -n '1,80p'
kubectl -n cert-manager get secret org-root-ca-secret
```

---

## 4) Sanity on paths/deps

From your tree and logs you’ve got this right now:

* Helm repo: `clusters/microk8s-prod/infra/core/helmrepo-jetstack.yaml` ✅
* Chart install: `gitops/infra/trust-manager/release.yaml` (namespace **cert-manager**) ✅
  with `install/upgrade.crds: Create` (keep those!)
* Bundle: `gitops/infra/trust-bundle/bundle.yaml` ✅
* Cluster kustomizations:

  * `infra-cert-manager` → `./gitops/infra/cert-manager` ✅
  * `infra-trust-manager` → `./gitops/infra/trust-manager` (dependsOn: infra-cert-manager) ✅
  * `infra-trust-bundle` → `./gitops/infra/trust-bundle` (**dependsOn: infra-trust-manager**) ✅
  * `apps-ca-portal` → `./gitops/apps/ca-portal` (**dependsOn: infra-trust-bundle**) ✅

If you want me to generate the exact `git diff` patch for the Bundle edit, say the word and I’ll output it ready to paste. The `ai-system/gateway` failures in your logs are unrelated to CA/trust-manager.










Great progress — your CA is issuing leaf certs and the bundle is fanning out. Two things to button up now:

1. add clear, copy-paste install instructions to the portal page, and
2. fix your SOPS situation so you can actually edit that page.

---

## 1) Drop-in portal content with install instructions

Paste this into `gitops/apps/ca-portal/site-configmap.yaml` (replace the whole `data.index.html` value). Keep the `SHA256:` line updated with your fingerprint.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ca-portal-site
  namespace: ca-portal
data:
  index.html: |
    <!doctype html>
    <html lang="en">
    <head>
      <meta charset="utf-8" />
      <meta name="viewport" content="width=device-width,initial-scale=1" />
      <title>Install Internal Root CA</title>
      <style>
        body{max-width:860px;margin:40px auto;font:16px/1.5 system-ui,Segoe UI,Roboto;color:#111}
        code{background:#f4f4f4;padding:2px 6px;border-radius:4px}
        pre{background:#fafafa;border:1px solid #eee;padding:10px;border-radius:10px;overflow:auto}
        .card{border:1px solid #eaeaea;border-radius:14px;padding:18px;margin:16px 0}
        .grid{display:grid;gap:12px}
        .btn{display:inline-block;padding:10px 14px;border:1px solid #ddd;border-radius:10px;text-decoration:none}
      </style>
    </head>
    <body>
      <h1>Install Our Internal Root CA</h1>
      <p>Download the certificate for your device and verify its fingerprint before trusting it.</p>

      <div class="card grid">
        <div><strong>Downloads</strong></div>
        <div>
          <a class="btn" href="/downloads/org-root-ca.crt">PEM (.crt)</a>
          <a class="btn" href="/downloads/org-root-ca.der">DER (.der)</a>
        </div>
        <div><strong>Expected SHA-256 fingerprint</strong></div>
        <div><code>SHA256: ENC[AES256_GCM,data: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,iv:B22UWPr0A2JIgCy9EOFm0tjZPfbZYKazC3UewIZtI6k=,tag:aagQo8htG4Lyss0coQyGJQ==,type:str]</code></div>
      </div>

      <div class="card">
        <h3>Verify fingerprint</h3>
        <p><b>Linux/macOS</b></p>
        <pre>openssl x509 -noout -fingerprint -sha256 -in ~/Downloads/org-root-ca.crt</pre>
        <p><b>Windows (PowerShell)</b></p>
        <pre>Get-FileHash -Path "$env:USERPROFILE\Downloads\org-root-ca.cer" -Algorithm SHA256</pre>
      </div>

      <div class="card">
        <h3>Install on your device</h3>

        <p><b>Ubuntu/Debian</b></p>
<pre>sudo cp ~/Downloads/org-root-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates</pre>

        <p><b>RHEL/Rocky/Alma</b></p>
<pre>sudo cp ~/Downloads/org-root-ca.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust</pre>

        <p><b>macOS</b></p>
<pre>sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ~/Downloads/org-root-ca.crt</pre>

        <p><b>Windows</b> (local machine)</p>
<pre>certutil -f -addstore "Root" "%USERPROFILE%\Downloads\org-root-ca.cer"</pre>

        <p><b>iOS/iPadOS</b></p>
        <p>Download the <b>DER</b> file, go to <i>Settings → General → VPN & Device Management</i> (or <i>Profiles</i>), install the profile, then enable full trust under <i>Settings → General → About → Certificate Trust Settings</i>.</p>

        <p><b>Android</b></p>
        <p>Download the <b>DER</b> file → <i>Settings → Security → Encryption & credentials → Install a certificate → CA certificate</i>. (Best is via MDM as a <i>system</i> CA.)</p>

        <p><b>Firefox (Linux)</b></p>
        <p>Enable enterprise roots (preferred) or import the PEM into your profile:</p>
<pre># Enterprise roots (policy)
about:config → set <b>security.enterprise_roots.enabled</b> to <b>true</b></pre>
      </div>

      <div class="card">
        <h3>Notes</h3>
        <ul>
          <li>After installing, restart browsers/apps to pick up the new trust store.</li>
          <li>Wildcard certs cover one label only (e.g. <code>*.core.home.arpa</code>).</li>
          <li>If something still shows “untrusted,” the app may use its own CA store—point it to the PEM.</li>
        </ul>
      </div>
    </body>
    </html>
```

### Make sure the downloads appear

Your init container likely ran before the bundle existed **and** Alpine didn’t have `openssl` installed. Ensure your init container includes `apk add --no-cache openssl` (as I suggested earlier), then roll the pod:

```bash
kubectl -n ca-portal rollout restart deploy/ca-portal
kubectl -n ca-portal exec deploy/ca-portal -- ls -l /usr/share/nginx/html/downloads
```

You should see `org-root-ca.crt` and `org-root-ca.der`.

---

## 2) Fix SOPS so you can edit the page

Your `.sops.yaml` encrypts **all** `gitops/**.yaml` keys named `data|stringData`. The portal page is a **ConfigMap** with `data`, so SOPS encrypted it. The error shows the file is encrypted to a different age recipient:

* file recipient: `age140hrm8…`
* your local key: `age1fj0w4…`

You have two paths:

### A) (If you can) decrypt with the original key

Get the private key corresponding to `age140hrm8…` (whoever originally set up SOPS). Put it in your `SOPS_AGE_KEY_FILE`, then:

```bash
sops -d -i gitops/apps/ca-portal/site-configmap.yaml          # decrypt in place
# Optionally add your key as a recipient for future:
sops updatekeys -y -i gitops/apps/ca-portal/site-configmap.yaml
```

### B) (Recommended here) exclude this one file from SOPS

This page isn’t secret; excluding it avoids key wrangling.

1. **Add an exclusion rule at the top** of `.sops.yaml` so SOPS won’t encrypt this file:

```yaml
creation_rules:
  - path_regex: ^gitops/apps/ca-portal/site-configmap\.yaml$
    encrypted_regex: '^$'     # encrypt nothing in this file
  - path_regex: ^gitops/.+\.ya?ml$
    encrypted_regex: '^(data|stringData)$'
    age: 'age140hrm82vxn9t6mk8h6mwml063x525cqf5d0sy2qvv73v8ecq6c2s6kyv3x'
  - path_regex: ^live-export/secrets/.+\.ya?ml$
    encrypted_regex: '^(data|stringData)$'
    age: 'age140hrm82vxn9t6mk8h6mwml063x525cqf5d0sy2qvv73v8ecq6c2s6kyv3x'
```

2. **Replace the file with plaintext** (we bypass decryption by recreating it):

```bash
git rm --cached gitops/apps/ca-portal/site-configmap.yaml
# recreate the file and paste the HTML ConfigMap above (plaintext)
$EDITOR gitops/apps/ca-portal/site-configmap.yaml
git add gitops/apps/ca-portal/site-configmap.yaml .sops.yaml
git commit -m "CA portal: plaintext site-configmap + install instructions"
git push
```

Flux will reapply, and you can edit the HTML freely going forward.

> Alternative (also works): put the HTML under `binaryData:` instead of `data:` (your .sops.yaml only encrypts `data|stringData`). You’d base64 the file and mount it the same way. But the exclusion rule above is simpler.

---

## 3) Quick post-checks

```bash
# Bundle present in portal ns (✅ you have this)
kubectl -n ca-portal get cm org-root-bundle -o jsonpath='{.data.ca\.crt}' | head

# Portal downloads populated
kubectl -n ca-portal exec deploy/ca-portal -- ls -l /usr/share/nginx/html/downloads

# Page loads
curl -I http://ca.core.home.arpa/
```

If you want, I can also add optional extras to the page:

* a downloadable **.mobileconfig** for iOS,
* a **.reg** file or GPO XML for Windows enterprise distribution,
* Linux **Firefox policy** snippet that enables `security.enterprise_roots.enabled`.
