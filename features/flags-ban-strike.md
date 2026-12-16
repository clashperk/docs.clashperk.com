---
description: >-
  A flag serves as a warning for breaking rules, alerting users to potential
  consequences like bans or strikes. It is a mechanism to maintain order and
  uphold community standards.
icon: flag
---

# Flags (Ban/Strike)

## Ban

When a player receives a banned flag, it usually means they have violated the community guidelines to such an extent that they are no longer allowed in the clan or family. This could be due to severe misconduct, cheating, harassment, or other serious offenses.

<mark style="color:blue;">**/flag create**</mark> `[BAN]` `[PLAYER]` `[...REASON]`

### Getting Alerts

When a banned player joins your clan or family, the bot can notify you in the Flag Alert Log.

<mark style="color:blue;">**/setup server-logs**</mark> `[Flag Alert Log]`

You can also set it up at the top of **Flags** on the [web dashboard](https://app.clashperk.com/flags), with a role to ping, or the leader and co-leader roles of the clan the player joined.

***

## Strike

A strike is a soft warning — a milder penalty than a ban. It serves as a notification to the user that their behavior has been noted and is not acceptable according to the clan's rules. Strikes are often used for minor infractions or as a first step in a progressive disciplinary system.

<mark style="color:blue;">**/flag create**</mark> `[STRIKE]` `[PLAYER]` `[...REASON]` `[EXPIRY_DAYS]`

***

### Other options

These options work on any flag type (`/flag create`):

* **flag\_expiry\_days** - Number of days after which the flag automatically expires. Applies to both bans and strikes (most useful for strikes).
* **flag\_impact** - How many points the flag counts as, from 1 to 100. A player's points add up across their strikes.
* **dm\_user** - Whether to DM the player when the flag is added.

***

## List, Edit and Remove Flags

<mark style="color:blue;">**/flag list**</mark> `[FLAG_TYPE]` `[PLAYER?]` `[CLANS?]`

`/flag list` shows each flag with its ID (like `A1B2C`) and its points, and each player's total points. The dashboard shows the same IDs.

<mark style="color:blue;">**/flag edit**</mark> `[FLAG_TYPE]` `[PLAYER]` `[FLAG_REF]` `[REASON?]` `[FLAG_IMPACT?]` `[FLAG_EXPIRY_DAYS?]`

Changes an active flag. Pick the player, then the flag from the list or type its ID. Change any of these:

* **reason** - the new reason.
* **flag\_impact** - the new number of points.
* **flag\_expiry\_days** - days from today until the flag expires. Use `0` for a flag that never expires.

Options you leave out stay as they were. An auto strike keeps the war, raid weekend or Clan Games it came from, so its rule won't add it again.

<mark style="color:blue;">**/flag delete**</mark> `[FLAG_TYPE]` `[PLAYER]` `[FLAG_REF]`

Removes a flag. Pick it from the list or type its ID, or pick **All Flags** to remove every flag of that type on the player.

Only active flags can be edited or removed. Expired flags drop off on their own.

***

## On the Dashboard

Open **Flags** on the [web dashboard](https://app.clashperk.com/flags) to see every active ban and strike on your server, with each flag's ID. Add flags, or use a flag's menu to edit its reason, points and expiry, or to remove it. Strikes are grouped by player, with their total points. The top of the page holds the Flag Alert Log and the New Flags Log.

***

## New Flags Log

The New Flags Log posts every new ban or strike in a channel and mentions the player's linked Discord account, so they get a ping. It covers flags from `/flag create`, from the dashboard and from [auto strikes](#auto-strikes). Players without a linked account are listed by name.

Flags added together share one message: one `/flag create` with several players, one save on the dashboard, or every strike a rule adds after one war or raid weekend.

Set it up under **New flags** on **Server logs** or at the top of **Flags** on the [web dashboard](https://app.clashperk.com/flags). It's set up on the dashboard only.

### Ping a Role at Strike Points

The New Flags Log can also ping a role when a player's strikes add up to a number of points, for example a "3 strikes" rule. When you set it up, pick a role under **Ping a role at strike points** and enter the points.

* The role is pinged in the same message as the strike that got the player there, with each player's new total.
* A player is pinged once, when they reach the number. Later strikes don't ping again. If their strikes expire or are removed and they reach it again, it pings again.
* Only active strikes count, with their points (`flag_impact`). Bans don't count.
* It works for strikes from `/flag create`, the dashboard and auto strikes.

***

## Auto Strikes

Auto strikes add strikes or bans for you when a war, raid weekend or Clan Games ends. Open **Flags** on the [web dashboard](https://app.clashperk.com/flags), go to **Auto strikes** and click **New rule**, or start from one of the common rules.

| Check | When | Who gets flagged |
| --- | --- | --- |
| **War attacks** | When a war ends | Members in the war who missed at least the number of attacks you pick (1 or 2) |
| **CWL attacks** | When each CWL round ends | Members in the round who didn't attack |
| **Raid attacks** | Within 2 hours after a raid weekend ends | Clan members with fewer raid attacks than the number you pick. Members who didn't raid count as 0 |
| **Clan Games** | 2 hours after Clan Games end | Clan members with fewer points than the number you pick, counting only points earned in that clan |

Each rule also picks:

* **Clans** - all of your server's clans, or some of them.
* **Strike or ban**, and for strikes, how many **points** each one is worth.
* **Per missed attack** (war strikes) - missing both attacks counts twice.
* **Expires after** - days until the flag expires. Leave it empty for flags that never expire.
* **Reason** - saved on each flag. The flag also records which war, raid weekend or Clan Games it came from.
* **DM the player** - players with a linked account get a direct message.
* **Never strike** - players this rule leaves out.

Turn a rule off with its switch to pause it, or use its menu to edit or delete it. Deleting a rule keeps the flags it already added.

### Good to know

* A rule starts with the next event. Turning a rule on, or back on, never adds flags for wars or raids that already ended.
* Each event counts once. A rule never flags a player twice for the same war, raid weekend or Clan Games.
* Two rules can't overlap: a rule can't check the same thing, add the same flag type and cover the same clan as another. Edit the existing rule instead.
* A server can have up to 10 rules. Auto strikes count toward the server's active flags, like any other flag. Once the server reaches its flag limit, rules stop adding flags.
* Raids and Clan Games are checked against the clan's members when they end, so a player who joined late is checked too. Add them to **Never strike** if that's not fair.
* A raid weekend where nobody in the clan raided is skipped.
* Auto strikes show where they came from, such as "Auto: Missed 2 war attacks against Iron Wolves", in `/flag list` and on the dashboard.

