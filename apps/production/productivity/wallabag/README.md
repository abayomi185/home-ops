# wallabag

Read-it-later app: save articles, read them later without the clutter.

- [Base](../../../base/productivity/wallabag/)
- **URL:** `https://wallabag.local.${DOMAIN}` (LAN/VPN)
- **Data:** SQLite + images on NFS `${NFS_STORAGE_CONFIG_DATA_PATH}/wallabag` (owned by `nobody`, set by the image)
- **Secret:** `symfony_secret` in [secret.sops.yaml](secret.sops.yaml) (Symfony CSRF/session secret)

## First login

Default user is `wallabag` / `wallabag`. Change the password in Config → User information straight away. Public registration is off.

## API (apps, browser extension, agents)

Create an API client in **API clients management**, then get a token:

```bash
curl -s https://wallabag.local.<domain>/oauth/v2/token \
  -d grant_type=password -d client_id=<id> -d client_secret=<secret> \
  -d username=<user> -d password=<password>
curl -s -H "Authorization: Bearer <access_token>" https://wallabag.local.<domain>/api/entries.json
```

## Troubleshooting

- **Slow start:** the image runs `composer install` on every boot, so the pod takes a minute or two to become ready
- **Logs:** `kubectl -n productivity logs deploy/wallabag-deployment`
