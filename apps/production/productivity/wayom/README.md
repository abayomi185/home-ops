# Wayom

Personal finance dashboard from [Wayom](https://github.com/abayomi185/wayom-rs), at
<https://wayom.local.yomitosh.media> on LAN or WireGuard. Guest and IoT networks are blocked.

## Releases

Production runs a build that has already been on the [preview](../wayom-preview/README.md).
To release what the preview runs, set its tag in the
[kustomization](../../../base/productivity/wayom/kustomization.yaml):

```sh
kubectl -n productivity rollout status deployment/wayom-preview-deployment
kubectl -n productivity get deployment wayom-preview-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'
```

An init container applies database migrations before the new version starts. Going back
to a build from before a migration needs a database restore too.

## Operate

```sh
kubectl -n productivity exec deployment/wayom-deployment -- wayom-service status
kubectl -n productivity exec deployment/wayom-deployment -- wayom-service sync
```

`sync` does the same as **Refresh** in the dashboard. The `wayom-import` CronJob runs it
at 22:00 and 23:00 London time, and each run replaces that day's snapshot. A day without
an import can't be filled in later. If the dashboard's last import is old, read the logs:

```sh
kubectl -n productivity get jobs -l batch.kubernetes.io/cronjob-name=wayom-import
kubectl -n productivity logs -l app=wayom-import --prefix
```

## Sign-in

Authelia only, with the `wayom` client: two factors, PKCE and one exact callback. Wayom
also checks that the subject is `owner_sub`. To add the GitHub fallback, set the OAuth
app's callback to `https://wayom.local.yomitosh.media/auth/github/callback` and pass
`GITHUB_OWNER_ID`, `GITHUB_OAUTH_CLIENT_ID` and `GITHUB_OAUTH_CLIENT_SECRET` to the
deployment. The last two are already in the secret.

## Data

PostgreSQL 17 runs as one StatefulSet replica that only the Wayom pods may reach. Its
volume, `data-wayom-db-0`, lives on one node and has no backups yet. Deleting it deletes
the history. To rotate the database password, change the PostgreSQL role along with
`postgres_password` and `database_url`.

## Secrets

`secret.sops.yaml` also supplies the preview's Lunch Flow key, and `ghcr-secret.sops.yaml`
the pull secret for both.
