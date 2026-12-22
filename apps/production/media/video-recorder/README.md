# video-recorder

Browser previews of the MediaMTX streams on the `video-recorder` VM, managed in
nix-dotfiles `hosts/video-recorder`. Path is one of `a7v`, `a7cr`,
`iphone13pro`, `iphone17pro`, `bench`; blank until that camera is streaming.

- `https://live.local.yomitosh.media/<path>`: WebRTC, sub-second. Media goes
  straight to the VM on UDP 8189, not through Traefik. Silent (no AAC).
- `https://video.local.yomitosh.media/<path>/`: HLS, a few seconds behind live.
- LAN/VPN only. MediaMTX sees Traefik's node address, so its own
  `trustedNetworks` check passes; the `video-recorder-lan` middleware limits viewers.

## Watching hardware (agents)

`bench` is a live feed that is never recorded. Use it to check physical results,
such as ghosting on an e-paper display. If it is offline, ask for a camera to be
pointed at the project and streamed to
`srt://video-recorder.internal.yomitosh.media:8895`.

Grab frames with ffmpeg (`nix shell nixpkgs#ffmpeg`), then read the images:

```sh
FEED=rtsp://video-recorder.internal.yomitosh.media:8554/bench

# One frame, now
ffmpeg -y -loglevel fatal -rtsp_transport tcp -i $FEED -frames:v 1 frame.png

# 2 fps for 5 seconds, e.g. across a display refresh
ffmpeg -y -loglevel fatal -rtsp_transport tcp -i $FEED -vf fps=2 -frames:v 10 frame-%02d.png
```

- Joining waits for the next keyframe, so start a burst before triggering the change.
- Over WireGuard, RTSP is refused; use
  `https://video.local.yomitosh.media/bench/index.m3u8` without `-rtsp_transport tcp`.
- Lock the camera's exposure, focus and white balance before comparing frames.
- Don't use the other paths for this: they record to the NAS.
