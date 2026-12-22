---
description: >-
  The ClashPerk API gives your own tools the Clash of Clans data ClashPerk
  collects: players, clans, wars, Clan War Leagues, Legend League days, rankings
  and linked accounts.
---

# Introduction

### Base URL

```
https://api.clashperk.com/v1
```

`/v1` is stable. `/v2` is unstable and can change without notice. We announce breaking changes to `/v1` in the [support server](https://discord.clashperk.com).

### Get access

Access is by approval. Ask in the [support server](https://discord.clashperk.com) and tell us:

* what you're building
* which data you need
* which Discord servers it's for

You get a passkey. Your access covers only the data and the Discord servers your project needs. Read the [API usage policy](api-usage-policy.md) before you start.

### Authenticate

Trade your passkey for an access token at `POST /auth/login`:

```bash
curl -X POST https://api.clashperk.com/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"passKey": "YOUR_PASSKEY"}'
```

```json
{
  "userId": "...",
  "roles": ["..."],
  "accessToken": "eyJhbGciOi..."
}
```

The token works for 2 hours. Send it with every request in the `Authorization` header. When a request answers `401`, log in again for a new token.

```bash
curl https://api.clashperk.com/v1/players/%232PP/battle-log \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Write player and clan tags with their `#`, encoded as `%23` in the path.

### Rate limits

You can send up to 100 requests every 10 seconds from one IP address. Go over it and that address is blocked for 10 seconds, with a `429` and the code `TOO_MANY_REQUESTS`.

Most `GET` responses are cached for a while, so asking again sooner returns the same data. Cache what you fetch on your side too.

### Errors

Errors come with an HTTP status and an error code:

```json
{
  "code": "INVALID_PASSKEY",
  "message": "Unauthorized",
  "statusCode": 401,
  "method": "POST",
  "path": "/v1/auth/login"
}
```

Decide from `statusCode` and `code`, never from the `message` text.

Some routes serve the ClashPerk dashboard. An API token gets `403` on them.

### Status

There is no uptime guarantee. See [status.clashperk.com](https://status.clashperk.com) for outages.

### Download the spec

The OpenAPI spec is at [api.clashperk.com/docs/json](https://api.clashperk.com/docs/json). Use it to generate a client in your language.
