# Hermes

- UI: Hermes Webapp at `https://hermes.local.${DOMAIN}` (port 9120), sign-in via Authelia (OIDC client `hermes`, public PKCE). Anyone signed in has a shell in the container.
- API: port 8642 (`API_SERVER_KEY`), cluster-internal.
- `config.yaml` lives on the NFS volume (`/opt/data/config.yaml`), not in git. The Webapp needs:

  ```yaml
  webapp:
    enabled: true
    host: 0.0.0.0
    public_url: https://hermes.local.<domain>
  dashboard:
    trusted_proxies: [10.42.0.0/16] # Traefik pods
  ```

- Status: `kubectl -n productivity exec deploy/hermes-agent-deployment -- hermes webapp --status`
