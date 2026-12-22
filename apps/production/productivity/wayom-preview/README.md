# Wayom preview

This is the full dashboard service from [Wayom](https://github.com/abayomi185/wayom-rs).

## Releases

Each Wayom main build deploys itself. CI pushes the `ghcr.io/abayomi185/wayom:preview`
artifact, a ConfigMap naming the image tag, and [release.yaml](release.yaml) applies it.
The change restarts this app's Flux Kustomization, which runs migrations and rolls the pod.
The artifact's service account can write only that ConfigMap, and an admission policy
rejects anything in it but a `dashboard-<commit SHA>` tag.

To pin a version, set the tag in the
[deployment](../../../base/productivity/wayom-preview/deployment.yaml) in place of
`${WAYOM_PREVIEW_TAG}`. To see what is running:

```sh
kubectl -n flux-system get configmap wayom-preview-release -o jsonpath='{.data.WAYOM_PREVIEW_TAG}'
```

## Access and verification

- Use <https://wayom-preview.local.yomitosh.media> on LAN or WireGuard.
  The ingress has an IP allowlist and uses the internal HTTPS entry point.
- The Authelia pod restarts once on rollout to load two confidential OIDC
  clients. Each requires two factors, PKCE and its own exact callback.
  Wayom checks the issuer and owner subject. GitHub remains on the legacy app.
- Check `/api/ready`, sign in and confirm the empty state before selecting
  **Import from Lunch Flow**. There is no automatic import. The preview uses
  the existing Lunch Flow key and GHCR pull secret. It has no legacy DB URL.
  Before removing the legacy Flux workload, move these shared secrets to a
  separate owner and update the preview dependency in `ks.yaml`.

```sh
kubectl -n flux-system get kustomization wayom-preview-productivity-production
kubectl -n productivity rollout status statefulset/wayom-preview-db
kubectl -n productivity rollout status deployment/wayom-preview-deployment
kubectl -n productivity exec deployment/wayom-preview-deployment -- wayom-service status
```

## Persistence and removal

PostgreSQL 17 runs as one StatefulSet replica. Only the Wayom preview pod
may connect under the database ingress policy. The migration init container
uses the preview database URL. Rotate the PostgreSQL role password and
both encrypted references together for an initialized volume.

Removing the preview Flux registration prunes the workload and retains
`data-wayom-preview-db-0` by StatefulSet default. Protect this node-local
claim. Deleting it can destroy the data. There are no scheduled R2 backups
yet. Remove the preview OIDC registration and digest when retiring the
environment. The Compose client is independent.

## Local Compose

The `wayom-compose` callback is `https://localhost:3080/auth/authelia/callback`.
For a fresh local checkout use Wayom's `wayom-service/.env.example`.
The encrypted [Compose client secret](compose.sops.yaml) is for local use
only and is excluded from Kustomize. Use its `stringData.oidc_client_secret`,
the preview's `owner_sub`, issuer `https://auth.yomitosh.media`, and the same
Lunch Flow key. Generate a new local database password. Keep the resulting
file private and ignored by Git.
