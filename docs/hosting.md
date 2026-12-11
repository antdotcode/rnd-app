# Hosting and data residency

Decided by Ant, 11 Dec 2026.

- **Site (getrnd.ai):** Cloudflare Worker with static assets, served from Cloudflare's global network. Public content only.
- **App:** runs on Cloudflare Workers.
- **Customer data:** stored in Australia. The database (managed Postgres) and file storage live in a Sydney region from a provider that contractually guarantees the location, such as AWS RDS and S3 in ap-southeast-2. Workers reach the database through Hyperdrive. Do not keep customer data in D1, R2 or KV, because Cloudflare can't guarantee an Australian location for them (it only guarantees the EU, US and FedRAMP).
- **What we can claim:** "Your data is stored in Australia." Don't claim that processing, sign-in or email happen in Australia end to end. Requests can pass through Cloudflare data centres outside Australia.
- **Later:** if a large or government customer needs processing in Australia as well, move the app API to the Sydney region, or add Cloudflare Enterprise Regional Services (Australia).
