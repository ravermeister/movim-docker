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
- GitLab refuses to create Git tags whose names start with a 40-character SHA, including suffixed tags such as `<sha>-SNAPSHOT-<pipeline>`. Use the first 12 characters of the leading SHA in the GitLab release tag and preserve any suffix; keep Docker Hub image tags unchanged.

## README and project overview badges

- Show the `main` pipeline status, linked to the GitLab pipelines page.
- Show the latest GitLab release, linked to GitLab releases.
- Show the Docker Hub image version, linked to `https://hub.docker.com/r/ravermeister/movim/tags`.
- Keep the same badges in `readme.md` and the GitLab project description.

## Sync failure: job 38936

1. MR !8 added secret-safe phase markers and was merged.
2. Scheduled pipeline 36519 identified the failure at `commit VERSION update`.
3. The file API successfully created the updater commit, but the job assumed its response contained `.commit_id`; this field was absent, so `jq -er` exited before the MR was created.
4. The fix reads `.commit.id` and `.commit.message` from the updater branch API, then validates the expected commit message before opening the MR.
5. After the fix MR passes and is merged, run the schedule once and verify that it creates the upstream MR and enables auto-merge.

Evidence: job 38936 initially failed at `script_failure` on commit `a938dda`. Diagnostic run 38959 on commit `623f7d5` confirmed the `commit VERSION update` phase; the updater branch commit `c087a39815e7a8f2569c909457628068da94d1fb` and updated `VERSION` existed, but no MR was created. Never log token values.

## Release tag failure

- On 2026-12-21, main pipeline 36526 published the Docker Hub manifest but could not create the GitLab release for `d0aa73679df21e36489a1f1609f460c264fbbd81`.
- GitLab 19.6.4 returns `You cannot create a tag with a SHA-1 or SHA-256 tag name` for a bare full commit SHA and for a tag beginning with that SHA followed by `-SNAPSHOT-<pipeline>`. `glab release create` surfaced this as an HTTP 500 Uberspace error page; the proxy was not the root cause.
- Use only the first 12 characters of a leading 40-character hexadecimal SHA in the GitLab release tag, preserving any suffix (on either `main` or `develop`). Docker Hub image tags and release asset links continue to use the unchanged image version.
- The main release was recovered as `movim-d0aa73679df21e36489a1f1609f460c264fbbd81`; the post-MR develop snapshot release was recovered as `movim-d0aa73679df21e36489a1f1609f460c264fbbd81-SNAPSHOT-313`.
