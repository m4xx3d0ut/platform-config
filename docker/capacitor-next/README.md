# 1) Image build (multi-stage)

Create `docker/capacitor-next/Dockerfile`:

```Dockerfile
# docker/capacitor-next/Dockerfile
# Build a small image that embeds the Capacitor Next binary (next-v0.5.0)

FROM debian:bookworm-slim AS builder
ARG CAP_VERSION=next-v0.5.0
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates wget curl bash && rm -rf /var/lib/apt/lists/*
WORKDIR /work
# The official installer drops a binary named "next" into the CWD
RUN curl -fsSL https://gimlet.io/install-capacitor | bash -s -- ${CAP_VERSION}

# ---
FROM gcr.io/distroless/base-debian12
COPY --from=builder /usr/local/bin/next /usr/local/bin/next
USER 65532:65532
EXPOSE 3333
ENTRYPOINT ["/usr/local/bin/next"]
CMD ["--port","3333","--auth","static"]
```

Optional `.dockerignore` (same folder):

```gitignore
# docker/capacitor-next/.dockerignore
*
!Dockerfile
```

**Build & push** (from repo root):

```bash
# If you use buildx already:
docker buildx build --platform linux/amd64 \
  -f docker/capacitor-next/Dockerfile \
  -t reg.microk8s.core.home.arpa:32000/capacitor-next:next-v0.5.0 \
  --build-arg CAP_VERSION=next-v0.5.0 \
  .

docker push reg.microk8s.core.home.arpa:32000/capacitor-next:next-v0.5.0
```

> If your registry is **HTTP** (MicroK8s default), ensure your build host and nodes trust it as an *insecure registry* (containerd `hosts.toml` / Docker daemon `insecure-registries`).

---

# 2) Kustomize folder

Create `gitops/apps/capacitor-next/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: flux-system
resources:
  - sa-rbac.yaml
  - deploy.yaml
  - service.yaml
  - ingress.yaml
  - netpol.yaml        # safe to keep even without default-deny
```

## 2a) ServiceAccount & RBAC

By default we bind **read-only** (ClusterRole `view`). Change to `admin` if you want full control.

```yaml
# gitops/apps/capacitor-next/sa-rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: capacitor-next
  namespace: flux-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: capacitor-next-view
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: view
subjects:
  - kind: ServiceAccount
    name: capacitor-next
    namespace: flux-system
```

> **Why RBAC?** In `auth=static` mode, Capacitor Next serves the UI and proxies requests using the pod’s ServiceAccount. Binding to `view` keeps it safe in a homelab; bump to `edit`/`admin` if you want write actions.

## 2b) Deployment

```yaml
# gitops/apps/capacitor-next/deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: capacitor-next
  namespace: flux-system
spec:
  replicas: 1
  selector:
    matchLabels: { app: capacitor-next }
  template:
    metadata:
      labels: { app: capacitor-next }
    spec:
      serviceAccountName: capacitor-next
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: app
          image: reg.microk8s.core.home.arpa:32000/capacitor-next:next-v0.5.0
          imagePullPolicy: IfNotPresent
          args:
            - "--port"
            - "3333"
            - "--auth"
            - "static"
            # Optional: force a role for all visitors if supported by your release
            # - "--static-role"; "viewer"  # or "admin"
          ports:
            - containerPort: 3333
              name: http
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 500m, memory: 384Mi }
          readinessProbe:
            httpGet: { path: "/", port: 3333 }
            periodSeconds: 10
            timeoutSeconds: 3
          livenessProbe:
            httpGet: { path: "/", port: 3333 }
            periodSeconds: 20
            timeoutSeconds: 3
```

## 2c) Service

```yaml
# gitops/apps/capacitor-next/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: capacitor-next
  namespace: flux-system
spec:
  selector: { app: capacitor-next }
  ports:
    - name: http
      port: 3333
      targetPort: http
```

## 2d) Ingress (self-signed TLS, same pattern as classic)

```yaml
# gitops/apps/capacitor-next/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: capacitor-next
  namespace: flux-system
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/issuer: selfsigned-issuer
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  ingressClassName: nginx
  tls:
    - hosts: ["cap-next.core.home.arpa"]
      secretName: capacitor-next-tls
  rules:
    - host: cap-next.core.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: capacitor-next
                port:
                  number: 3333
```

## 2e) NetworkPolicy (allow ingress-nginx → app)

```yaml
# gitops/apps/capacitor-next/netpol.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-nginx-to-capacitor-next
  namespace: flux-system
spec:
  podSelector:
    matchLabels: { app: capacitor-next }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 3333
```

---

# 3) Wire into your apps kustomization

Edit `gitops/apps/kustomization.yaml` and add the new folder:

```diff
   - capacitor/issuer.yaml
+  - capacitor-next/
```

Commit and let Flux apply:

```bash
git add docker/capacitor-next \
        gitops/apps/capacitor-next \
        gitops/apps/kustomization.yaml

git commit -m "apps/capacitor-next: next-v0.5.0 in auth=static mode (homelab)"

git push

# force reconcile if you want now
flux reconcile kustomization apps -n flux-system
```

---

## Notes & toggles

