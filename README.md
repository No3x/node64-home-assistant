# Node64 Home Assistant

Home Assistant add-on for [Node64](https://github.com/ipv64net/node64). Builds are published to GHCR for amd64 and aarch64.

Add `https://github.com/No3x/node64-home-assistant` under Settings → Add-ons → Add-on Store → Repositories. See [the add-on documentation](node64_local/DOCS.md) for network requirements.

For releases, update the upstream image tag in `node64_local/Dockerfile` if needed and bump the quoted `version` in `node64_local/config.yaml`. A push to main builds and publishes the version to GHCR. Never commit Node64 data, credentials or certificate keys.
