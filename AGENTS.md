# Repository Guidelines

## Project Structure & Module Organization
- `gitops/` contains Kustomize bundles for apps, shared infra, clusters, and guardrails; adjust overlays here before exporting live state.
- `helm/` maintains chart values (`helm-gitea/`) and runner packaging (`helm-actions/`); keep overrides in sync with `gitops/`.
- `docker/` holds CI build contexts (e.g., `capacitor-next/`); align images with the Helm values that reference them.
- `tools/` offers automation (`./tools/export-all.sh`, `./tools/export-helm.sh`) and `bootstrap/` stores sensitive keys--keep decrypted copies local and out of Git.

## Build, Test, and Development Commands
- `./tools/export-all.sh` snapshots Kubernetes objects into the repo; run after cluster updates to refresh manifests.
- `./tools/export-k8s.sh namespace/name` exports a targeted resource tree when iterating on a single workload.
- `helm lint helm/helm-gitea` and `helm template helm/helm-gitea` validate chart edits before pushing.
- `kustomize build gitops/apps` (or a subdirectory) verifies overlays render cleanly; pipe to `kubectl apply --dry-run=server -f -` for schema checks.

## Coding Style & Naming Conventions
- Prefer YAML with two-space indentation and sorted keys; keep filenames kustomize-friendly (`kustomization.yaml`, `<component>.yaml`).
- Shell scripts stay `bash`-compatible and use lowercase-with-dashes names.
- Enforce SOPS encryption on secrets via `sops -e file.yaml`; commit only the encrypted result.

## Testing Guidelines
- Validate Kustomize bundles via `kustomize build` + `kubectl apply --dry-run=server` per environment (`gitops/clusters/<cluster>`).
- For Helm releases, run `helm diff upgrade --install` (via plugin) against the target namespace to catch drift before applying.
- Keep encryption intact by running `sops -d file.yaml >/dev/null` as a quick decryption check when reviewing secrets.

## Commit & Pull Request Guidelines
- Follow the conventional-ish prefixes seen in history (`feat(component):`, `fix:`, `wip:`) and keep subject lines under 80 characters.
- Group related manifest, chart, and script changes in a single commit; include before/after context or exported command output in the body when relevant.
- PRs should cite the driving issue, describe rollout steps (e.g., scripts run, helm commands), and attach validation evidence (lint output, dry-run snippets, screenshots for UIs).

## Security & Configuration Tips
- Store age keys only in `bootstrap/`; never embed plaintext credentials in manifests.
- When adding new exports, ensure `tools/gitea-enc-secrets-sops.sh` covers them so nightlies do not fail due to unencrypted secrets.
- Keep ingress hostnames, ports, and PVC names consistent with `helm/helm-gitea/config/` templates to avoid breaking SSH and TLS automation.
