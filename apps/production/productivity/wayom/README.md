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
volume, `data-wayom-db-0`, lives on one node. Deleting it leaves only the backups. To rotate
the database password, change the PostgreSQL role along with `postgres_password` and
`database_url`.

## Backups

The `wayom-backup` CronJob dumps the database at 23:30 London time, encrypts it and uploads
it to the `wayom-backups` R2 bucket in the home Cloudflare account. It keeps the newest 14.
The encryption password is in `backup-secret.sops.yaml`. Without it the backups can't be
read. If the cluster is gone, decrypt that file with one of the workstation keys in
`.sops.yaml`.

Nothing reports a failed night. `LAST SUCCESSFUL` here should be under a day old:

```sh
kubectl -n productivity get cronjob wayom-backup -o custom-columns='LAST SUCCESSFUL:.status.lastSuccessfulTime'
```

To back up now, and list what's there:

```sh
kubectl -n productivity create job --from=cronjob/wayom-backup wayom-backup-manual
kubectl -n productivity wait --for=condition=complete --timeout=16m job/wayom-backup-manual
kubectl -n productivity logs job/wayom-backup-manual -c upload
kubectl -n productivity delete job wayom-backup-manual
```

To restore, put the secret's `stringData` and the `RCLONE_*` settings from
[backup-cronjob.yaml](backup-cronjob.yaml) in the environment, then fetch a dump and load it.
This replaces what's in the database:

```sh
rclone copyto backups:wayom-YYYY-MM-DD.dump wayom.dump
pg_restore --clean --if-exists --no-owner --single-transaction --exit-on-error --dbname "$DATABASE_URL" wayom.dump
```

## Secrets

`secret.sops.yaml` also supplies the preview's Lunch Flow key, and `ghcr-secret.sops.yaml`
the pull secret for both.
