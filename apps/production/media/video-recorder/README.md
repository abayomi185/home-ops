# video-recorder

Browser previews of the MediaMTX streams on the `video-recorder` VM, managed in
nix-dotfiles `hosts/video-recorder`. Path is one of `a7v`, `a7cr`,
`iphone13pro`, `iphone17pro`; blank until that camera is streaming.

- `https://live.local.yomitosh.media/<path>`: WebRTC, sub-second. Media goes
  straight to the VM on UDP 8189, not through Traefik. Silent (no AAC).
- `https://video.local.yomitosh.media/<path>/`: HLS, a few seconds behind live.
- LAN/VPN only. MediaMTX sees Traefik's node address, so its own
  `trustedNetworks` check passes; the `video-recorder-lan` middleware limits viewers.
