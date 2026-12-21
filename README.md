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

Home Assistant installs the GHCR image named by `image` in `node64/config.yaml`, using its `version` as the container tag. Git tags and GitHub Releases provide source snapshots and release notes. They are optional for installation.

After a successful publication from `main`, the release workflow creates `v<version>` on the exact commit used for the build and publishes a GitHub Release with links to the image build and upstream release notes. Failed builds and pull requests do not create releases. Reruns preserve existing tags and releases. Reusing a version for a different published commit causes the release workflow to fail, so bump the version for each new release.

For a release, bump the quoted `version` in `node64/config.yaml`. The workflow reads this version and passes it to the Docker build automatically. Update the upstream Node64 image tag in `node64/Dockerfile` only when upgrading Node64 itself. Push to main and wait for the workflow to succeed. Never commit Node64 data, credentials or certificate keys.

## Testing a branch

An authorized maintainer can run **Build and publish Node64** on a `test-*` branch with **publish_candidate** enabled. The candidate version in `node64/config.yaml` must be numerically newer than the version on `main`. Both architectures are built and published under that candidate version. These tags may be rebuilt while testing. A branch build does not create a stable Git tag or GitHub Release.

Add `https://github.com/No3x/node64-home-assistant#test-net-admin` to Home Assistant's app repositories to install that branch. Branch repositories have separate app IDs and separate data directories. Back up the stable app and transfer a copy of its data before testing. Because Node64 uses host networking, stop one instance before starting the other. Keep automatic updates disabled on the test app. Returning to the stable app may briefly interrupt DNS and proxy services.

## Automatic upstream updates

The [upstream check](.github/workflows/check-upstream.yml) runs every six hours and can also be started manually from GitHub Actions. It checks Docker Hub for newer stable `x64gmbh/node64` version tags with Linux amd64 and arm64 images. When one is available, it updates the pinned image and add-on version, commits to `main`, and triggers the parallel build and GHCR publication.

The first add-on revision for a new upstream version is `<upstream-version>-1`. The workflow requires permission to push to `main` and dispatch Actions workflows. If branch protection blocks the push or dispatch fails, resolve the reported error and run the build workflow manually if needed. Updates are published automatically; review upstream release notes before installing them in Home Assistant.
