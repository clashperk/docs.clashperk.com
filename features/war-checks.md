---
description: >-
  Check war preferences before a Clan War, then see who still has war attacks,
  raid attacks or Clan Games points left with /remaining.
icon: list-check
---

# War Checks and Remaining Attacks

Two things to check in every war: who is ready before it starts, and who still has attacks left before it ends.

### Before the War

**War preference**

<mark style="color:blue;">**/members**</mark> <mark style="color:purple;">**clan:**</mark> `#CLAN_TAG` <mark style="color:purple;">**option:**</mark> `War Preferences`

Shows who is opted in and who is opted out, with how long ago they last switched. To get a message each time someone switches, set up the [War Preference Log](logs.md).

**Lineup**

Once the war is matched, <mark style="color:blue;">**/lineup**</mark> shows the lineup. In CWL, use <mark style="color:blue;">**/cwl lineup**</mark>.

**Clan Castle troops**

ClashPerk can't see war Clan Castles, because the game doesn't share them with bots. Check them in the game. To remind your clan to fill them, create a message for preparation day:

<mark style="color:blue;">**/reminders create**</mark> <mark style="color:purple;">**type:**</mark> `Clan Wars` <mark style="color:purple;">**duration:**</mark> `36h` <mark style="color:purple;">**clans:**</mark> `#CLAN_TAG` <mark style="color:purple;">**message:**</mark> `@Leaders fill the war Clan Castles` <mark style="color:purple;">**exclude\_participant\_list:**</mark> `Yes`

It goes out 36 hours before the war ends, which is halfway through preparation day.

***

### Who Still Has Attacks Left

<mark style="color:blue;">**/remaining**</mark> <mark style="color:purple;">**clan:**</mark> `#CLAN_TAG`

Lists the members of the clan's current war who still have attacks left. Once the war ends, it lists the attacks they missed. In CWL, it shows the attacks for the league.

**For one member**

<mark style="color:blue;">**/remaining**</mark> <mark style="color:purple;">**user:**</mark> `@user` <mark style="color:purple;">**type:**</mark> `War Attacks`

Use `user` for all of someone's linked accounts, or `player` for one account. Pick a `type` too, otherwise you get the clan's war.

| `type` | What it shows | Works with |
|--------|---------------|------------|
| `War Attacks` | War attacks left in every war they are in | `user`, `player`, `clan` |
| `Capital Raids` | Raid attacks left this raid weekend | `user`, `player` |
| `Clan Games` | Members who haven't reached the maximum points | `user`, `player` |
| `Legend Attacks` | Legend League attacks left today. Accounts with no battle yet today aren't listed | `user`, `player`, `clan` |

With `clan`, picking `Capital Raids` or `Clan Games` still shows the war. For a whole clan, use <mark style="color:blue;">**/capital raids**</mark> or <mark style="color:blue;">**/clan-games**</mark> instead.

**For an older war**

<mark style="color:blue;">**/remaining**</mark> <mark style="color:purple;">**clan:**</mark> `#CLAN_TAG` <mark style="color:purple;">**war\_id:**</mark> `WAR_ID`

Shows who missed attacks in that war. To find the ID of a regular war, run <mark style="color:blue;">**/warlog**</mark>. It's the number after the opponent's name, like `#12345`. The **Export War ID** button there gives you the last 300.

{% hint style="info" %}
The clan's war log must be public. With a private war log, ClashPerk can only show CWL attacks.
{% endhint %}

To ping the members who still have attacks left, set up [reminders](reminders.md).
