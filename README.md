# Platform Config: MicroK8s + Gitea (+ Actions) → Export → GitOps

This repo captures how we deploy Gitea on MicroK8s, add a Gitea Actions runner, create our configuration repo in Gitea, and export the cluster/node config back into this repo (with Secrets encrypted). It also outlines the next steps toward GitOps.

## What this assumes

* MicroK8s with `ingress`, `dns`, and `metallb` add-ons (or equivalents) enabled.
* `microk8s helm3` available.
* cert-manager installed and a **selfsigned Issuer** in `git-local`.
* `ingress-nginx` present and listening for TCP services (we’ll use SSH on `32222`).
* These tools on the node/admin box: `jq`, `yq` (v4), `sops` (v3.10+), `age`.
* Repo layout already initialized (this repo) with `tools/export-all.sh`.

> Tip: we export live state. That’s great for disaster-recovery and drift audit. For GitOps, we’ll later carve out “intent” manifests/values from those exports.

---

## 1) Networking: CoreDNS forwards for `*.core.home.arpa`

Apply CoreDNS overrides (so pods resolve `gitea.core.home.arpa` etc.):

```bash
kubectl -n kube-system apply -f helm-gitea-test/coredns-configmap.yaml
kubectl -n kube-system rollout restart deploy/coredns
kubectl -n kube-system rollout status deploy/coredns
```

Quick check:

```bash
kubectl run -it dnscheck --rm --restart=Never --image=busybox:1.36 -- \
  sh -c 'nslookup gitea.core.home.arpa'
```

---

## 2) Namespace

```bash
kubectl get ns git-local >/dev/null 2>&1 || kubectl create ns git-local
```

---

## 3) Storage: bind PV to PVC (re-use existing repo path)

`helm-gitea-test/git-repos-pv.yaml` should point to your host path (where Gitea repos live). Then:

```bash
kubectl apply -f helm-gitea-test/git-repos-pv.yaml
kubectl -n git-local apply -f helm-gitea-test/git-repos-pvc.yaml

kubectl get pv git-repos-pv
kubectl -n git-local get pvc git-repos-pvc -o wide
```

Expect both to be **Bound**.

---

## 4) (Optional) Runner ConfigMap

Only if your Gitea values reference it:

```bash
# only if values.yaml uses actions.existingConfigMap/gitea-act-runner-config
kubectl -n git-local apply -f helm-gitea-test/act-runner-configmap.yaml
```

---

## 5) Ingress-NGINX TCP mapping for SSH

We expose SSH on the controller via TCP service `32222 → git-local/gitea-ssh:22`.

Verify:

```bash
kubectl -n ingress-nginx get cm ingress-nginx-tcp -o yaml | sed -n '/^data:/,$p'
kubectl -n ingress-nginx get deploy -l app.kubernetes.io/component=controller \
  -o jsonpath='{.items[0].spec.template.spec.containers[0].args}' | grep -q tcp-services-configmap \
  || echo "WARNING: controller missing --tcp-services-configmap arg"
```

Test (after install below):

```bash
nc -zv <ingress-ip> 32222
ssh -p 32222 git@gitea.core.home.arpa -o StrictHostKeyChecking=no
```

---

## 6) Deploy Gitea via Helm

Use chart values that **mount your existing PVC** (let the chart manage the `data` volume). For chart v12+, the key is `persistence.claimName` (not `existingClaim`) and `create: false`.

**values.yaml (relevant bits):**

```yaml
namespace: git-local

persistence:
  enabled: true
  create: false          # do not create new PVC
  claimName: git-repos-pvc
  storageClass: ""
  accessModes: [ReadWriteMany]
  size: 20Gi
  mountPath: /data

service:
  http: { type: ClusterIP, port: 3000 }
  ssh:  { type: ClusterIP, port: 22 }

gitea:
  config:
    server:
      PROTOCOL: http
      DOMAIN: gitea.core.home.arpa
      ROOT_URL: https://gitea.core.home.arpa/
      SSH_DOMAIN: gitea.core.home.arpa
      SSH_PORT: 32222
      START_SSH_SERVER: true
      LFS_START_SERVER: true
    actions:
      ENABLED: true
  admin:
    username: core_admin
    password: <redacted>
    email: you@example.com

ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/issuer: selfsigned-issuer
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
  hosts:
  - host: gitea.core.home.arpa
    paths:
    - path: /
      pathType: Prefix
  tls:
  - secretName: gitea-core-tls
    hosts: [gitea.core.home.arpa]
```

