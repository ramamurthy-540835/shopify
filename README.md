# Unified Merchant Command Center (Shopify)

AI agent orchestrator for a Shopify merchant: one app to replace ~17 single-purpose store apps, a social posting agent, and Amazon/Walmart/eBay order + inventory consolidation.

**Start here: [AGENT_BRIEF.md](AGENT_BRIEF.md)** — the build order, rules, and scope for the coding agent.

## Environment

| Thing | Value |
|---|---|
| GCP project | `futuregenai-2027` |
| Shopify dev store | `3ypawr-44.myshopify.com` (admin: `admin.shopify.com/store/3ypawr-44`) |
| Shopify app | "Unified Marchant Command Cent" — Dev Dashboard app, client-credentials grant |
| Secrets (GCP Secret Manager) | `shopify-api-key`, `shopify-api-secret`, `shopify-store-handle` |
| Stack | Python, Google Agent Development Kit (ADK), BigQuery for logging |

All secrets live in Secret Manager — never in code or in this repo.

## Getting a Shopify Admin API token

The app uses the client-credentials grant (no OAuth redirect dance):

```
POST https://{store}.myshopify.com/admin/oauth/access_token
{"client_id": <shopify-api-key>, "client_secret": <shopify-api-secret>, "grant_type": "client_credentials"}
```

Tokens expire in ~24h — fetch one per run, don't persist it.

## Working sample

`_extract/shopify-test-build.yaml` is a known-good Cloud Build config that authenticates, reads the shop, and lists products:

```
gcloud builds submit --no-source --config _extract/shopify-test-build.yaml --project futuregenai-2027
```

(Cloud Build is used because the original dev machine sits behind a corporate network that blocks shopify.com; if your network can reach Shopify directly you can run the same Python inline.)

## Current state (29-Dec-2026)

- Dev store active, app installed and approved with full Admin API scopes (trim before any real-store install).
- One test product exists: "Omega-3 Fish Oil Capsules (EPA & DHA)", handle `omega-3-fish-oil-capsules-epa-dha`, ₹899.
- `social-posts-omega3.md` — sample output of the social-posting agent's target format.
- `SCOPE.txt` — original scope notes from the kickoff.
