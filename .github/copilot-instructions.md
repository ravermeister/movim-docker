# Movim Docker repository

This repository packages the upstream Movim PHP application and optional Galène service into Debian-based Docker images. It does not contain the Movim application source or a project test suite.

## Build and validation

- Primary build is Docker Buildx. The Dockerfile expects `assets/galene.tgz` to already exist:
  - `docker buildx build --platform linux/amd64 --build-arg MOVIM_GIT_REPO=https://github.com/movim/movim.git --build-arg MOVIM_VERSION=<version> --target movim-amd64 -t movim:local .`
  - ARM64: use `--platform linux/arm64 --target movim-arm64`.
- The current Movim and Galène versions are in `VERSION`:
  - `movim_version` is a Movim commit/tag used by `git checkout`.
  - `galene_version` selects the Galène release; `tasks_vision_version` is the bundled MediaPipe tasks package version.
- Validate Compose files without starting services:
  - `docker compose -f docker-compose.yml config`
  - `docker compose -f assets/docker-compose.yaml config`
- Validate the example runtime locally only after replacing the placeholder host paths in `docker-compose.yml` and providing an environment file based on `assets/.env.example`.
- Start the Compose stack with `docker compose -f docker-compose.yml up -d`; the image health check probes `http://localhost:80/`.
- The image exposes nginx on container port `80`, the daemon/WebSocket on port `8080` behind nginx `/ws/`, and Galène on `8443`/`1194` plus container port `18443`.
- Test a running container's admin command with:
  - `docker compose exec -u www-data movim bash -c 'cd /usr/local/share/movim && php daemon.php setAdmin example@movim.eu'`
- There is no repository test runner or lint configuration. Useful targeted checks are Docker Compose config validation, `docker buildx build`, shell syntax `bash -n assets/entrypoint.sh`, and nginx/PHP syntax checks inside a built or running image.
- GitLab CI builds images under `.gitlab/`. `.gitlab-ci.yml` runs prepare, Galène sync, build, test, then release stages; CI, not `docker-compose.yml`, creates `assets/galene.tgz`.
- CI tests the exact staged image by running `bash -n` on the entrypoint, `php-fpm -t`, `nginx -t`, and `php -l daemon.php` inside the container.
- Build jobs push uniquely tagged candidates to the GitLab Container Registry for the test stage. Configure registry cleanup for old pipeline candidate tags as appropriate.
- Enable the GitLab Container Registry on both projects; the build/test flow stages candidate images there using GitLab's predefined `CI_REGISTRY_*` variables.
- Set masked GitLab CI/CD variables `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` on both GitLab instances for Docker Hub publishing; protect `main` and `develop` so release credentials are only exposed to trusted branch pipelines.

## Architecture

- `Dockerfile` defines separate AMD64 and ARM64 base stages, then `movim-amd64` and `movim-arm64` stages. Both stages clone and checkout Movim, run `composer install`, and install the prebuilt Galène archive.
- AMD64 jobs run on the `gitlab-org-docker` runner on `gitlab.com`; ARM64 jobs and multi-architecture manifest assembly use the `docker` and `arm64` runner tags on `gitlab.rimkus.it`. Both instances must run the same `main`/`develop` commit: the ARM64 release waits for both architecture tags on Docker Hub before publishing the version and alias manifests.
- Version tags come from the first line of `VERSION`: `main` publishes that version plus `latest`; `develop` publishes `<version>-SNAPSHOT` plus `SNAPSHOT`; other branches and merge requests build/test only. `main` also creates a GitLab Release linking to the Docker Hub tag.
- Use a new `movim_version` value for each `main` release because the GitLab Release uses that value as its Git tag.
- `assets/entrypoint.sh` is the container entrypoint:
  - as root, renders nginx templates with `envsubst`, starts PHP-FPM and nginx, fixes writable volume ownership, then switches to `www-data`;
  - as `www-data`, runs the Movim migration and starts `php daemon.php start`.
- Runtime PHP code is outside this repository: `/usr/local/share/movim` is created from the upstream Movim checkout during the image build.
- nginx receives PHP requests through the `movim-fpm.sock` PHP-FPM socket and proxies `/ws/` to the Movim daemon on `127.0.0.1:8080`. Galène uses `18444` internally and nginx on `18443` for its WebSocket/API proxy.
- Persistent runtime state is `/usr/local/share/movim/cache`, `/usr/local/share/movim/public/cache`, `/usr/local/share/movim/log`, and optional Galène data/groups under `/usr/local/share/galene`.
- Compose is deployment configuration, not the database/XMPP stack: the Movim container requires an external database and XMPP component configuration supplied by `.env` or mounted configuration.

## Conventions and maintenance

- Keep the AMD64 and ARM64 Dockerfile stages behaviorally aligned. Shared package and PHP settings belong in `assets/`; only platform-specific base images should differ.
- Keep nginx, PHP-FPM, PHP ini, environment examples, and Compose configuration consistent with `/usr/local/share/movim` and `/run/php/movim-fpm.sock`.
- Service startup must retain the root-to-`www-data` handoff: privileged service initialization happens as root, while migrations and `daemon.php` run as `www-data`.
- Update `VERSION` when changing upstream artifact versions. The GitLab CI templates derive build arguments and Galène package names from this file.
- Galène support is treated as a generated artifact: `assets/galene.tgz` is rebuilt/uploaded in GitLab CI, or downloaded from the generic package registry when that version already exists. Only `main` and `develop` publish the artifact; feature/MR pipelines only use it for the image build.
- Preserve placeholders in deployment Compose files (`/path/to/...` or `/etc/movim/...`) unless the change is intentionally environment-specific.
