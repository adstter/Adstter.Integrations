# Performance stats (quick-reference)

Condensed from the public wiki: **[Reportes de desempeño de campañas](https://github.com/adstter/api_documentation/wiki/Reportes-de-desempeño-de-campañas)** — fetch it for aggregation recipes and the data model.

Assumes `BASE`, `Q`, `H` are set as in `authentication.md`. All three endpoints are `POST`, take the range and paging in the **path**, and the entity `dbid` in the **body**. Always send `content-type: application/json` (in `H`), or the body won't parse.

```
POST /stats/v1/<endpoint>/{startDate}/{endDate}/{startIndex}/{endIndex}
Body: { "kind": "...", "appId": "s~papirodev", "id": "<id>" }
```

- `{startDate}` / `{endDate}`: ISO instants, e.g. `2026-05-01T00:00:00.000Z` … `2026-05-31T23:59:59.999Z`.
- `{startIndex}` / `{endIndex}`: paging window, e.g. `0` … `500`.

## The three reports

| Question | Endpoint | Body `kind` |
|---|---|---|
| **What did this screen play?** | `findStatsByPublisherAndRangeDate` | `Device` (the screen) |
| **Where did this ad show?** | `findStatsByPublishableAndRangeDate` | `Ad` (the ad) |
| **How is the whole campaign doing?** ⭐ | `findStatsByPublicationPublishableAndRangeDate` | `Campaign` (the campaign) |

### Example — per-screen report

```bash
curl -sS -X POST "${BASE}/stats/v1/findStatsByPublisherAndRangeDate/2026-05-01T00:00:00.000Z/2026-05-31T23:59:59.999Z/0/500?${Q}" "${H[@]}" -d '{
  "kind": "Device", "appId": "s~papirodev", "id": "<deviceId>"
}'
```

### Example — per-campaign report ⭐

```bash
curl -sS -X POST "${BASE}/stats/v1/findStatsByPublicationPublishableAndRangeDate/2026-05-01T00:00:00.000Z/2026-05-31T23:59:59.999Z/0/500?${Q}" "${H[@]}" -d '{
  "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>"
}'
```

> **Key gotcha:** for "stats of a campaign" use **`findStatsByPublicationPublishable…`**, not `findStatsByPublishable…`. When you publish a campaign, each stat row has `publishable = Ad` (the ad that actually showed) and `publicationPublishable = Campaign` (the container). Using `findStatsByPublishable` with a Campaign id returns empty.

## REST v3 alternative

There's a simpler REST v3 endpoint for campaign reports — see [Retrieving stats from Adstter](https://github.com/adstter/api_documentation/wiki/Retrieving-stats-from-Adstter) and §4 of the reports page.

## Tips for integrators

- Page with `{startIndex}`/`{endIndex}`; a single window of `0/500` is a good default, increase for busy screens.
- Use a real entity id you own — an invalid/placeholder id makes these endpoints load a missing entity and error.
- For real-time stats there's a webhook; see the reports page §"Webhook para Stats en tiempo real".
