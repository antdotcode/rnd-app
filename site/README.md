# getRND site

Marketing site for getRND (getrnd.ai). It's static HTML in `public/`, served by the Cloudflare Worker `rnd-site` with static assets.

## Deploys

Cloudflare Workers Builds deploys straight from GitHub (connected 12 Dec 2026). Every push to `main` deploys the `rnd-site` Worker, and other branches get preview URLs. Nothing runs on anyone's PC.

The Workers Builds settings are:

| Setting | Value |
|---|---|
| Repository | antdotcode/rnd-app |
| Production branch | main |
| Root directory | site |
| Build command | (none) |
| Deploy command | npx wrangler deploy |

To check the site locally, run `npx wrangler dev` from this folder.
