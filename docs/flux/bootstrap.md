# Bootstrap Flux and configure SOPS

Check `kubectl config current-context` first. For a fresh k3s client, use
`/etc/rancher/k3s/k3s.yaml` from the server and adjust the server address,
cluster name and context for your workstation.

## Connect GitHub

The [Flux source](../../clusters/homelab/flux/flux-system/gotk-sync.yaml) tracks
`main` over HTTPS. Supply the GitHub token at the prompt.

```sh
flux bootstrap github \
  --owner=abayomi185 \
  --repository=home-ops \
  --branch=main \
  --path=./clusters/homelab/flux \
  --personal \
  --token-auth
```

## Restore cluster decryption

Use the existing cluster age key if available. Keep the private key out of Git.

```sh
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=cluster.agekey \
  --dry-run=client -o yaml | kubectl apply -f -
```

If the key is lost, generate a replacement with `age-keygen -o cluster.agekey`
and replace the cluster recipient in [the SOPS rules](../../.sops.yaml).
Using a workstation key that can still decrypt the files, run
`sops updatekeys <file>` for each encrypted `*.enc.yaml` and `*.sops.yaml` file.
Install the new cluster key with the command above and commit the updated
rules and encrypted files together.

## Work with secrets

With a matching age identity configured locally, encrypt new files before committing.
To inspect an encrypted file, decrypt to standard output.

```sh
sops -e -i secret.sops.yaml
sops -d secret.sops.yaml
```
