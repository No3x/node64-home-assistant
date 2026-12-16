# Node64 Home Assistant

Home Assistant add-on for [Node64](https://github.com/ipv64net/node64). Builds are published to GHCR for amd64 and aarch64.

Add `https://github.com/No3x/node64-home-assistant` under Settings → Add-ons → Add-on Store → Repositories. See [the add-on documentation](node64_local/DOCS.md) for network requirements.

For releases, update the upstream image tag in `node64_local/Dockerfile` if needed and bump the quoted `version` in `node64_local/config.yaml`. A push to main builds and publishes the version to GHCR. Never commit Node64 data, credentials or certificate keys.

## Existing local installation

The repository app and a local app have different Home Assistant IDs. To preserve an existing `local_node64_local` installation, point its local `config.yaml` at `ghcr.io/no3x/node64-home-assistant` and set `version` to the published tag. Reload the app store and update the existing app. Do not start a second instance on the same host ports. Back up the app before updating.

For the local installation, synchronize its version with the published release manually after the build succeeds. New installations from this repository receive version updates through the store.
