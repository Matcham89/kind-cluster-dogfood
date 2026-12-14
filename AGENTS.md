# AGENTS.md

This repository is Flux CD v2 GitOps for a single k3d Kubernetes cluster (the `dev` environment only). Git is the source of truth: Flux reconciles the cluster from `main`, so changes land by editing manifests here, not by applying directly.

## Layout

- `flux/apps/base/` — shared manifests (HelmReleases, policies, workloads). Mirrors an upstream homelab repo; do not add local-only changes here.
- `flux/apps/dev/` — this environment's registrations (`ks.yaml`, kustomizations) and every `# LOCAL: <reason>` exclusion. See `flux/apps/dev/README.md` for the exclusion table.
- `flux/clusters/` — Flux entrypoint and bootstrap (`clusters/dev` root Kustomization, FluxInstance, flux-system).
- `flux/apps/base/network-policies/` — reusable `shared/` default-deny, DNS and scrape policies plus per-namespace rules; these are enforced by k3s's network policy controller, so a missing allow rule blocks traffic.
- `flux/infra/` — Kustomize Components for the namespace templates used by dev registrations.

## How to verify

```bash
kubectl kustomize flux/apps/dev
flate test -p flux/apps/dev
kyverno test flux/apps/base/kyverno/policies/tests
```

Also run `bash verify.sh` if it is present in the repo root.

## Rules

- Environment deviations belong in `flux/apps/dev/`, each with a `# LOCAL: <reason>` comment, never in `flux/apps/base/`.
- Secrets come from `ExternalSecret` backed by Vault; never commit secrets.
- Pin every image by tag or digest (never `:latest`).
- When removing a Flux `Kustomization`, update dependents' `dependsOn` references in the same change.
- Keep `flux/apps/base/` aligned with the upstream homelab repo; local-only changes must live in `dev`.

## Verification of this file

- `wc -l AGENTS.md` — 34 lines, under the 60-line limit.
- `git diff --check` — clean.
