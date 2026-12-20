# infrastructure

Kubernetes manifests for [singhsabha.net](https://singhsabha.net). Flux watches this repo and applies everything under [`k8s/`](k8s) to the cluster.

- One folder per service in `k8s/`, each with its own `kustomization.yaml`
- Secrets live in Vault and are synced in by External Secrets; nothing sensitive is committed
- Images are published to GHCR and rolled out automatically by Flux image automation
- TLS certificates come from cert-manager (Let's Encrypt), routed through Traefik

The cluster itself (Flux, Vault, External Secrets, cert-manager, object storage) is set up separately; this repo only holds what runs in the `singhsabha` namespace.

## How deploys work

1. A release in an app repo (such as [`www`](https://github.com/singh-sabha/www)) publishes a semver-tagged image to GHCR.
2. Flux's `ImageRepository` scans for new tags and its `ImagePolicy` picks the newest.
3. The `ImageUpdateAutomation` rewrites the image line marked with a `$imagepolicy` comment and commits `chore(<service>): bump image to …` to `main`.
4. Flux reconciles `main` and rolls the deployment.

Changes to manifests follow the same path: merge to `main` and Flux applies them, usually within a few minutes.

To pin or roll back a service, set its image tag by hand (keep the `$imagepolicy` comment) and pause the automation until you're ready:

```sh
flux suspend image update <service>
flux resume image update <service>
```

## Adding a service

1. Create `k8s/<service>/` with its manifests and a `kustomization.yaml` listing them, then add the folder to [`k8s/kustomization.yaml`](k8s/kustomization.yaml).
2. Put its secrets in Vault and add an `ExternalSecret` that reads them through the `vault` `ClusterSecretStore` (copy one from an existing service). Make sure the cluster's Vault policy for this namespace can read the new path.
3. For a public endpoint, add an `Ingress` with the `letsencrypt-prod` cluster issuer and the Traefik `websecure` entrypoint.
4. For automatic rollouts, add an `ImageRepository`, `ImagePolicy` and `ImageUpdateAutomation` in the `flux-system` namespace and mark the image line with `# {"$imagepolicy": "flux-system:<service>"}`.

## Secrets

Each service reads its secrets from a Vault path through an `ExternalSecret`; the Vault path and target secret are in that service's `*external-secret.yaml`. Secrets refresh hourly. After changing a value in Vault, force a sync and restart whatever uses it:

```sh
kubectl annotate externalsecret <name> -n singhsabha force-sync=$(date +%s) --overwrite
kubectl rollout restart deploy/<service> -n singhsabha
```

## Useful commands

```sh
flux get kustomizations                 # is the repo in sync?
flux get images all -n flux-system      # latest tags and automation status
flux reconcile kustomization infrastructure --with-source
kubectl get pods -n singhsabha
kubectl logs -n singhsabha deploy/<service> -f
```

## Contributing

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org).
- Image bumps are committed by Flux; don't edit those lines unless you're pinning a version.
