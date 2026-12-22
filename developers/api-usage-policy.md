---
description: The rules for everyone who uses the ClashPerk API.
---

# API Usage Policy

By using the API you agree to these rules, the [Terms of Service](https://clashperk.com/terms) and the [Privacy Policy](https://clashperk.com/privacy).

### Access

* Access is by approval. Ask in the [support server](https://discord.clashperk.com) and tell us what you're building, which data you need and for which Discord servers.
* We don't give access for data you can get from the official Clash of Clans API. Use that API directly at [developer.clashofclans.com](https://developer.clashofclans.com).
* Your access covers only the data and the Discord servers your project needs. Ask again if your project grows.
* One account per person or project. Don't share your passkey with another project.

### Keys and tokens

* Keep your passkey and access tokens secret. Never put them in a public repository, a website's code, a mobile app or a Discord message.
* Call the API from your own server, not from a browser or an app that users can open up.
* If a passkey or token leaks, tell us right away in the support server and we'll replace it.

### Rate limits and caching

* Up to 100 requests every 10 seconds per IP address. Go over it and that address is blocked for 10 seconds.
* Cache what you fetch, and don't ask for the same data again before it can change.
* Wait before retrying a failed request, and wait longer after each failure. Never retry in a tight loop.
* Don't spread requests across IP addresses or accounts to get around the limit.

### Credit

* Credit ClashPerk with a link to [clashperk.com](https://clashperk.com) wherever you show our data.
* Don't suggest that ClashPerk made, approved or supports your project unless we said so.

### Supercell and Discord terms

* Follow Supercell's [Fan Content Policy](https://supercell.com/en/fan-content-policy/) and show this notice where you show Clash of Clans data: "This material is unofficial and is not endorsed by Supercell."
* If your project runs on Discord, follow Discord's [Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service) and [Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy).

### Linked accounts are personal data

Linked accounts connect a Discord user to their Clash of Clans accounts.

* Use them only for the feature you were given access for.
* Keep them only as long as that feature needs them.
* Delete them when the user asks, and when your project stops.
* Never publish them, sell them or share them with anyone else.

### Not allowed

* Selling, renting or reselling API access or our data.
* Copying our data in bulk to build your own database, a mirror or the same service.
* Using the data to track, harass, expose or target players.
* Linking accounts or changing anything for a user without their permission.
* Pretending to be ClashPerk, another user or another project.
* Getting around rate limits or permissions.
* Testing our security without written permission. If you find a problem, tell us privately in the support server.

### Changes and support

* `/v1` is stable. `/v2` is unstable and can change without notice.
* We announce breaking changes to `/v1` and changes to these rules in the support server.
* There is no uptime guarantee. See [status.clashperk.com](https://status.clashperk.com) for outages.

### Enforcement

We can limit, suspend or revoke access if these rules are broken. Where we can, we'll tell you first.
