# Publishing (quick-reference)

Condensed from the public wiki: **[Guía de integración para publishers](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers)** — fetch it for upload details, full payloads, and the destructive (unpublish/delete) cycle.

Assumes `BASE`, `Q`, `H` are set as in `authentication.md`.

## Create a campaign

```bash
curl -sS -X PUT "${BASE}/publishables/v1/createCampaign?${Q}" "${H[@]}" -d '{
  "name":        "Campaña Primavera 2026",
  "description": { "value": "Dos anuncios, cuatro semanas" },
  "images":      []
}'
```

The response carries the campaign `dbid`. (To update, send the same endpoint with the existing `dbid` plus the changed fields.)

> The Campaign entity has `startDate` / `endDate` fields, but they are **informational only**. The dates that actually drive the calendar live in `PublicationInfo` — see below and `publication-info.md`.

## Add an ad to the campaign

```bash
curl -sS -X PUT "${BASE}/publishables/v1/addItemToPublishableGroup?${Q}" "${H[@]}" -d '{
  "publishableGroup": { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" },
  "item":             { "kind": "Ad",       "appId": "s~papirodev", "id": "<adId>" }
}'
```

To remove an ad later (without deleting it): `PUT /publishables/v1/itemfrompublishablegroup` with the same body.

## List screens and groups

```bash
# screens (paginated by cursor, 20/page; pass &cursor=… for the next page; &query=foo filters by name)
curl -sS "${BASE}/publishers/v1/findDevicesByQuery?${Q}&query=" "${H[@]}"

# screen-groups — note the kind is DeviceGroup (not Group)
curl -sS "${BASE}/publishers/v1/findGroupsByQuery?${Q}&query=" "${H[@]}"

# screens inside a group
curl -sS -X PUT "${BASE}/publishers/v1/findObjectsByPublisherGroup?${Q}" "${H[@]}" -d '{
  "kind": "DeviceGroup", "appId": "s~papirodev", "id": "<groupId>"
}'
```

## Publish to a screen (or group) with a calendar — two steps

Publishing is **always two calls**. The single-call inline form fails silently (returns `code:0` but persists nothing).

### Step 1 — create the `PublicationInfo` (the calendar)

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublicationInfo?${Q}&overrideAdPublicationInfo=false" "${H[@]}" -d '{
  "publishable": { "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" },
  "publication": {
    "startDate":              "2026-05-14T00:00:00",
    "endDate":                "2026-05-21T23:59:59",
    "reproductionsPerPeriod": 1,
    "periodicity":            "HOURLY",
    "budget":                 0,
    "editorial":              ""
  },
  "calendars": [ /* Boolean[24][7] — 24 hours × 7 days; see notes */ ],
  "events": []
}'
```

- **Dates**: `YYYY-MM-DDTHH:mm:ss` in the **screen's local time**. A trailing `Z` is ignored. "8 a.m." → `08:00:00`, not the UTC equivalent.
- **`calendars`**: `Boolean[24][7]` — outer index = hour `0–23` local, inner index = day where `0=Sunday … 6=Saturday`. All-`true` = every hour, every day.
- **`periodicity`**: `EVERY_MINUTE`, `FIVE_MINUTES`, `TEN_MINUTES`, `FIFTEEN_MINUTES`, `HALF_HOUR`, `HOURLY`, `DAILY`, `WEEKLY`, `MONTHLY`.
- The response carries the new `PublicationInfo.dbid` — keep its `id` for step 2.

### Step 2 — create the publication

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublication?${Q}" "${H[@]}" -d '{
  "publishable":     { "kind": "Ad",             "appId": "s~papirodev", "id": "<adId>" },
  "publisher":       { "kind": "Device",         "appId": "s~papirodev", "id": "<deviceId>" },
  "publicationType": "ADVERTISING",
  "publicationInfo": { "kind": "PublicationInfo","appId": "s~papirodev", "id": "<publicationInfoId>" }
}'
```

- `publicationType`: `ADVERTISING` (paid slot, most common) or `EDITORIAL` (own / unpaid content).
- For a **group**, use `publisher.kind = "DeviceGroup"`. For a **campaign**, use `publishable.kind = "Campaign"` and the system fans out one publication per ad in it.

## Extend / shorten

The most common recurring change. **Update the existing `PublicationInfo` (by its `dbid`) — never create a new one** for the same ad/screen pair, or the old one stays attached until the screen does a hard cache refresh. Find it with `POST /publish/v1/findPublicationByParams`, then re-call step 1 with `publication.dbid` set and `overrideAdPublicationInfo=true`. Full details in the wiki §6.

## Unpublish / delete (destructive — confirm first)

Remove ad from campaign (§7.1), delete a publication (`POST /publish/v1/publication`, §7.2), delete a campaign (§7.3), delete an ad (§7.4). Each is reversible only by re-creating the entity. See the wiki §7.
