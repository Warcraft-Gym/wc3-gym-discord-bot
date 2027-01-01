---
type: Runbook
title: Deploy the adapter and the Worker
description: A push to main deploys staging and a published GitHub Release deploys production, for the adapter on Vercel and for the Worker on Cloudflare; just release publishes the Release.
resource: ../../../justfile
tags: [deploy]
generated: { by: claude-code/claude-fable-5-2, at: 2027-01-01T02:25:00Z }
stale_after: 2027-06-28T00:00:00Z
sources:
  - id: justfile
    resource: ../../../justfile
    title: just release and just deploy
  - id: cron-justfile
    resource: ../../../cron/justfile
    title: just cron deploy
  - id: adapter-workflow
    resource: ../../../.github/workflows/deploy.yml
    title: The adapter workflow
  - id: workflow
    resource: ../../../.github/workflows/deploy-cron.yml
    title: The Worker workflow
---

# The adapter

Vercel builds nothing by itself: `git.deploymentEnabled` is false in `vercel.json`. The workflow `deploy.yml` deploys with the Vercel CLI, after the tests and the lint pass.

- A push to `main` that changes the adapter builds a preview and moves the staging address to it. The adapter is `app.py`, the dependency files, `vercel.json` and the workflow itself. The staging address is `STAGING` in the workflow.
- A published GitHub Release tagged `vYYYY.MM.DD.N` on a commit on `main` builds production. A prerelease, another tag shape or a commit that is not on `main` builds nothing.

```
just release   # publishes the Release of the current main
```

Decided 2026-12-28: a merge reaches staging only and a Release reaches production, so that a change is tried on staging first.

Production and staging each have their own Discord application. The project holds `DISCORD_PUBLIC_KEY` and `BACKEND_URL` once per target: the Production values name the production application and the production backend, the Preview values the staging application and the staging backend. A deployment reads its values when it is built. After a changed Preview value, run the workflow by hand on `main`: `gh workflow run deploy.yml --ref main`. After a changed Production value, rerun the run of the last Release.

The workflow reads one repository secret, `VERCEL_RELEASE_TOKEN`. Give it a Vercel token scoped to this project only. Discord sends no login: the staging address must answer without one.

By hand, from the linked checkout, outside the workflow:

```
just deploy staging   # a preview from the working tree; no address moves to it
just deploy           # builds production from the working tree, with no Release
```

`vercel.json` sets `maxDuration` to 60 seconds so the background forward is not cut. After the first deploy of a target, paste its address plus `/interactions` into the Interactions Endpoint URL field of that target's application in the Discord Developer Portal: the production URL for the production application, the staging address for the staging application. The save succeeds when the adapter answers the PING with that application's key.

# The Worker

`deploy-cron.yml` runs `just cron test` and then deploys one Worker. A push to `main` that touches `cron/` deploys the staging Worker. A published GitHub Release deploys the production Worker, under the same tag rule as the adapter. A run started by hand from the Actions tab deploys the staging Worker. The workflow reads two repository secrets: a Cloudflare API token with Worker edit rights and the Cloudflare account id.

By hand, with the same two values in the environment:

```
just cron deploy staging
just cron deploy
```

`just cron deploy` deploys the code only. `CRON_SECRET` is set per Worker in the Cloudflare dashboard and survives every deploy.

# Check a deploy

- The adapter: `GET /health` answers `{"ok": true}`. A real check is a slash command in the target's guild.
- Every command of one application gets no answer: its Interactions Endpoint URL names the other target's adapter, which answers 401 to a key it does not hold. Compare the URL with the target's address.
- The Worker: `cd cron && npx wrangler@3.114.17 tail` streams the next scheduled run. Cron Events in the Cloudflare dashboard list every run and whether it threw.
