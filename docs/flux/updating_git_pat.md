# Rotate the Flux GitHub token

Have the replacement token ready before removing the current credentials. Flux cannot fetch new revisions until you reconnect it.

```sh
kubectl -n flux-system delete secret flux-system
```

[Bootstrap Flux again](bootstrap.md#connect-github) with the new token.