Install:

```bash
helm repo add gitea-charts https://dl.gitea.com/charts || true
helm repo update
helm upgrade --install gitea gitea-charts/gitea -n git-local -f helm-gitea-test/values.yaml

kubectl -n git-local rollout status deploy/gitea
kubectl -n git-local get pods,svc,ingress
```

HTTP/Ingress quick check:

```bash
curl -I https://gitea.core.home.arpa/
```

> If you used a cert-manager **Certificate** for SANs, wait for it to be Ready and ensure `gitea.core.home.arpa` is present.

---

## 7) Deploy the Gitea Actions runner

The runner uses a separate chart. We register with the instance token from the Gitea UI.

```bash
# In the Gitea UI: Site Admin → Actions → Runners → Registration Token (instance-level)
export GITEA_INSTANCE_REG_TOKEN="<paste-from-ui>"

# Secret for runner registration
kubectl -n git-local create secret generic gitea-runner-token \
  --from-literal=GITEA_RUNNER_REGISTRATION_TOKEN="$GITEA_INSTANCE_REG_TOKEN" \
  --dry-run=client -o yaml | kubectl apply -f -
```

Create values for the runner (includes optional CA mount for TLS):

```bash
cat > actions.values.yaml <<'EOF'
enabled: true
existingSecret: "gitea-runner-token"
existingSecretKey: "GITEA_RUNNER_REGISTRATION_TOKEN"
giteaRootURL: "https://gitea.core.home.arpa"

statefulset:
  actRunner:
    # remove 'insecure: true' once CA trust is wired
    config: |
      log:
        level: info
      cache:
        enabled: false
      runner:
        # insecure: true

  # (optional) trust cluster CA/cert for HTTPS to Gitea
  extraVolumes:
    - name: ca-cert
      configMap:
        name: gitea-ca-cert
  extraVolumeMounts:
    - name: ca-cert
      mountPath: /etc/ssl/certs/gitea-ca.crt
      subPath: ca.crt
      readOnly: true
EOF
```

> If using a self-signed chain, create the CA configmap:
>
> ```bash
> kubectl get secret -n git-local gitea-core-tls -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
> kubectl -n git-local create configmap gitea-ca-cert --from-file=ca.crt --dry-run=client -o yaml | kubectl apply -f -
> ```

Install runner:

```bash
git clone https://gitea.com/gitea/helm-actions.git
helm -n git-local upgrade --install gitea-actions ./helm-actions -f actions.values.yaml

kubectl -n git-local rollout status sts/gitea-actions-act-runner
```

Runner should show up in Gitea UI under **Site Admin → Actions → Runners**.

---

## 8) Create the platform-config repo in Gitea and push this repo

In Gitea UI: **New Repository** → `platform-config` (private), then:

```bash
# from the repo working directory (this README lives here)
git init -b main
git remote add origin ssh://git@gitea.core.home.arpa:32222/<ORG_OR_USER>/platform-config.git

git add .
git commit -m "Bootstrap: README + tooling"
git push -u origin main
```

---

## 9) Export live cluster state back into this repo

### 9.1 SOPS setup (Age)

Generate an age key (one time):

```bash
mkdir -p ~/.config/sops/age
age-keygen -o ~/.config/sops/age/keys.txt
grep "# public key:" ~/.config/sops/age/keys.txt
```

Put the **public** key into `.sops.yaml` at repo root:

```yaml
creation_rules:
  - path_regex: ^live-export/secrets/.+\.ya?ml$
    encrypted_regex: '^(data|stringData)$'
    age: 'age1your_public_key_here'
```

> Important: `age:` should be a **single string**, not a YAML list.

### 9.2 Run the exporter

From repo root:

```bash
chmod +x tools/export-all.sh
./tools/export-all.sh --helm --include-crds --encrypt-secrets
```

What it does:

* Exports **cluster-scoped** and **namespaced** objects (cleaned of server-managed fields) under `live-export/kubernetes/...`
* Exports Helm `values.yaml`, `values-all.yaml`, and rendered `manifest.yaml` under `live-export/helm/<ns>/<release>/`
* Exports all CRDs into `live-export/kubernetes/cluster-scoped/crds/all-crds.yaml`
* Moves all Secrets to `live-export/secrets/<ns>/<name>.yaml` and **SOPS-encrypts** them
* Prints a summary and cleans `.tmp/`

Verify Secrets are encrypted:

