# 🏡 Yomi’s home ops

My [photos](apps/production/media/immich/), [books](apps/production/media/calibre-web/) and [notes](apps/production/productivity/obsidian-couchdb/) live on a k3s cluster at home. Flux keeps it in sync with `main`.

## Movie night on `knode4` 🍿

1. [Flux](clusters/homelab/flux/apps-ks.yaml) picks up the [production apps](apps/production/).
2. Kustomize combines the [Jellyfin base](apps/base/media/jellyfin/) with [my home setup](apps/production/media/jellyfin/).
3. [Jellyfin requests an Intel GPU](apps/production/media/jellyfin/patch_deployment.yaml) for hardware transcoding.

[Field notes & runbooks](docs/README.md) · [How I build the nodes →](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode)

Inspired by [onedr0p/home-ops](https://github.com/onedr0p/home-ops).
