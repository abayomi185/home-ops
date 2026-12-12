# home-ops

Manifests for the k3s cluster I run at home. Flux keeps it in sync with `main`,
Kustomize handles the overlays and SOPS keeps the secrets encrypted in Git.

## Layout

- [`apps/base/`](apps/base/) — shared app configs
- [`apps/production/`](apps/production/) — production overlays
- [`clusters/homelab/`](clusters/homelab/) — Flux, cluster settings and alerts

## Elsewhere

- [Docs](docs/README.md) — app notes and runbooks
- [nix-dotfiles](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) — NixOS configs for the nodes

Inspired by [onedr0p/home-ops](https://github.com/onedr0p/home-ops).
