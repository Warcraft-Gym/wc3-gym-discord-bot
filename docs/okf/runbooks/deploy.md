---
type: Runbook
title: Deploy the adapter and the Worker
description: The adapter deploys to Vercel with just deploy; the Worker deploys to Cloudflare from a GitHub workflow on merge, or by hand with just cron deploy.
resource: ../../../justfile
tags: [deploy]
generated: { by: claude-code/claude-fable-5-2, at: 2026-12-28T17:30:00Z }
stale_after: 2027-04-06T00:00:00Z
sources:
  - id: justfile
    resource: ../../../justfile
    title: just deploy
  - id: cron-justfile
    resource: ../../../cron/justfile
    title: just cron deploy
  - id: workflow
    resource: ../../../.github/workflows/deploy-cron.yml
    title: The Worker workflow
---

# The adapter

The Vercel project is linked to this repository. A push to `main` deploys production. No other push builds anything: the project makes no preview from Git, so neither `staging` nor a pull request branch deploys. By hand, from the linked checkout:

```
just deploy staging   # a preview from the working tree, served at the staging address
just deploy           # promotes the working tree to production
```

Production and staging each have their own Discord application. The project holds `DISCORD_PUBLIC_KEY` and `BACKEND_URL` once per target: the Production values name the production application and the production backend, the Preview values the staging application and the staging backend. A deployment reads its values when it is built, so a changed Preview value needs `just deploy staging` again.

`just deploy staging` moves the staging address, the `staging` variable in the `justfile`, to the new preview. Discord sends no login: the staging address must answer without one.

`vercel.json` sets `maxDuration` to 60 seconds so the background forward is not cut. After the first deploy of a target, paste its address plus `/interactions` into the Interactions Endpoint URL field of that target's application in the Discord Developer Portal: the production URL for the production application, the staging address for the staging application. The save succeeds when the adapter answers the PING with that application's key.

# The Worker

Every merge that touches `cron/` runs `deploy-cron.yml`: `just cron test`, then `just cron deploy staging`, then `just cron deploy prod`. The workflow reads two repository secrets: a Cloudflare API token with Worker edit rights and the Cloudflare account id. Run the workflow by hand from the Actions tab with `workflow_dispatch`.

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