```bash
grep -RIn --include='*.yaml' '^sops:' live-export/secrets && echo "OK: encrypted"
```

Commit the export:

```bash
git add -A
git commit -m "Live export: k8s + helm (+crds); secrets encrypted"
git push
```

---

## 10) (Optional) Adopt existing repos in Gitea

If `/data` points at an existing repositories directory, in Gitea UI go to:
**Site Admin → Repositories → Unadopted → Search → Adopt**.

---

## 11) Next steps: move toward GitOps

* Create **intent** under `gitops/`:

  * Put curated chart values into `gitops/apps/gitea/values.yaml`
  * Define Flux `HelmRelease`/Kustomize (or Argo `Application`) in `gitops/clusters/microk8s-prod/`
  * Keep Kubernetes Secrets as SOPS-encrypted files checked into `gitops/`
* Bootstrap Flux (example):

  ```bash
  flux bootstrap git \
    --url=ssh://git@gitea.core.home.arpa:32222/<ORG_OR_USER>/platform-config.git \
    --branch=main \
    --path=gitops/clusters/microk8s-prod
  ```
* Gradually stop “live changes”; let the controller reconcile.

---

## Troubleshooting

* **SOPS error `cannot unmarshal !!seq into string`**
  In `.sops.yaml`, make `age:` a **string**:

  ```yaml
  age: 'age1...'
  ```

  not a YAML list.

* **Runner TLS verification fails**
  Ensure your cert contains `gitea.core.home.arpa` SAN and the runner trusts the CA:

  * Create a cert-manager `Certificate` with the right DNS names.
  * Mount the CA into the runner (`extraVolumes`/`extraVolumeMounts`).
  * Remove `insecure: true` from runner config once CA is trusted.

* **Ingress SSH (32222) not reachable**
  Confirm `ingress-nginx-tcp` ConfigMap has `32222: "git-local/gitea-ssh:22"` and the controller has `--tcp-services-configmap` arg.

* **Export produced `v1..yaml` APIService**
  Our exporter normalizes this to `v1.core` (core group). If you see stale filenames, remove and re-export.

---

## Repo structure (quick reference)

```
live-export/
  helm/<ns>/<release>/{values.yaml,values-all.yaml,manifest.yaml}
  kubernetes/
    cluster-scoped/<kind>/<name>.yaml
    namespaces/<ns>/<kind>/<name>.yaml
  secrets/<ns>/<secret>.yaml  # SOPS-encrypted
apps/
  gitea/app.ini               # only if tuned in-pod
gitops/
  clusters/microk8s-prod/
  apps/gitea/
tools/
  export-all.sh               # one-button exporter (cleans .tmp on exit)
microk8s-host/
  args/ system/               # host-level tweaks (optional)
```

---

That’s it—deploy, run, export, encrypt, commit.






You can still delete because the **policy objects never got created** — your cluster has the VAP API (kubectl returns “No resources found”, not “no matches”), but Flux didn’t apply your two YAMLs.

Here’s the tight path to get them applied and enforced:

# 1) Make sure Flux is actually applying that folder

In `gitops/clusters/microk8s-prod/kustomizations/`, create (or update) an index `kustomization.yaml` that lists **all** the Kustomization CRs in that folder, including the new `infra-policies.yaml`.

```yaml
# gitops/clusters/microk8s-prod/kustomizations/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - apps.yaml
  - infra-core.yaml
  - infra-crds.yaml
  - infra-policies.yaml
```

(If this file already exists, just add `infra-policies.yaml` to `resources:`.)

# 2) Keep your two policy files (with the earlier fixes)

You already added:

* `gitops/infra-policies/kustomization.yaml`  ✅
* `gitops/infra-policies/deny-capacitor-ro-writes.yaml`  ✅
* `gitops/infra-policies/deny-capacitor-ro-writes-binding.yaml`  ✅

Make sure the binding uses `matchResources.resourceRules` (not top-level `operations`) and the policy name matches exactly.

# 3) Reconcile and confirm the CRs exist

```bash
git add -A
git commit -m "wire infra-policies into cluster kustomization index"
git push

# Kick the parent that owns the kustomizations folder.
# (Replace NAME below with whatever Kustomization points to ./gitops/clusters/microk8s-prod.
# Common names are 'cluster', 'microk8s-prod' or 'flux-system'. If unsure, list them:)
kubectl -n flux-system get kustomizations.kustomize.toolkit.fluxcd.io

# Then reconcile that root Kustomization, for example:
flux reconcile kustomization microk8s-prod -n flux-system

# Now you should see your child Kustomization show up:
kubectl -n flux-system get kustomization infra-policies -o wide

# And the policy objects:
kubectl get validatingadmissionpolicies
kubectl get validatingadmissionpolicybindings
```

