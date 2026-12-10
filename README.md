# docker-cache

Dummy repo to assign docker image caches.
These docker images are used for docker build cache: `ghcr.io/visualon/cache`.

## Cleanup

The [cleanup](.github/workflows/cleanup.yml) workflow runs hourly and deletes from `ghcr.io/visualon/cache`:

- per-commit test images (tags ending in `-<commit sha>`) after 24 hours
- untagged versions after 7 days

Other tags are kept. The repository needs the admin role on the package.
