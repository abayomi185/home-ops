# Intel GPU acceleration

The [node discovery rule](../../../base/kube-system/node-feature-discovery/rules/intel-gpu-device.yaml)
identifies Intel GPU nodes. The [device plugin](../../../base/kube-system/intel-device-plugin/)
makes the GPU available to pods.

[Jellyfin’s Flux configuration](../../media/jellyfin/ks.yaml) depends on both.
Its [deployment patch](../../media/jellyfin/patch_deployment.yaml) requests one
`gpu.intel.com/i915` device.