# 4) Test a real write (RBAC will still say “yes”; admission should block it)

```bash
POD=$(kubectl -n flux-system get pod -o name | head -n1)

# should be DENIED by the policy
kubectl -n flux-system delete $POD \
  --as=system:serviceaccount:flux-system:capacitor-next-ro \
  --as-group=system:serviceaccounts \
  --as-group=system:serviceaccounts:flux-system \
  --as-group=system:authenticated
```

You should now get a validating admission **deny** with your custom message. If you want this to apply **only** in `flux-system`, add a namespace selector to the **Binding**:

```yaml
spec:
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: flux-system
    resourceRules:
      - apiGroups: ["", "*"]
        apiVersions: ["*"]
        operations: ["CREATE","UPDATE","DELETE"]
        resources: ["*/*", "*"]
```

> Tip: if `kubectl get kustomization infra-policies -n flux-system` shows **NotFound**, the folder isn’t being applied by any parent Kustomization. The index file in step 1 is what guarantees Flux picks it up.



---



Yep — Flux isn’t applying your **infra-policies** because there’s no Flux **Kustomization CR** in the cluster that points at `./gitops/clusters/microk8s-prod/kustomizations` (so your new `infra-policies.yaml` file never gets created as a CR). You only have three child Kustomizations present: `apps`, `infra-core`, `infra-crds`.

You’ve got two clean ways to fix it. Pick one.

# Option 1 (recommended): add a “root” Kustomization CR for the kustomizations folder

Create a Flux Kustomization that syncs `gitops/clusters/microk8s-prod/kustomizations` (which contains `apps.yaml`, `infra-core.yaml`, `infra-crds.yaml`, **and** your new `infra-policies.yaml`).

```yaml
# gitops/clusters/microk8s-prod/flux-system/cluster-root.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: cluster-root
  namespace: flux-system
spec:
  interval: 10m
  prune: true
  wait: true
  path: ./gitops/clusters/microk8s-prod/kustomizations
  sourceRef:
    kind: GitRepository
    name: platform-config
    namespace: flux-system
```

Then commit & push, and **apply this one file once** so Flux starts managing that folder:

```bash
git add gitops/clusters/microk8s-prod/flux-system/cluster-root.yaml
git commit -m "Add root Kustomization to sync kustomizations/"
git push

kubectl apply -f gitops/clusters/microk8s-prod/flux-system/cluster-root.yaml
flux reconcile kustomization cluster-root -n flux-system
kubectl -n flux-system get kustomizations   # should now list infra-policies too
```

# Option 2: one-time apply just the infra-policies CR

If you don’t want a root Kustomization yet, just apply the single CR so Flux starts syncing `gitops/infra-policies`:

```bash
kubectl apply -f gitops/clusters/microk8s-prod/kustomizations/infra-policies.yaml
flux reconcile kustomization infra-policies -n flux-system
```

---

## Also fix the Binding schema (tiny tweak)

Make sure your **Binding** uses `resourceRules` (that’s where `operations` belongs). Example:

```yaml
# gitops/infra-policies/deny-capacitor-ro-writes-binding.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: deny-capacitor-ro-writes-binding
spec:
  policyName: deny-capacitor-ro-writes
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: flux-system  # or {} for all namespaces
    resourceRules:
      - apiGroups: ["", "apps", "batch"]
        apiVersions: ["*"]
        operations: ["CREATE","UPDATE","DELETE"]
        resources:
          - pods
          - pods/exec
          - pods/ephemeralcontainers
          - pods/attach
          - deployments
          - replicasets
          - statefulsets
          - daemonsets
          - jobs
          - cronjobs
```

Policy stays as you had it:

```yaml
# gitops/infra-policies/deny-capacitor-ro-writes.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: deny-capacitor-ro-writes
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["", "apps", "batch"]
        apiVersions: ["*"]
        operations: ["*"]
        resources: ["*"]
  validations:
    - expression: request.userInfo.username != "system:serviceaccount:flux-system:capacitor-next-ro"
      message: "capacitor-next-ro is view-only; write-like operations are blocked by policy."
```

---

## Verify it’s working

After the CR exists and reconciles:

