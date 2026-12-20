# Agent context for movim-docker

Keep durable user decisions and implementation facts here so future work can use them. Update stale details when decisions change. Do not store tokens, credentials, or raw conversation transcripts.

## Working preference

- For multi-step requests, outline the plan first, then implement it in the same task when feasible.
- Preserve relevant user decisions and technical context; keep this file concise and secret-free.

## Project decisions

- Upstream Movim source is `https://github.com/movim/movim.git`, branch `master`; `VERSION` pins its commit.
- The published Docker Hub image is `ravermeister/movim`.
- GitLab project: `xmpp/movim-docker` on `https://gitlab.rimkus.it`.
- Feature and merge-request pipelines build and test. `main` and `develop` publish images; `main` publishes the stable version and `latest`, while `develop` publishes snapshot tags.
- The `develop` upstream check is scheduled monthly on the first day at 02:00 `Europe/Berlin`. It opens an MR for an upstream pin change and enables auto-merge after its pipeline succeeds.
- `UPSTREAM_SYNC_TOKEN` is a protected, masked project variable. The `raver-ai` project token has API/self-rotation permissions; the updater rotates it with 45 days or less remaining, requests a 90-day expiry, and updates the CI variable. Never record token values here.

## README and project overview badges

- Show the `main` pipeline status, linked to the GitLab pipelines page.
- Show the latest GitLab release, linked to GitLab releases.
- Show the Docker Hub image version, linked to `https://hub.docker.com/r/ravermeister/movim/tags`.
- Keep the same badges in `readme.md` and the GitLab project description.

## Active investigation: job 38936

1. Add secret-safe phase markers and failure reporting to `upstream_movim_sync`.
2. Run the scheduled job once to expose the failing phase.
3. Apply the smallest root-cause fix, validate it, and verify the job again.

Known evidence: job 38936 is a scheduled `upstream_movim_sync` job on `develop`, commit `a938dda`, and ended with `script_failure`. Both public and authenticated raw traces collapse the multiline script and expose no command-level output. The user approved adding safe phase diagnostics rather than guessing at a fix. Never log token values.
