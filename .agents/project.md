# Project profile

## Commands

- `npm ci`, then `npm run db:migrate:local && npm run dev`. Sign-in needs `.dev.vars`, described in `README.md`.
- One test file: `npx vitest run test/stocktake.test.ts`.
- `wrangler.test.jsonc` holds the bindings the tests use, so they need no account.
- `npm test` stops each test after 5 seconds, which a busy machine exceeds. The gate runs `npm run test:cloudflare`, as CI does: the same tests with 15 seconds.

## Proof

Exercise the affected flow with local Wrangler bindings, signed in as a role that may use it and as one that may not. Every new endpoint that touches a tenant needs a test that another tenant cannot reach it.

For interface changes, look at the page on a desktop and a phone width. Warehouse screens are used one-handed with a scanner.

## High-risk areas

- **Tenant isolation**: membership checks in the public Worker and the actor headers it sets for `TenantStore`.
- **Stock and money**: movements, reservations, stocktakes, and order snapshots. History is never rewritten.
- **Schemas**: `migrations/` for the control plane, and the ordered tenant and integration schemas inside the Durable Object. Existing tenants migrate in place.
- **Connectors** (Shopify, Xero): webhooks arrive twice and out of order.
- **Existing resource names.** `ordermate-*` resources and headers are live identifiers. Do not rename them.

## Where things live

Start with `docs/architecture.md`. `docs/implementation-status.md` and `docs/next-agent-handoff.md` record progress on given dates, so check them against the code. `docs/cloudflare-ci.md` and `docs/staging.md` cover the build and the staging environment, and `docs/brand.md` the naming.

## Delivery

Branch, then a pull request against `main`. Cloudflare Workers Builds verifies each push. The GitHub workflow is a manual fallback that uses paid minutes. Deployments, and any command with `--remote` or `staging`, need the owner's approval.
