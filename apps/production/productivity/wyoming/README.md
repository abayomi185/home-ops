# Wyoming speech services

Speech-to-text and text-to-speech for Home Assistant's voice pipeline. Home
Assistant runs outside the cluster, so both share the MetalLB address
`10.1.5.95`:

| Service | Port | Runs on |
| --- | --- | --- |
| Whisper (faster-whisper `turbo`, English) | 10300 | knode6 GPU |
| Piper (`en_GB-alba-medium`) | 10200 | any node |

Add each in Home Assistant as a Wyoming Protocol integration with that host and
port. Models download on first start into `wyoming/` on the config share.
