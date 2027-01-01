# Home Assistant

LAN and WireGuard routes for Home Assistant (<https://home.local.yomitosh.media>) and its
Music Assistant, Zigbee2MQTT and ESPHome panels. They all run on a
[NixOS VM](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/home-assistant)
outside the cluster.

## Trusted proxies

Home Assistant rejects proxied requests from addresses it doesn't trust. It sees the IP of
the node Traefik runs on, not the pod's. In **Settings > System > Network > HTTP server**,
turn on **Trust X-Forwarded-For** and list each LAN ingress node under **Trusted proxies**:

- `10.1.5.72` (knode2)
- `10.1.5.73` (knode3)

Update the list when the ingress nodes change. Leave out `yhld-vpsr1`: it's off the LAN, so
these routes never go through it.

```sh
kubectl get nodes -l yomitosh.media/ingress=true -o wide
```

Saving restarts Home Assistant. Confirm the new settings within 5 minutes or they revert.
If the HTTPS address returns 400, use <http://home.internal.yomitosh.media:8123> instead.
