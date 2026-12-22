# Movim Docker repository

This repository packages the upstream Movim PHP application and optional Galène service into Debian-based Docker images. It does not contain the Movim application source or a project test suite.

## Agent workflow

- Read `.github/agent/README.md` at the start of each task and keep durable implementation decisions there. For multi-step tasks, outline a plan first and then execute it; never store secrets or raw conversation transcripts.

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
- GitLab CI builds images under `.gitlab/`. `.gitlab-ci.yml` runs prepare, Galène sync, one build-and-test job per architecture, then release stages; CI, not `docker-compose.yml`, creates `assets/galene.tgz`.
- CI tests images by running `bash -n` on the entrypoint, the installed versioned PHP-FPM binary with `-t`, `nginx -t`, and `php -l daemon.php` inside the container.
- Feature branches and merge requests build and test locally on the native runner without registry login or image publishing.
- `main` and `develop` push an architecture image to Docker Hub only after its in-job test passes; the release stage assembles version/alias tags. Set a masked `DOCKERHUB_TOKEN` CI/CD variable on both GitLab instances and protect `main`/`develop`; `DOCKERHUB_USERNAME` is `ravermeister`.
- On `gitlab.rimkus.it`, scheduled runs on `develop` check upstream Movim `master` monthly on the first day at `02:00 Europe/Berlin` and open an auto-merge MR when its pinned commit changes. Configure the schedule and a masked, protected `UPSTREAM_SYNC_TOKEN` CI/CD variable with `api` scope and permission to update branches and merge into `develop`. The job self-rotates the `raver-ai` project token when it expires within 45 days, requests a 90-day expiry, and updates the CI variable with the returned token.

## Architecture

- `Dockerfile` defines separate AMD64 and ARM64 base stages, then `movim-amd64` and `movim-arm64` stages. Both stages clone and checkout Movim, run `composer install`, and install the prebuilt Galène archive.
- AMD64 jobs run on the `gitlab-org-docker` runner on `gitlab.com`; ARM64 jobs and multi-architecture manifest assembly use the `docker` and `arm64` runner tags on `gitlab.rimkus.it`. Both instances must run the same `main`/`develop` commit: the ARM64 release waits for both tested architecture tags on Docker Hub before publishing the version and alias manifests.
- Version tags come from the first line of `VERSION`: `main` publishes that version plus `latest`; `develop` publishes `<version>-SNAPSHOT` plus `SNAPSHOT`; other branches and merge requests build/test only. `main` creates a versioned GitLab Release, and `develop` creates a unique Snapshot release; both link to the Docker Hub image.
- Use a new `movim_version` value for each `main` release; whenever a GitLab release tag starts with a full 40-character commit SHA (including a `develop` snapshot suffix), use only its first 12 characters and preserve any suffix. Keep the Docker Hub image tag equal to the image version.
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
- `VERSION` pins Movim to an upstream commit and pins Galène and MediaPipe assets. The nightly upstream job updates only `movim_version` through a merge request; GitLab CI derives build arguments and Galène package names from this file.
- Galène support is treated as a generated artifact: `assets/galene.tgz` is rebuilt/uploaded in GitLab CI, or downloaded from the generic package registry when that version already exists. Only `main` and `develop` publish the artifact; feature/MR pipelines only use it for the image build.
- Preserve placeholders in deployment Compose files (`/path/to/...` or `/etc/movim/...`) unless the change is intentionally environment-specific.
