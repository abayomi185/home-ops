# Calibre-Web

UI: `https://calibre.local.${DOMAIN}`

## Storage

On `${NFS_STORAGE_HOST_FAST}`, group `100`, mode `2770`:

- `${NFS_STORAGE_CONFIG_DATA_PATH}/calibre-web/config` → `/config`
- `${NFS_STORAGE_MAIN_DATA_PATH}/calibre-web/library` → `/books` (Calibre library with `metadata.db`)

## First login

`admin` / `admin123`. Change the password, set library to `/books`.

## Agent access

No API tokens. Agents use the `agent` user (Upload + Edit roles, no admin/delete). Creds: `nix-secrets/shared/calibre-web.enc.yaml` (`url`, `username`, `password`):

```sh
export SOPS_AGE_KEY=$(ssh-to-age -i ~/.ssh/id_ed25519 -private-key)
CW_PASS=$(sops decrypt --extract '["password"]' ~/nix-secrets/shared/calibre-web.enc.yaml)
```

Web form endpoints only (session cookie + `csrf_token` from any page):

- Login: `POST /login` (`username`, `password`, `csrf_token`)
- Upload: `POST /upload`, file field `btn-upload` → `{"location":"/admin/book/<id>"}`
- Edit: `GET /admin/book/<id>`, then `POST` the whole form back with changes (missing fields get cleared). Cover: file field `btn-upload-cover`

Gotchas:

- Saving re-encodes non-breaking spaces as `&nbsp;`, closes unclosed tags and drops invalid language codes
- PDF covers can come out colour-inverted: render page 1 with `pdftoppm` and upload it as the cover
- Upload metadata is often junk (filename as title, `Unknown` author): check title, author, publisher, date, ISBN, tags and description after every upload

## Kobo sync

LAN/VPN only: `https://calibre.local.${DOMAIN}/kobo/<token>`. Set as `api_endpoint` in `.kobo/Kobo/Kobo eReader.conf`.
