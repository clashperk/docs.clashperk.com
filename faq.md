---
description: >-
  How ClashPerk tracks last seen, activity, donations and Clan Games, why logs
  lag a little, when clan verification is needed and if your API token is safe.
icon: circle-info
---

# ClashPerk FAQ

## Is ClashPerk Legal / Fair Play?

Yes, we always support Fair Play. ClashPerk collects all data directly from the official Supercell API.

## Why is the bot not working on my server?

Make sure that ClashPerk has all the required permissions in your Discord. Run the <mark style="color:blue;">**/debug**</mark> command to check missing permissions and other issues.

## What is clan verification?

When you link a clan with <mark style="color:blue;">**/setup clan**</mark>, ClashPerk sometimes checks that you're a leader or co-leader of it, so nobody tracks clans they don't run. It asks only when:

* the clan is already linked in more than 10 other servers, or
* your server has reached its clan limit: 5 clans for servers under 50 members, 20 under 100, otherwise 100.

Subscribed servers and clans that are already verified skip the check. To pass it, verify a leader or co-leader account with <mark style="color:blue;">**/verify**</mark> (see [Link account](overview/link-account.md)), then run the command again.

## What does a Clash of Clans player tag look like?

It starts with `#` and uses only the characters `0 2 8 9 P Y L Q G R J C U V`. There's no letter O: it's always the number zero. Clan tags use the same characters. [Link account](overview/link-account.md) shows how to link yours.

## How do I change my war preference?

In the game, open your profile and tap the war preference toggle to switch between **In** and **Out**. ClashPerk can post every change to a channel with the war preference log (see [Clan, War and Capital Logs](features/logs.md)).

## Why does /members show --- instead of a time for war preference?

The **War Preference** view of <mark style="color:blue;">**/members**</mark> shows how long ago each member switched to **In** or **Out**. ClashPerk only knows that time when it saw the switch happen, and it looks back 90 days.

`---` means ClashPerk hasn't seen that member switch to their current preference in the last 90 days. They may have set it longer ago, or before ClashPerk started tracking them or the clan. It isn't a bug. The time shows up after their next switch.

## How does last seen work?

Due to API limitations, the bot can't directly see who is online or recently active. Instead, we estimate a player's last-seen time based on the following activities. These give us a rough idea of when someone was last active in the clan.

* [x] Player name changed
* [x] Troops donated
* [x] Trophies gained in Legend League
* [x] Builder Base trophies gained
* [x] Switch clans (leave the current clan and join another)
* [x] Multiplayer attacks won
* [x] War preference changed
* [x] Clan capital gold contributed or looted
* [x] Clan games points scored
* [x] Obstacle removed
* [x] Resources (gold/elixir/dark) looted
* [x] Super Troops boosted
* [x] Goblin stars earned
* [x] Attacked in war (CWL/Regular/Friendly)
* [x] Artilleries, Monolith, Walls, Builder huts, Inferno towers, Mortars, Xbows, Spell towers, and Scattershots destroyed

## What is activity score?

Whenever the bot captures an activity (mentioned above), the player gets a +1 score. This score reflects the total number of activities the bot has seen for that player, helping us determine who the most active or inactive members are.

## How is the donation list calculated?

<mark style="color:blue;">**/donations**</mark> shows each current member's troops donated and received **in that clan** for the selected league season. Seasons last 28 days and end on a Monday at 05:00 UTC.

* **Starts from the in-game count.** The game's own donation counter is the baseline, so for the current season the list never shows less than what you see in-game.
* **Survives leaving and rejoining.** The game resets a player's donations when they leave a clan. ClashPerk keeps the running total, so donations made before they left still count when they come back.
* **Per clan.** Donations made in a different clan are not added.
* **Past seasons and custom dates.** Pick an older season with `season`, or use `start_date` and `end_date` for any date range. Both only include what ClashPerk recorded while it was tracking the clan.

## How does the clan games scoreboard work?

Clan Games points can't be directly pulled from the API. Instead, we track the **Games Champion** achievement. At the start of Clan Games, we capture each player's progress and then compare it every 10-15 minutes. The difference shows how many points they've earned during the event, and this updates the scoreboard.

## Why is Gold/Elixir looted 0 for some players?

Once a player hits 2 billion in looted Gold or Elixir, the API stops increasing the count. This is an API limitation that affects players who reach this cap.

## Is my API token safe to share?

Yes, your API token cannot be used to steal your account or gain access to any account-related data. It only verifies your identity with third-party services. The token resets periodically and becomes invalid after each use.

## How does ClashPerk track game data?

ClashPerk tracks game data using the official Clash of Clans API, which does not provide real-time events. The only way to observe changes is by polling the API at safe intervals.

Polling simply means checking the API from time to time to see what the current data looks like, instead of being notified instantly when something changes.

### Why this can’t be real-time

* The official API has rate limits and no push/webhook system, so continuous tracking isn’t possible.
* ClashPerk tracks a large number of clans and players, and completing a full polling cycle takes time.
* Some in-game updates take time to appear in the API itself.

### Examples

* Trophy changes: A player gains trophies from an attack and loses them in a defense before the next poll. Only the final value is visible, so the intermediate change isn’t recorded.
* War attacks: A war attack happens shortly after a poll and only appears on the next API check, making it seem delayed.
* Clan join/leave: A player leaves a clan and rejoins before the next poll. Since the state briefly changed and reverted, ClashPerk may never observe the leave.

These limitations apply to almost all tracked data. ClashPerk records snapshots based on what the API exposes, so short delays or missed short-lived changes are unavoidable.
