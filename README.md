# Carbon-Evo Web

Personal + professional hub for Carbon-Evo — AI research & build lab by Fernando Pitso.

## What This Is

- **Hub page** → `index.html` — Personal site, venture showcase, skills, metadata index
- **OAuth CIMD** → `client.json` — Self-hosted OAuth identity endpoint per `draft-ietf-oauth-client-id-metadata-document-01`
- **Resource index** → `resources.json` — Machine-readable catalog of all accounts, tools, infrastructure, and agent metadata

## Live URLs

| Path | Purpose |
|---|---|
| `/` | Carbon-Evo Hub page |
| `/client` | OAuth CIMD JSON |
| `/.well-known/oauth-client` | Alt CIMD discovery |
| `/resources.json` | Structured resource index |

## Deploy

This site is deployed via **Cloudflare Pages** with auto-deploy on push.

1. Push to `main` → Cloudflare builds and deploys automatically
2. No build step required — pure static files
3. Custom domain can be added via Cloudflare DNS

## Stack

*   **Hosting:** Cloudflare Pages (free tier)
*   **SSL:** Cloudflare (automatic)
*   **Standards:** OAuth CIMD (IETF draft), CORS, `.well-known`
