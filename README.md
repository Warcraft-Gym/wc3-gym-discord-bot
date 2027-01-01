# wc3-gym-discord-bot

The Discord interactions adapter for Warcraft Gym. Discord POSTs every slash command, button press and autocomplete to `/interactions`. The adapter checks Discord's Ed25519 signature, answers inside Discord's 3-second wall, and forwards the signed payload unchanged to the backend, which checks the same signature again and does the work. The adapter knows no command and holds no bot token.

It is one Starlette route on Vercel. A one-file Python function cold starts in about 0.85 s here, measured; the backend app takes 4 s, which is why this adapter exists.

## Environment

| name | value |
|---|---|
| `DISCORD_PUBLIC_KEY` | the app's Public Key from the Discord Developer Portal |
| `BACKEND_URL` | the backend route in full, e.g. `https://<backend>/discord/interactions` |

## Set up

1. Create the Vercel project from this repo. Vercel detects `app.py` and routes every path to it.
2. Set the two environment values on the project.
3. In the Developer Portal, set the Interactions Endpoint URL to `https://<project>.vercel.app/interactions`. Discord sends a PING; the save succeeds when the adapter answers it.

Production and staging each have their own Discord application. The project holds the two values once for Production and once for Preview, and the staging application's Interactions Endpoint URL is the staging address (`STAGING` in the workflow `deploy.yml`) plus `/interactions`.

## Deploy

Vercel builds nothing by itself. A push to `main` that changes the adapter builds staging. `just release` publishes a GitHub Release, which builds production and deploys the production Worker.

## Run

```
just test
just dev      # needs .env with the two values
just release  # a GitHub Release of main: builds production
```

## Cast reminders

`cron/` is a Cloudflare Worker that calls the backend's `GET /jobs/cast-reminders`, one Worker for prod and one for staging, each against its own backend. It ticks every minute and calls once the stored next run has come, and at least once a day; the backend pushes a new next run to the Worker's `POST /next-run` when it changes. Without the `STATE` KV binding, while nothing is stored in it, or once the stored time is more than ten minutes past, the Worker calls on every fifth minute. Both run on the same schedule, and each call can post in Discord, in the channels its backend's settings name. The workflow `deploy-cron.yml` runs `just cron test`, then deploys the staging Worker on every merge that touches `cron/` and the production Worker on every Release. It needs the repository secrets `CLOUDFLARE_WORKER_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Each Worker holds its own `CRON_SECRET`, set in the Cloudflare dashboard; the backend checks it as `CLOUDFLARE_CRON_SECRET` and sends it as the bearer of its push.

```
cd cron && npx wrangler@3.114.17 tail                  # watch prod runs
cd cron && npx wrangler@3.114.17 tail --env staging    # watch staging runs
```
