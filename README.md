# ARTEX sandbox image mirror

Public mirror of the upstream ARTEX sandbox container image:

- Upstream: [RuoJi6/ARTEX](https://github.com/RuoJi6/ARTEX) (`Dockerfile.sandbox`)
- Upstream image: `docker.io/ruoji6/artex-sandbox:latest`
- Mirror image: `ghcr.io/daniuzi2333/artex-sandbox:latest`
- Platforms: `linux/amd64`, `linux/arm64`
- License: [AGPL-3.0](LICENSE)

## Pull

```bash
docker pull ghcr.io/daniuzi2333/artex-sandbox:latest
```

The GHCR package must be set to **Public** once in its
[package settings](https://github.com/users/daniuzi2333/packages/container/artex-sandbox/settings);
the workflow cannot change package visibility. Once public, it can be pulled
anonymously. The workflow copies the upstream OCI index with all platforms and
attestations; the resulting image digest matches the upstream
`ruoji6/artex-sandbox:latest` digest at sync time.

## Sync

The image is copied, not rebuilt, by [`.github/workflows/sync-image.yml`](.github/workflows/sync-image.yml).
It runs when the workflow file is pushed to `main`, or manually from the Actions tab
("Run workflow"). It does not run on a schedule, so a new upstream image is picked up
only when the workflow is dispatched.

After copying, the workflow verifies an anonymous manifest request, both required
platforms, and that the GHCR digest equals the upstream digest. The verification
fails until the package is public.

## Scope

This repository only mirrors the sandbox image. Source code, main service and gateway
images remain in the upstream project. `Dockerfile.sandbox` is kept here as a reference
copy of the upstream build recipe; this repository does not build from it.

Not affiliated with the upstream project.