* **Role scope**: switch the binding from `view` → `admin` by changing the `ClusterRole` in `sa-rbac.yaml` if you want full control from the UI.
* **Port**: change the container args and Service/Ingress ports if you prefer `9000`.
* **Registry**: if your registry is TLS-enabled with a self-signed cert, add a Node trust step (containerd `hosts.toml` with the CA) or push to the built-in MicroK8s registry (`localhost:32000`).
* **Zero-auth warning**: this endpoint has no login—keep it on your LAN-only homelab.







---









Great call. For `auth=static`, the clean + safe pattern is:

* put **AUTH** and **USERS** in a **Kubernetes Secret**,
* **SOPS-encrypt** that file in Git (you already do this elsewhere),
* wire the Deployment with `envFrom` so the pod reads the values from the Secret.

Below is exactly what I’d add/modify.

---

# 1) Create the Secret (SOPS-friendly)

`gitops/apps/capacitor-next/secret-auth.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: capacitor-next-auth
  namespace: flux-system
type: Opaque
stringData:
  AUTH: static
  # One user per line: email:bcrypt-hash
  USERS: |
    admin@example.com:$2y$12$REPLACE.ME.REPLACE.ME.REPLACE.ME
    # viewer1@example.com:$2y$12$REPLACE.ME.REPLACE.ME.REPLACE.ME
```

Generate a bcrypt hash (example command you shared):

```bash
htpasswd -bnBC 12 x 'mypassword' | cut -d: -f2
```

Paste the hash(s) into the `USERS:` block (one **email\:hash** per line).
Then encrypt in-place with SOPS (age):

```bash
sops -e -i gitops/apps/capacitor-next/secret-auth.yaml
```

> YAML tip: using a **block scalar** (`|`) avoids any quoting issues with `:` and `$` in bcrypt.

---

# 2) Mount the secret as env in the Deployment

Patch `gitops/apps/capacitor-next/deploy.yaml`:

```diff
 spec:
   replicas: 1
   selector:
     matchLabels: { app: capacitor-next }
   template:
     metadata:
       labels: { app: capacitor-next }
     spec:
       serviceAccountName: capacitor-next
+      restartPolicy: Always
       securityContext:
         runAsNonRoot: true
         seccompProfile: { type: RuntimeDefault }
       containers:
         - name: app
           image: reg.microk8s.core.home.arpa:32000/capacitor-next:next-v0.5.0
           imagePullPolicy: IfNotPresent
           args:
             - "--port"
             - "3333"
             - "--auth"
             - "static"
           ports:
             - containerPort: 3333
               name: http
+          envFrom:
+            - secretRef:
+                name: capacitor-next-auth
           resources:
             requests: { cpu: 100m, memory: 128Mi }
             limits:   { cpu: 500m, memory: 384Mi }
```

And include the secret in your app kustomization:

```diff
 # gitops/apps/capacitor-next/kustomization.yaml
 resources:
   - sa-rbac.yaml
   - deploy.yaml
   - service.yaml
   - ingress.yaml
   - netpol.yaml
+  - secret-auth.yaml
```

> When you change users/passwords later, **updating the Secret won’t restart** pods automatically. After pushing, do:
>
> ```bash
> kubectl -n flux-system rollout restart deploy/capacitor-next
> ```

---

# 3) How to model “admin” vs “view-only” in static mode

In `auth=static`, **every logged-in user ultimately acts with the Deployment’s ServiceAccount RBAC**, since there’s no per-user impersonation. So:

* If you want different privileges, run **two instances**:

  * **Admin UI**: SA bound to `admin` (or a narrow set you choose), Secret has your admin(s).
  * **Viewer UI**: SA bound to `view`, Secret has viewer accounts.
  * Give each a distinct host (e.g., `cap-next.core.home.arpa` and `cap-next-view.core.home.arpa`), or keep the viewer instance internal only.

This keeps RBAC enforcement server-side and avoids relying on just “hiding buttons” in the UI.

If later you want **true per-user RBAC**, switch that instance to the OIDC/impersonation setup we sketched before.

---

# 4) Operational tips

* **Rotation**: generate a new bcrypt and update the SOPS secret → commit → `rollout restart`.
* **Tests**: `kubectl -n flux-system port-forward svc/capacitor-next 3333:3333` then hit `http://localhost:3333`, log in with your static user.
* **Lockdown**: keep the Ingress on your LAN, and retain the NetPol allowing only `ingress-nginx` → app.
* **Port swap**: if you want 9000 instead of 3333, change `args`, Service, and Ingress ports in the existing files.

If you’d like, I can drop a second “viewer” instance manifest (minimal diffs: new SA+RBAC, a clone of the Deployment with a different name/host, and a separate `secret-auth-view.yaml`).







---








Added a full **viewer-only** instance to the canvas:

* its own folder `gitops/apps/capacitor-next-view/`
* SA+RBAC bound to `view`
* separate static-auth Secret (SOPS it)
* Deployment/Service/Ingress/NetPol (host `cap-next-view.core.home.arpa`)
* top-level kustomization diff and rollout steps

Two reminders:

* flip the **admin** instance’s ClusterRoleBinding to `admin` if you want write access there.
* add DNS `cap-next-view.core.home.arpa → 192.168.29.15` to match your ingress IP.

Want me to also switch both instances to port **9000** to match your classic Capacitor, or leave them on 3333?

