# NFS storage

A claim that specifies `storageClassName: nfs-csi-default` gets a dynamically
provisioned NFS volume. See [Traefik’s claim](../../../base/network-system/traefik/pvc.yaml)
for an example.

The [Helm patch](patch_helm-release.yaml) sets the share, mount options and
`reclaimPolicy: Retain`. Deleting a claim leaves the volume and its data behind.