```bash
kubectl get validatingadmissionpolicies
kubectl get validatingadmissionpolicybindings

# try a write as the RO SA
POD=$(kubectl -n flux-system get pod -o name | head -n1)
kubectl -n flux-system delete $POD \
  --as=system:serviceaccount:flux-system:capacitor-next-ro \
  --as-group=system:serviceaccounts \
  --as-group=system:serviceaccounts:flux-system \
  --as-group=system:authenticated
# expect: Denied with your policy message
```

If you still see “No resources found” for VAP/VAPB, Flux isn’t applying that folder yet — circle back to Option 1/2 above.




---



# TODO: add to docs

You’re super close—the only reason Option 1 isn’t reconciling is that the **`cluster-root` Kustomization CR doesn’t exist in the cluster yet.** Flux can’t “discover” it from Git; you need to `kubectl apply` that one file once.

Do this:

1. **Apply the root CR**

```bash
kubectl apply -f gitops/clusters/microk8s-prod/flux-system/cluster-root.yaml
```

2. **Kick both source and the new Kustomization**

```bash
flux reconcile source git platform-config -n flux-system
flux reconcile kustomization cluster-root -n flux-system
kubectl -n flux-system get kustomizations
```

You should now see `cluster-root` listed. Shortly after, you should also see a **new** child Kustomization named `infra-policies` (since `cluster-root` points at `gitops/clusters/microk8s-prod/kustomizations`, which contains `infra-policies.yaml`).

3. **Confirm the child exists & is healthy**

```bash
kubectl -n flux-system get kustomization infra-policies -o wide
flux events -n flux-system | grep infra-policies -i
```

4. **Verify the policies were created**

```bash
kubectl get validatingadmissionpolicies
kubectl get validatingadmissionpolicybindings
```

If those still say “No resources found”, two quick checks:

* **Make sure the folder kustomize includes the file.** `gitops/clusters/microk8s-prod/kustomizations/kustomization.yaml` must list `infra-policies.yaml`. (Your tree looks good, but the kustomization file itself needs that resource line.)
* **VAP API present?**

  ```bash
  kubectl api-resources | grep -i ValidatingAdmissionPolicy
  ```

  If nothing prints, your API server build doesn’t expose VAP; use the RBAC-only “deny” approach I shared earlier.

5. **(Optional now) direct-apply fallback**
   If you prefer to skip the root for the moment, just apply the single child CR:

```bash
kubectl apply -f gitops/clusters/microk8s-prod/kustomizations/infra-policies.yaml
flux reconcile kustomization infra-policies -n flux-system
```

6. **Final test (should be denied)**

```bash
POD=$(kubectl -n flux-system get pod -o name | head -n1)

kubectl -n flux-system delete $POD \
  --as=system:serviceaccount:flux-system:capacitor-next-ro \
  --as-group=system:serviceaccounts \
  --as-group=system:serviceaccounts:flux-system \
  --as-group=system:authenticated
```

Expect a **Deny** with your policy’s message.

---

### Tiny spec nits to keep:

* Your **Binding** should have `matchResources.resourceRules` with the `operations` + `resources`. (Sounds like you already fixed this.)
* If you only want to guard **flux-system**, set:

  ```yaml
  namespaceSelector:
    matchLabels:
      kubernetes.io/metadata.name: flux-system
  ```
* Keep `dependsOn` in `infra-policies.yaml` if you want ordering after `infra-core`.






Good catch. The log line tells us the issue:

* `Kustomization/apps` → **“Reconciliation is suspended for this object.”** That one is paused.
* `GitRepository/platform-config` → **“no changes since last reconciliation”** — Flux sees the repo but hasn’t been told about your new `infra-policies` Kustomization object yet.

Right now the cluster only has these Kustomizations: `apps`, `infra-core`, `infra-crds`. Your new `infra-policies.yaml` exists **in git** but **is not applied to the cluster** (there’s no parent Kustomization pointing at it, and you haven’t `kubectl apply`’d it directly).

Do this:

1. (optional) Unsuspend the paused one so it behaves normally again

```bash
flux resume kustomization apps -n flux-system
```

2. **Apply the parent** you added (`cluster-root.yaml`) so Flux starts managing the whole folder that contains `infra-policies.yaml`:

```bash
kubectl apply -f gitops/clusters/microk8s-prod/flux-system/cluster-root.yaml
flux reconcile source git platform-config -n flux-system
flux reconcile kustomization cluster-root -n flux-system
```

3. **Verify the wiring**

