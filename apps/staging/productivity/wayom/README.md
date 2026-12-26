# Wayom preview

Runs each main build of [Wayom](https://github.com/abayomi185/wayom-rs) in the `staging`
namespace, ahead of [production](../../../production/productivity/wayom/README.md), at
<https://wayom-preview.local.yomitosh.media> on LAN or WireGuard.

It uses production's [base](../../../base/productivity/wayom/), so a change there reaches
both. What differs is in [kustomization.yaml](kustomization.yaml): secrets, hostname, Authelia
client, image tag and PostgreSQL version. It imports on the same schedule and has no backups.

## Releases

Each Wayom main build deploys itself. CI pushes the `ghcr.io/abayomi185/wayom:preview`
artifact, a ConfigMap naming the image tag, and [release.yaml](release.yaml) applies it.
The change restarts this app's Flux Kustomization, which runs migrations and rolls the pod.
The artifact's service account can write only that ConfigMap, and an admission policy
rejects anything in it but a `dashboard-<commit SHA>` tag. Flux pulls the artifact with
production's `ghcr-pull-secret`.

To pin a version, replace `${WAYOM_PREVIEW_TAG}` in the kustomization.

## Operate

```sh
kubectl -n flux-system get kustomization wayom-productivity-staging
kubectl -n staging rollout status deployment/wayom-deployment
kubectl -n staging exec deployment/wayom-deployment -- wayom-service status
```

The database volume is `data-wayom-db-0`. Nothing here needs keeping.

## Local Compose

The `wayom-compose` callback is `https://localhost:3080/auth/authelia/callback`.
For a fresh local checkout use Wayom's `.env.example`.
The encrypted [Compose client secret](compose.sops.yaml) is for local use
only and is excluded from Kustomize. Use its `stringData.oidc_client_secret`,
the preview's `owner_sub`, issuer `https://auth.yomitosh.media`, and the same
Lunch Flow key. Generate a new local database password. Keep the resulting
file private and ignored by Git.
