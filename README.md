# 🏡 home-ops

Manifests for the k3s cluster I run at home. Flux keeps it in sync with `main`
and Kustomize handles the overlays.

## 🗂️ Layout

- [`apps/base/`](apps/base/) — shared app configs
- [`apps/production/`](apps/production/) — production overlays, with notes beside each app
- [`apps/staging/`](apps/staging/) — staging overlays, in one `staging` namespace
- [`clusters/homelab/`](clusters/homelab/) — Flux, cluster settings and alerts

## 🔗 Elsewhere

- [Docs](docs/README.md) — Flux runbooks and operations notes
- [nix-dotfiles](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) — NixOS configs for the nodes

Inspired by [onedr0p/home-ops](https://github.com/onedr0p/home-ops).
