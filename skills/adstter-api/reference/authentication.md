# Authentication (quick-reference)

Condensed from the public wiki: **[Autenticación](https://github.com/adstter/api_documentation/wiki/Autenticación)** — fetch it for the full version and the Machine-to-Machine variant.

External integrators authenticate with an **Auth0 `id_token`**, obtained by exchanging a long-lived refresh token. Adstter issues you a service-account package (open a ticket):

| Field | Description |
|---|---|
| `AUTH0_DOMAIN` | `adstter.auth0.com` (same for everyone) |
| `CLIENT_ID` | Your Auth0 application client id |
| `CLIENT_SECRET` | Your Auth0 application client secret — **treat as a password** |
| `REFRESH_TOKEN` | Long-lived refresh token for your service account — **treat as a password** |
| `USER_ID` | Your Adstter account id — sent as the `userId` query param on every call |

Store these in your secret manager / environment. Never commit them.

## Base URL

```
https://front-end-dot-papirodev.appspot.com/_ah/api
```

> The `1-dot-` prefixed host (`https://1-dot-front-end-dot-papirodev.appspot.com/_ah/api`) is used for the refresh-token flow in some examples, but it pins an older version that **does not** resolve Machine-to-Machine tokens. For the `client_credentials` (M2M) flow, use the unpinned host above. See the wiki for details.

## Exchange the refresh token for an id_token

```bash
ID_TOKEN=$(curl -sS -X POST "https://adstter.auth0.com/oauth/token" \
  -H 'content-type: application/json' \
  -d '{
    "grant_type":    "refresh_token",
    "client_id":     "'"${CLIENT_ID}"'",
    "client_secret": "'"${CLIENT_SECRET}"'",
    "refresh_token": "'"${REFRESH_TOKEN}"'"
  }' | python3 -c 'import sys,json; print(json.load(sys.stdin)["id_token"])')
```

The `refresh_token` grant returns an **`id_token`** and takes **no** `audience` parameter.

> **Server-to-server without a user?** There's a Machine-to-Machine variant (`grant_type: client_credentials`) that **requires an `audience`** and uses the resulting `access_token`. See [Autenticación Machine-to-Machine](https://github.com/adstter/api_documentation/wiki/Autenticación#autenticación-machine-to-machine-client_credentials).

## Anatomy of every call

```bash
BASE="https://front-end-dot-papirodev.appspot.com/_ah/api"
Q="userId=${USER_ID}&access_token=${ID_TOKEN}&alt=json"
H=(-H 'content-type: application/json' -H 'accept: */*')

# example: who am I / list my screens
curl -sS "${BASE}/publishers/v1/findDevicesByQuery?${Q}&query=" "${H[@]}"
```

- `access_token` carries the `id_token`.
- `userId` is your account id (`USER_ID`).
- `alt=json` requests JSON.
- The `x-origin` / `x-referer` / `x-requested-with` headers seen in browser captures are **CORS-only** and not required server-to-server.
