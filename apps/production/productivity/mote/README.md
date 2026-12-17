# Mote

Server for the Mote watch companion ([abayomi185/mote](https://github.com/abayomi185/mote)):
takes voice captures from the watch, transcribes them and starts Hermes runs; serves
Pip's state and Hermes approvals.

- **URL**: `https://mote.local.${DOMAIN}` (LAN only). All routes but `/healthz` need
  `Authorization: Bearer <MOTE_TOKEN>`. API is in the mote README.
- **Image**: `ghcr.io/abayomi185/mote`, built by GitHub Actions in the mote repo.
  The package is private; pulls use `ghcr-pull-secret`, defined in the wayom app.
- **Hermes**: uses `API_SERVER_KEY` from `hermes-agent-secrets`; runs go to session `mote`.
- **Transcription**: `http://llm:9000/v1/audio/transcriptions` (machine-learning host). Captures fail
  while that host is offline.
- **State**: in memory (last 10 runs); a restart forgets them.

## Secrets

| Key | Notes |
|-----|-------|
| `MOTE_TOKEN` | Bearer token the watch sends. Goes in the watch's `Config.xcconfig`. |

Read it with `sops decrypt --extract '["stringData"]["MOTE_TOKEN"]' secret.sops.yaml`.
