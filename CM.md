# step 0 — assumptions

* Flux is installed and pointed at your repo (I’ll call it `platform-config`).
* Ingress NGINX is running, and DNS for `cm.core.home.arpa` (or your chosen host) resolves to your ingress IP.
* Your nodes can pull from `reg.microk8s.core.home.arpa:32000` (containerd trusts the registry / CA).

---

# step 1 — repo layout

Create a new app folder. Example:

```
gitops/
  apps/
    cm/
      kustomization.yaml
      namespace.yaml
      deployment.yaml
      service.yaml
      ingress.yaml
```

---

# step 2 — manifests (minimal + production-safe)

**gitops/apps/cm/namespace.yaml**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: web
  labels:
    app.kubernetes.io/part-of: cm
```

**gitops/apps/cm/deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cm
  namespace: web
  labels:
    app: cm
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cm
  template:
    metadata:
      labels:
        app: cm
    spec:
      securityContext:
        runAsNonRoot: true
      containers:
        - name: cm
          image: reg.microk8s.core.home.arpa:32000/cm:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
              name: http
          readinessProbe:
            httpGet:
              path: /
              port: http
          livenessProbe:
            httpGet:
              path: /
              port: http
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

**gitops/apps/cm/service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cm
  namespace: web
spec:
  selector:
    app: cm
  ports:
    - port: 80
      targetPort: http
      name: http
  type: ClusterIP
```

**gitops/apps/cm/ingress.yaml**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cm
  namespace: web
  annotations:
    # uncomment if you use cert-manager and a ClusterIssuer
    # cert-manager.io/cluster-issuer: local-ca
spec:
  ingressClassName: nginx
  rules:
    - host: cm.core.home.arpa
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: cm
                port:
                  number: 80
  # enable if you have TLS; ensure a cert exists for the host above
  # tls:
  #   - hosts: [cm.core.home.arpa]
  #     secretName: cm-tls
```

**gitops/apps/cm/kustomization.yaml**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - deployment.yaml
  - service.yaml
  - ingress.yaml
commonLabels:
  app.kubernetes.io/name: cm
  app.kubernetes.io/instance: cm
```

---

# step 3 — tell Flux to reconcile this path

You likely already have a top-level Flux `Kustomization` that points at `gitops/apps`. If so, just add `cm` to that folder’s `kustomization.yaml` or resource list. If not, create a dedicated Flux `Kustomization`:

**flux-system Kustomization (one-time)**

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: app-cm
  namespace: flux-system
spec:
  interval: 1m
  path: ./gitops/apps/cm
  prune: true
  wait: true
  timeout: 2m
  targetNamespace: web
  sourceRef:
    kind: GitRepository
    name: platform-config   # <- your existing GitRepository name
    namespace: flux-system
```

Commit and push:

```bash
git add gitops/apps/cm
git commit -m "apps/cm: deploy static site via Flux"
git push
```

---

# step 4 — verify

```bash
kubectl -n web get deploy,svc,ingress
kubectl -n web rollout status deploy/cm
# quick check through the ingress (replace with your LB IP if needed)
curl -H "Host: cm.core.home.arpa" http://<INGRESS_IP>/
```

---

# step 5 — day-2 updates (images)

### option A — simple & explicit

Tag your image immutably and bump it in `deployment.yaml`.

```bash
# build and push
docker build -t reg.microk8s.core.home.arpa:32000/cm:2025.09.05-1 .
docker push reg.microk8s.core.home.arpa:32000/cm:2025.09.05-1

# update the manifest
yq -i '.spec.template.spec.containers[0].image="reg.microk8s.core.home.arpa:32000/cm:2025.09.05-1"' gitops/apps/cm/deployment.yaml
git commit -am "cm: bump image to 2025.09.05-1"
git push
```

Flux will reconcile and roll the Deployment.

### option B — GitOps image automation (optional)

If you want Flux to track tags and auto-PR or commit bumps:

* Add an `ImageRepository` for `reg.microk8s.core.home.arpa:32000/cm`
* Add an `ImagePolicy` (e.g., semver or alphabetical)
* Add an `ImageUpdateAutomation` targeting your repo/path

> Note: make sure your image-reflector/automation controllers can reach and authenticate to your registry (and trust its TLS, if applicable). Keep tags immutable.

---

# step 6 — (optional) tighten network access

Limit pod traffic to the ingress controller only:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cm-allow-ingress
  namespace: web
spec:
  podSelector:
    matchLabels:
      app: cm
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx
      ports:
        - port: 8080
          protocol: TCP
```

(Tune selectors to match your ingress controller’s labels.)

---

## that’s it

This gives you a clean, reproducible Flux flow: manifests live in Git, Flux reconciles, and you update by pushing new image tags (or let Flux automate it). If you want, tell me your existing Flux `GitRepository` and top-level `Kustomization` names and I’ll tailor the tiny bits (paths/names/labels) to match your repo exactly.

