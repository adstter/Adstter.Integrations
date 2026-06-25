# PublicationInfo: defaults & per-ad override (quick-reference)

Condensed from the public wiki: **[PublicationInfo: defaults, herencia y override por anuncio](https://github.com/adstter/api_documentation/wiki/PublicationInfo-y-override-por-anuncio)** — fetch it for the full explanation.

`PublicationInfo` is the entity that holds **the calendar and reproduction rules** of a publication: start/end dates, the hours/days grid, frequency, budget, type. It's the *time logic* that joins content (Ad/Campaign) to a screen (Device/DeviceGroup).

## The three levels where a `PublicationInfo` lives

| Level | Where | Controls |
|---|---|---|
| **1. Publishable default** | `Ad.defaultPublication` / `Campaign.defaultPublication` | The "factory" calendar of the ad/campaign — the template reused when nothing else is specified. Updated automatically when you save a `PublicationInfo` with `overrideAdPublicationInfo=true`. |
| **2. Publication** | the `info` of the Publication (publishable ↔ publisher) | The calendar that ad/campaign runs with **on that screen**. This is what you normally edit to extend/shorten. |
| **3. Campaign item (per-ad override)** | `PublishableGroupItem.publicationInfo` | The calendar of **one ad inside a campaign**, different from the rest. Set via `PUT publishables/v1/publishablegroupitem`. |

## How the server resolves which one plays

When a campaign plays on a screen: each ad **defaults to the campaign's publication `PublicationInfo` (level 2)**. If that ad's `PublishableGroupItem` has its own `publicationInfo` (level 3), **that wins** — with `startDate`/`endDate` inherited from the campaign when they're `null` (partial override). Other fields (calendar grid, `reproductionsPerPeriod`, `budget`) do **not** inherit.

## Give one ad its own schedule inside a campaign — 3 steps

### Step 1 — read the current campaign item

You need the exact `key`, `inclusionDate` and `position` so you don't lose them.

```bash
curl -sS -X PUT "${BASE}/publishables/v1/findPublishableGroupItems?${Q}" "${H[@]}" -d '{
  "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>"
}'
```

Find the item whose `item.id` is your ad. Its `key` looks like `Campaign_<campaignId>_Ad_<adId>`.

### Step 2 — create the ad's own `PublicationInfo`

Same endpoint as a normal calendar, but **`overrideAdPublicationInfo=false`** (don't touch the ad's global default — this calendar is exclusive to this item):

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublicationInfo?${Q}&overrideAdPublicationInfo=false" "${H[@]}" -d '{
  "publishable": { "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" },
  "publication": {
    "startDate":              null,
    "endDate":                "2026-04-20T23:59:59",
    "reproductionsPerPeriod": 1,
    "periodicity":            "HOURLY"
  },
  "calendars": [ /* Boolean[24][7] — only the hours you want true */ ],
  "events": []
}'
```

`startDate: null` → this ad inherits the campaign's start date; `endDate` is overridden. Keep the new `PublicationInfo.dbid.id`.

### Step 3 — attach it to the campaign item

Resend the **whole** item (the `key`/`inclusionDate`/`position` from step 1) plus the new `publicationInfo`:

```bash
curl -sS -X PUT "${BASE}/publishables/v1/publishablegroupitem?${Q}" "${H[@]}" -d '{
  "key":              "Campaign_<campaignId>_Ad_<adId>",
  "publishableGroup": { "kind": "Campaign",        "appId": "s~papirodev", "id": "<campaignId>" },
  "item":             { "kind": "Ad",              "appId": "s~papirodev", "id": "<adId>" },
  "inclusionDate":    "<keep the existing value>",
  "position":         0,
  "publicationInfo":  { "kind": "PublicationInfo", "appId": "s~papirodev", "id": "<publicationInfoId>" }
}'
```

To undo: resend the item with `publicationInfo` set to `null` — the ad goes back to the campaign's calendar.

## Gotchas

- `publishablegroupitem` **replaces the whole item** (no merge) and does **not** validate the `publicationInfo` key — create the `PublicationInfo` first, and preserve `key`/`inclusionDate`/`position`.
- Only `startDate`/`endDate` inherit from the campaign; everything else you leave empty stays empty for that ad.
- `overrideAdPublicationInfo` (level-1 default) is a **different** thing from the per-item override (level-3). For a per-ad-in-campaign schedule, use `false`.
- Effects apply on the screen's next sync; force a sync with `POST /publishers/v1/publisher` (body = the screen `dbid`) to apply immediately.