* The parent should point at the folder that contains the child YAMLs:

  * `cluster-root.yaml` → `spec.path: ./gitops/clusters/microk8s-prod/kustomizations`
* The file `gitops/clusters/microk8s-prod/kustomizations/kustomization.yaml` should include **infra-policies.yaml** in `resources` alongside the others:

```yaml
resources:
  - apps.yaml
  - infra-core.yaml
  - infra-crds.yaml
  - infra-policies.yaml   # <- make sure this line is present
```

4. Check it shows up and the policy objects exist:

```bash
kubectl -n flux-system get kustomizations
kubectl -n flux-system get kustomization infra-policies -o wide
kubectl get validatingadmissionpolicies
kubectl get validatingadmissionpolicybindings
```

If you’d rather skip the parent, just apply the child directly:

```bash
kubectl apply -f gitops/clusters/microk8s-prod/kustomizations/infra-policies.yaml
flux reconcile kustomization infra-policies -n flux-system
```

Gotchas I noticed earlier and worth double-checking:

* Ensure the filename is `kustomization.yaml` (you had a `.ymal` typo before; it’s fixed in your latest tree).
* `spec.path` values are **repo-root–relative**; don’t move files unless you also update the path.
* Your **Binding** limits operations, so RBAC may still say “can-i: yes” — the **admission** should be what blocks the delete/exec once the policy is actually applied.

After the above, a delete like this should fail with a VAP denial:

```bash
POD=$(kubectl -n flux-system get pod -o name | head -n1)
kubectl -n flux-system delete $POD \
  --as=system:serviceaccount:flux-system:capacitor-next-ro \
  --as-group=system:serviceaccounts \
  --as-group=system:serviceaccounts:flux-system \
  --as-group=system:authenticated
```






---






No move needed—the folder can stay at `gitops/infra-policies/`. The reconcile error is purely schema: your **Binding** mixes `*` with specific values, which the API rejects.

Fix it like this:

### 1) Tighten the Policy to only write-like ops

```yaml
# gitops/infra-policies/deny-capacitor-ro-writes.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: deny-capacitor-ro-writes
spec:
  failurePolicy: Fail
  matchConstraints:
    operations: ["CREATE","UPDATE","DELETE","CONNECT"]   # <- limit ops here
    resourceRules:
      - apiGroups: ["", "apps", "batch"]
        apiVersions: ["*"]
        resources:
          - pods
          - pods/exec
          - pods/ephemeralcontainers
          - pods/attach
          - deployments
          - replicasets
          - statefulsets
          - daemonsets
          - jobs
          - cronjobs
  validations:
    - expression: request.userInfo.username != "system:serviceaccount:flux-system:capacitor-next-ro"
      message: "capacitor-next-ro is view-only; write-like operations are blocked by policy."
```

### 2) Simplify the Binding (don’t mix wildcards)

Either **drop the rules entirely** (let the policy scope do the work) and optionally scope by namespace:

```yaml
# gitops/infra-policies/deny-capacitor-ro-writes-binding.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: deny-capacitor-ro-writes-binding
spec:
  policyName: deny-capacitor-ro-writes
  validationActions: [Deny]
  matchResources:
    # optional namespace scoping:
    # namespaceSelector:
    #   matchLabels:
    #     kubernetes.io/metadata.name: flux-system
```

—or, if you prefer rules in the Binding, **use only wildcards** (no mixing):

```yaml
spec:
  policyName: deny-capacitor-ro-writes
  validationActions: [Deny]
  matchResources:
    resourceRules:
      - apiGroups: ["*"]
        apiVersions: ["*"]
        operations: ["CREATE","UPDATE","DELETE","CONNECT"]
        resources: ["*"]
```

### 3) Apply & reconcile

```bash
kubectl apply -f gitops/infra-policies/deny-capacitor-ro-writes.yaml
kubectl apply -f gitops/infra-policies/deny-capacitor-ro-writes-binding.yaml

flux reconcile source git platform-config -n flux-system
flux reconcile kustomization cluster-root -n flux-system
flux get kustomizations -n flux-system
```

### 4) Verify

```bash
kubectl get validatingadmissionpolicies
kubectl get validatingadmissionpolicybindings
# try an exec/delete as the RO SA (should be denied now)
```

Notes:

* `kubectl auth can-i` may still say “yes” (RBAC), but the **admission policy** will block the actual action.
* Your Kustomization wiring is fine: `cluster-root` → `kustomizations/kustomization.yaml` → `infra-policies.yaml` → `path: ./gitops/infra-policies`. No relocation required.

