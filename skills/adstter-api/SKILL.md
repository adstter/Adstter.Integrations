---
name: adstter-api
description: Integrate with the Adstter Digital Signage API. Use when the user wants to operate Adstter from their own tools or scripts — authenticate with an Adstter service account, upload art (image/video/audio), create or update ads and campaigns, publish content to screens or screen-groups with a schedule/calendar, give a single ad its own schedule inside a campaign, extend/shorten/unpublish a publication, or pull performance/reproduction stats. Triggers on "Adstter API", "publish a campaign", "publish to a screen/pantalla", "Adstter stats", "create an ad in Adstter", "publicationInfo", "integrate with Adstter". Source of truth is the public api_documentation wiki.
allowed-tools: Read, Bash, WebFetch
---

# Adstter API integration

This skill helps a developer integrate an external system with **Adstter Digital Signage** through its public API. The **single source of truth** is the public documentation wiki:

> https://github.com/adstter/api_documentation/wiki

The `reference/` files bundled with this skill are **condensed, public quick-references**. When the user needs current specifics, an exact payload, or an endpoint not covered here, **fetch the relevant wiki page** (`WebFetch`) rather than guessing.

## Ground rules

- **Public information only.** Everything here comes from the public wiki/Swagger. Never invent undocumented endpoints or behavior.
- **Never hardcode credentials.** The user holds a service-account package (`CLIENT_ID`, `CLIENT_SECRET`, `REFRESH_TOKEN`, `USER_ID`). Read them from the user's environment or secret manager at runtime; never write them into files or commit them.
- **Confirm before destructive calls.** Unpublishing and deleting (ads, campaigns, publications) are reversible only by re-creating the entity — confirm with the user first.
- **Schedules use the screen's local time.** Date strings are `YYYY-MM-DDTHH:mm:ss` in the screen's local timezone; a trailing `Z` is ignored by the backend. Don't convert to UTC.

## The big picture

Adstter has two sides of every publication:

- **Publishables** — content you create: an **Ad** (one piece) or a **Campaign** (a group of ads).
- **Publishers** — where it shows: a **Device** (one screen) or a **DeviceGroup** (a group of screens).

A **Publication** ties a publishable to a publisher, and a **`PublicationInfo`** holds the *schedule/calendar* of that publication (start/end dates, hours/days grid, frequency, budget).

## Typical integration flow

Walk these in order; each links to the authoritative wiki page.

1. **Authenticate** → `reference/authentication.md` · [wiki: Autenticación](https://github.com/adstter/api_documentation/wiki/Autenticación)
   Exchange the long-lived refresh token for an Auth0 `id_token`; send it as `access_token` on every call along with `userId`.
2. **Upload art** (image/video/audio) → [wiki: Guía publishers §1](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers#1-subir-un-arte-imagen-video-o-audio)
3. **Create an ad** from the uploaded art → [wiki §2](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers#2-crear-un-anuncio)
4. **Create a campaign and add ads** → `reference/publishing.md` · [wiki §3](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers#3-crear-una-campaña-y-agregarle-anuncios)
5. **List screens / groups** → [wiki §4](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers#4-listar-pantallas-y-grupos-de-pantallas)
6. **Publish with a calendar** (two-step: create `PublicationInfo`, then the publication) → `reference/publishing.md` · [wiki §5](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers#5-publicar-en-una-pantalla-o-grupo-con-un-calendario)
7. **Give one ad its own schedule inside a campaign** → `reference/publication-info.md` · [wiki: PublicationInfo override](https://github.com/adstter/api_documentation/wiki/PublicationInfo-y-override-por-anuncio)
8. **Extend / shorten / unpublish / delete** → [wiki §6–§7](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers#6-extender-o-acortar-una-publicación)
9. **Performance reports / stats** → `reference/stats.md` · [wiki: Reportes de desempeño](https://github.com/adstter/api_documentation/wiki/Reportes-de-desempeño-de-campañas)

## How to make a call

Every call follows the same shape (mirror the wiki's shell convention so snippets are copy-paste compatible):

```bash
BASE="https://front-end-dot-papirodev.appspot.com/_ah/api"   # base del API (ver wiki Autenticación)
Q="userId=${USER_ID}&access_token=${ID_TOKEN}&alt=json"      # query params en cada llamada
H=(-H 'content-type: application/json' -H 'accept: */*')     # headers
```

Then e.g. list screens:

```bash
curl -sS "${BASE}/publishers/v1/findDevicesByQuery?${Q}&query=" "${H[@]}"
```

See `reference/authentication.md` for how to obtain `ID_TOKEN`.

## Reference files

- `reference/authentication.md` — get an `id_token`, the base URL, the per-call anatomy.
- `reference/publishing.md` — create campaign, add ads, publish to a screen/group with a calendar.
- `reference/publication-info.md` — how `PublicationInfo` works (defaults vs override) and how to give one ad its own schedule inside a campaign.
- `reference/stats.md` — performance reports per screen, per ad, per campaign.

When a reference file and the live wiki disagree, **the wiki wins** — and tell the user so the reference can be refreshed.
