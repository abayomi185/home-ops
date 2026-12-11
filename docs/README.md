# Home ops field notes

App guides live beside their production manifests. Run commands from the repository root unless a guide says otherwise.

## Apps

- [Bambuddy printer management](../apps/production/maker/bambubuddy/README.md) · [SolidCraft CAD](../apps/production/maker/solidcraft/README.md)
- [Calibre-Web storage](../apps/production/media/calibre-web/README.md) · [Immich storage and recovery](../apps/production/media/immich/README.md)
- [Obsidian LiveSync](../apps/production/productivity/obsidian-couchdb/README.md) · [Vault backups and restores](../apps/production/productivity/obsidian-backup/README.md)
- [Wayom finance API](../apps/production/productivity/wayom/README.md)

## Cluster

- [CrowdSec and public routes](../apps/production/network-system/crowdsec/README.md)
- [Intel GPU acceleration](../apps/production/kube-system/intel-device-plugin/README.md)
- [NFS storage](../apps/production/kube-system/csi-driver-nfs/README.md)
- [Bootstrap Flux and configure SOPS](flux/bootstrap.md) · [Rotate the GitHub token](flux/updating_git_pat.md) · [Pause and resume reconciliation](flux/suspending_and_resuming.md)

## Operations

Keep dated migrations, recoveries and incident notes in [operations/](operations/) as `YYYY-MM-DD-<slug>.md`.

[Immich storage recovery](operations/2026-06-12-immich-storage-recovery.md) · [Deferred work](deferred-items.md)
