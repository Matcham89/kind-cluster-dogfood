# Dev overlay

`flux/apps/dev` is the current single-node k3d deployment target; it is not a Talos overlay.

## Secret backend

HashiCorp Vault is the only external secret backend. External Secrets Operator uses the `ClusterSecretStore` named `vault`, defined at `flux/apps/base/kube-ops/external-secrets/store/clustersecretstore.yaml`. It expects `kube-ops/vault-token` with key `token`, provisioned out-of-band.

## Explicit local exclusions

| App | Reason |
| --- | --- |
| agentdesktop | Not deployed |
| flux-system | Flux bootstrapped manually |
| kagent | Disabled: substrate has broken pod identity |
| longhorn-system | Host has no iSCSI |
| substrate | Incompatible with current cluster state |

Each exclusion should remain commented in the overlay with its reason. Revisit these exclusions when creating a separate Talos overlay rather than enabling them in this k3d environment.
