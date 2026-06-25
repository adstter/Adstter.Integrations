# Integration patterns (quick-reference for writing a client)

For developers building an Adstter integration **in their own codebase**. Language-agnostic; translate the shapes into your stack. Pairs with `authentication.md` and the public wiki.

## 1. Token lifecycle (don't mint per request)

The Auth0 `id_token` is a JWT with an `exp` (expiry) claim. Exchange the refresh token **once**, cache the `id_token`, reuse it until shortly before `exp`, then refresh.

```
TokenProvider:
  state: cached_token, expires_at
  getToken():
    if cached_token is null OR now >= (expires_at - 60s):
        resp = POST https://${AUTH0_DOMAIN}/oauth/token
               { grant_type: "refresh_token", client_id, client_secret, refresh_token }
        cached_token = resp.id_token
        expires_at   = decodeJwt(resp.id_token).exp
    return cached_token
```

- Refresh proactively (e.g. 60s before `exp`) to avoid mid-request expiry.
- Make it concurrency-safe (one refresh at a time) if your app is multi-threaded.
- Credentials come from env / secret manager — never compiled in.

## 2. Shape of a thin client

One place injects auth and the common query params; callers just pass path + body.

```
AdstterClient(base = "https://front-end-dot-papirodev.appspot.com/_ah/api",
              userId, tokenProvider):

  call(method, path, body=null, extraQuery={}):
    query = { userId, access_token: tokenProvider.getToken(), alt: "json", ...extraQuery }
    resp  = httpRequest(method, `${base}${path}?${encode(query)}`,
                        headers={ "content-type": "application/json", "accept": "*/*" },
                        body = body ? json(body) : null)
    return parse(resp)        // see error handling below
```

Then domain methods wrap `call`, e.g. `listDevices(query)`, `createCampaign(...)`, `publish(...)`, `statsByCampaign(...)`.

### Entity references — the `{kind, appId, id}` shape

Adstter identifies entities by a **Key object**, not a bare id:

```json
{ "kind": "Campaign", "appId": "s~papirodev", "id": "5667518067376128" }
```

Keep a single helper `key(kind, id)` and the `appId` in one constant. `kind` values you'll use: `Ad`, `Campaign`, `Device`, `DeviceGroup`, `PublicationInfo`.

## 3. HTTP conventions

- **Every call** carries `userId`, `access_token`, `alt=json` as query params.
- **POST/PUT bodies require** `content-type: application/json`. Omit it and the body silently fails to parse (you'll see errors like "id cannot be zero").
- The `x-origin` / `x-referer` / `x-requested-with` headers from browser captures are **CORS-only** — not needed server-to-server.
- HTTP verbs are per-endpoint (many "find" calls are `POST` or `PUT`, not `GET`); follow each endpoint's doc.

## 4. Pagination

- **Device / group queries** (`findDevicesByQuery`, `findGroupsByQuery`) are **cursor-based**, ~20/page. The response has `cursorWebSafeString`; pass it back as `&cursor=…`. Stop when the cursor stops changing.
- **Stats** take an **index window** in the path (`/{startIndex}/{endIndex}`, e.g. `0/500`). Page by advancing the window.

## 5. Updates & idempotency

- To change a schedule, **update the existing `PublicationInfo` by its `dbid`** — don't create a new one for the same ad/screen pair (the old one stays bound until a hard cache refresh on the screen).
- Adding the same ad to a campaign or re-saving an entity with its `dbid` is effectively an upsert; creating without a `dbid` allocates a new entity.

## 6. Error handling

- **`code:0` with nothing persisted** = you used the single-call inline publish. Use the **two-step** publish (create `PublicationInfo`, then the publication). See `publishing.md`.
- **Empty result for campaign stats** = wrong endpoint. Campaign rows match `publicationPublishable`, so use `findStatsByPublicationPublishableAndRangeDate`, not `findStatsByPublishable…`. See `stats.md`.
- **`500` / NullPointerException on M2M** = you pinned the `1-dot-` host. Use the unpinned base for `client_credentials`. See `authentication.md`.
- **`401` / auth rejected** = expired/!refreshed token, wrong `audience` (M2M), or wrong base URL.
- Parse the JSON envelope: errors come back as `{ "error": { "message": ... } }` — surface `error.message` and don't treat a 200-with-error-body as success.

## 7. Retries & resilience

- Retry idempotent reads on `5x`/network with backoff; be careful retrying writes (publish/create) — check first or rely on `dbid` upserts to stay idempotent.
- Cache the `id_token` (above) and reasonably cache slowly-changing reads (e.g. the screen list) in your app.
- Schedules apply on the screen's next sync; to apply immediately, `POST /publishers/v1/publisher` with the screen `dbid`.

## 8. Testing your integration

1. Smoke test: `TokenProvider.getToken()` succeeds, then one read (`findDevicesByQuery`) returns 200.
2. Build up per flow (create → publish → verify → stats), using a disposable test ad/campaign.
3. Keep credentials in env for tests too; never commit a `.env`.
