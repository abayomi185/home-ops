# Obsidian backups

[LiveSync setup](../obsidian-couchdb/README.md) · [Bridge and CronJob manifests](../../../base/productivity/obsidian-backup/)

- **Bridge** ([livesync-bridge](https://github.com/vrtmrz/livesync-bridge), pinned commit): decrypts the CouchDB vault into plain files at `${NFS_STORAGE_CONFIG_DATA_PATH}/obsidian-backup/vault`
- **CronJob** (daily, 19:00): commits that folder (git dir `obsidian-backup/vault.git`, kept outside the vault) and pushes to a private GitHub repo over SSH with a deploy key
- The bridge syncs both ways, but nothing else writes to the mirror folder, so in practice data only flows out. Don't edit files there

## One-off setup

1. Create the NFS dirs on the storage host:
   ```bash
   d=/mnt/mofp0/kubernetes/home-cluster/configs/obsidian-backup
   mkdir -p $d/vault $d/location_data && chgrp -R users $d && chmod 2770 $d $d/vault $d/location_data
   ```
2. Create the private repo set in `git_repo` and add the deploy key **with write access**. Get the public key with:
   ```bash
   k=$(mktemp) && sops -d --extract '["stringData"]["ssh_private_key"]' apps/production/productivity/obsidian-backup/secret.sops.yaml > "$k" && ssh-keygen -y -f "$k"; rm -f "$k"
   ```
3. `bridge_config.json` in the secret holds the E2EE passphrase (also used as `obfuscatePassphrase`). If it changes, edit it with `sops apps/production/productivity/obsidian-backup/secret.sops.yaml`
   - The config matches the current vault: path obfuscation on (so `obfuscatePassphrase` = passphrase), no ID key, legacy path identity. The vault's settings are in the `_local/obsydian_livesync_milestone` doc (`tweak_values`) if they change
4. If the bridge started before the vault was initialised, it logs `Remote database looks like empty` and doesn't watch. Restart it:
   ```bash
   kubectl -n productivity rollout restart deploy/obsidian-backup-bridge-deployment
   ```

## Health

- Bridge pod **not ready**: it isn't syncing (bad config or credentials, CouchDB unreachable). Check `kubectl -n productivity logs deploy/obsidian-backup-bridge-deployment`
- Last backup: `kubectl -n productivity get jobs`; a failed commit or push leaves a failed Job

## Restore

Clone the repo and open it as a vault, or copy the files into an existing one and let LiveSync sync them.
