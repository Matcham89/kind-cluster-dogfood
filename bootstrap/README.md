# Flux bootstrap: current dev cluster

This runbook covers the current `dev` overlay, which is documented as a single-node k3d target. It does not provision Talos. A Talos rollout needs a cluster-specific machine configuration and Flux entrypoint instead of applying the dev configuration unchanged.

## Secret backend contract

HashiCorp Vault is the only external secret backend in this repo.

- The External Secrets Operator `ClusterSecretStore` is named `vault`.
- It connects to `http://vault.vault.svc:8200` and reads KV v2 secrets from the `secret` mount.
- It authenticates from Kubernetes Secret `kube-ops/vault-token`, key `token`.
- The token is provisioned out-of-band; it is not stored in Git. Use a token scoped to the paths ESO needs, not a Vault root token.
- The repo does not automate Vault initialization/unseal or create `kube-ops/vault-token`.

The store cannot become Ready until Vault is reachable and the token Secret exists. Do not treat Flux health as complete while `ClusterSecretStore/vault` or its consuming ExternalSecrets are NotReady.

## Bootstrap the current dev overlay

1. Install the Flux Operator for initial bootstrap:

   ```bash
   helm install flux-operator oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator \
     --version=0.38.1 \
     --namespace flux-system \
     --create-namespace
   ```

2. Apply the dev FluxInstance:

   ```bash
   kubectl apply -f flux/clusters/dev/flux-instance.yaml
   ```

3. Watch Flux reconcile `cluster-apps` and bring up Vault and External Secrets. Initialize/unseal Vault through the secure Vault procedure you use for this cluster.

4. Provision the Vault ESO token out-of-band as `kube-ops/vault-token` with key `token`. Then verify the store and its consumers:

   ```bash
   kubectl get clustersecretstore vault
   kubectl get externalsecrets -A
   flux get kustomizations -A
   ```

   The store should report Ready before secret-consuming workloads are considered healthy.

The current dev overlay excludes `flux-system`; it does not hand Flux Operator management to the ResourceSet under `flux/apps/base/flux-system/flux-operator/`.

## Recovery notes

- If FluxInstance is missing, re-apply `flux/clusters/dev/flux-instance.yaml`.
- If the Vault pod is recreated, restore/unseal Vault using the Vault recovery procedure, then confirm `ClusterSecretStore/vault` is Ready.
- Keep Vault backups, unseal material, and service-token issuance outside this repo. Never commit token material or generated Kubernetes Secret YAML.
