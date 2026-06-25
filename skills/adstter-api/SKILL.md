---
name: adstter-api
description: Help a development team integrate THEIR software with the Adstter Digital Signage API. Use when a developer is writing or maintaining code in their own product that calls the Adstter API — implementing the Auth0 token exchange and refresh inside their app, building a typed API client/wrapper/SDK, wiring endpoints (ads, campaigns, publishing, stats) into their backend, mapping Adstter entities to their domain model, handling pagination/retries/errors, or debugging their integration's HTTP/auth failures. Triggers on "integrate with Adstter", "Adstter API client", "call the Adstter API from <language>", "Adstter OAuth / id_token / refresh token in my app", "publish to Adstter from our system", "pull Adstter stats into our dashboard". Source of truth is the public api_documentation wiki.
allowed-tools: Read, Write, Edit, Bash, Grep, Glob, WebFetch
---

# Integrate your software with the Adstter API

This skill helps a **development team build and maintain an integration with the Adstter Digital Signage API inside their own codebase** — any language/stack. You are not operating Adstter on the user's behalf through chat; you are helping them write durable code that does, and debugging it when it misbehaves.

The **single source of truth** is the public documentation wiki:

> https://github.com/adstter/api_documentation/wiki

The `reference/` files bundled here are **condensed, public quick-references**. For an exact payload, a current endpoint, or anything not covered, **fetch the relevant wiki page** (`WebFetch`) rather than guessing.

## Ground rules

- **Public information only.** Everything comes from the public wiki/Swagger. Never invent undocumented endpoints or behavior.
- **Secrets belong in the partner's app config**, not in code or this repo. Generate code that reads `CLIENT_ID` / `CLIENT_SECRET` / `REFRESH_TOKEN` / `USER_ID` from environment variables or a secret manager.
- **Write code that fits their codebase.** Match their language, HTTP client, error-handling style, and project layout. Don't impose a stack.
- **Confirm before destructive calls** when testing (unpublish/delete are reversible only by re-creating the entity).

## How to help them integrate

Work through these as needed for what they're building.

1. **Understand the goal & stack.** What does their product need to do with Adstter (publish content? sync screens? pull reproduction stats into a dashboard?) and in what language/framework? That decides what you build.

2. **Implement authentication in their app.** Exchange the long-lived refresh token for an Auth0 `id_token`, then send it as `access_token` with `userId` on every call. Build it as a small **token provider that caches the `id_token` until it expires and refreshes on demand** — not a fresh exchange per request. → `reference/authentication.md` · `reference/integration-patterns.md` · [wiki: Autenticación](https://github.com/adstter/api_documentation/wiki/Autenticación)

3. **Build a thin API client.** A small module exposing the endpoints they need, with one place that injects auth + `userId` + `alt=json` and parses responses. → `reference/integration-patterns.md` (suggested client shape).

4. **Wire the flows they need:**
   - **Publishing** (create ad/campaign, list screens/groups, publish with a calendar — the *two-step* publish) → `reference/publishing.md` · [wiki: Guía publishers](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers)
   - **Per-ad schedule inside a campaign** (the `PublicationInfo` override) → `reference/publication-info.md` · [wiki](https://github.com/adstter/api_documentation/wiki/PublicationInfo-y-override-por-anuncio)
   - **Performance stats** (per screen / per ad / per campaign) → `reference/stats.md` · [wiki: Reportes](https://github.com/adstter/api_documentation/wiki/Reportes-de-desempeño-de-campañas)

5. **Encode the gotchas in code, not in their heads:** the two-step publish (inline fails silently with `code:0`), schedule dates in the **screen's local time** (trailing `Z` ignored), screen-group kind is `DeviceGroup` (not `Group`), POST bodies need `content-type: application/json`, cursor pagination for device/group queries, and "stats of a campaign" use `findStatsByPublicationPublishable…` not `findStatsByPublishable…`. → `reference/integration-patterns.md`

6. **Test against the API.** Help them write a smoke test / script that authenticates and does one read call, then build up. Use their own service-account credentials from env; never hardcode.

7. **Debug their integration.** When a call fails, reason from the symptom: `401/500` → token/audience/base-URL; empty result on campaign stats → wrong stats endpoint; `code:0` but nothing persisted → inline publish instead of two-step; body not parsed → missing `content-type`.

## Producing code

- Generate the auth token-provider and a small client module in their language; keep endpoint URLs and the `{kind, appId, id}` entity shape in one place.
- Prefer small, readable functions over a giant SDK unless they ask for one.
- Reflect the wiki's shell conventions (`BASE`, `Q`, `H`) when showing curl, so snippets map cleanly onto their HTTP code.

## Reference files

- `reference/authentication.md` — get an `id_token`, base URL, per-call anatomy.
- `reference/integration-patterns.md` — token caching/refresh, client structure, pagination, retries, error handling, the cross-cutting gotchas (for writing robust integration code).
- `reference/publishing.md` — create campaign, add ads, publish to a screen/group with a calendar.
- `reference/publication-info.md` — how `PublicationInfo` works (defaults vs override) and giving one ad its own schedule inside a campaign.
- `reference/stats.md` — performance reports per screen, per ad, per campaign.

When a reference file and the live wiki disagree, **the wiki wins** — and tell the user so the reference can be refreshed.
