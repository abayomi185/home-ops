# video-recorder

Browser previews (HLS, a few seconds behind live) of the MediaMTX streams on
the `video-recorder` VM, managed in nix-dotfiles `hosts/video-recorder`.

- `https://video.local.yomitosh.media/<path>/`, path one of `a7v`, `a7cr`,
  `iphone13pro`, `iphone17pro`. Blank until that camera is streaming.
- LAN/VPN only. MediaMTX sees Traefik's node address, so its own
  `trustedNetworks` check passes; the `video-recorder-lan` middleware limits viewers.
- Sub-second MoQ previews can't go through Traefik (WebTransport over UDP): use
  `https://video-recorder.internal.yomitosh.media:8892/<path>` directly.
