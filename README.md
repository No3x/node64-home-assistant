# Node64 for Home Assistant

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FNo3x%2Fnode64-home-assistant)

Home Assistant add-on for [Node64](https://github.com/ipv64net/node64), with PROXY64, DNS64 and DynDNS64. Images are published to GHCR for amd64 and aarch64.

## Installation

Use the button above to open the repository dialog in Home Assistant and confirm adding it. Alternatively, add `https://github.com/No3x/node64-home-assistant` under Settings → Add-ons → Add-on Store → Repositories. Install Node64 from the store.

See the [add-on documentation](node64/DOCS.md) for network requirements and access to the web interface.

## Repository layout

Home Assistant discovers each add-on in its own directory. `node64/` contains the add-on manifest, Dockerfile and documentation. `repository.yaml` identifies this repository to Home Assistant.

## Builds and releases

GitHub Actions builds amd64 and aarch64 images in parallel and publishes a multi-architecture manifest to GHCR after both builds succeed. Pull requests build without publishing.

For a release, update the upstream image tag in `node64/Dockerfile` if needed and bump the quoted `version` in `node64/config.yaml`. Push to main and wait for the workflow to succeed. Never commit Node64 data, credentials or certificate keys.

## Existing local installation

A repository app and a local app have different Home Assistant IDs. To preserve an existing `local_node64_local` installation, keep its local slug and point its `config.yaml` at `ghcr.io/no3x/node64-home-assistant`. Set `version` to the published tag, reload the app store and update the existing app. Back up the app before updating. Do not start a second instance on the same host ports.

The local installation’s version must be synchronized manually after a successful release. New installations from this repository receive version updates through the store.
