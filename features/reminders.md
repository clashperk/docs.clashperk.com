---
description: >-
  Ping Clash of Clans members on Discord who still have war attacks, raid
  attacks or Clan Games points left before time runs out.
icon: bell
---

# War, Raid and Clan Games Reminders

Reminders automatically notify members in a Discord channel when there is limited time left in an event. You can set up multiple reminders per event type, each at a different time threshold.

Supported event types:

* **Clan Wars** — ping members who haven't used all attacks before war ends. Covers regular wars, friendly wars and CWL
* **Capital Raids** — ping members who haven't used all raid attacks before the weekend closes
* **Clan Games** — ping members who haven't reached a points threshold before clan games ends

***

### Create a Reminder

<mark style="color:blue;">**/reminders create**</mark> <mark style="color:purple;">**type:**</mark> `Clan Wars` <mark style="color:purple;">**duration:**</mark> `6h` <mark style="color:purple;">**clans:**</mark> `#CLAN_TAG` <mark style="color:purple;">**message:**</mark> `Attack now!` <mark style="color:purple;">**channel:**</mark> `#channel`

| Option | Description |
|--------|-------------|
| `type` *(required)* | `Clan Wars`, `Capital Raids`, or `Clan Games` |
| `duration` *(required)* | Time remaining when the ping fires — e.g. `1h`, `6h`, `12h`, `1d`. Minimum 15 minutes. Maximum depends on type: **Clan Wars** `48h` (and must be a multiple of 15 minutes), **Capital Raids** `3d`, **Clan Games** `6d`. |
| `clans` *(required)* | Clan tags or aliases to target |
| `message` *(required)* | Custom message included in the reminder notification |
| `channel` | Channel to post the reminder in (defaults to current channel) |
| `exclude_participant_list` | *(Clan Wars only)* Send only the message without listing missing attackers |

{% hint style="info" %}
You can create multiple reminders for the same event at different durations (e.g. 12h and 2h remaining).

**Special durations for Clan Wars:**
* `48h` — fires when the war starts (preparation day begins)
* `24h` — fires when the battle day starts
* `0h` — fires exactly when the war ends

At `0h`, `24h`, and `48h` the participant list is hidden automatically — only your custom message is sent.
{% endhint %}

***

### Choose the Wars and Members

After you run the command for `Clan Wars`, a menu lets you narrow the reminder down before you save it:

* **War types:** Normal, Friendly and CWL. All three are on by default. In CWL, the reminder goes out for every round your clan plays.
* **Attacks remaining:** only members with 1 or 2 attacks left, or skip the reminder once your clan reaches 100% destruction.
* **Message only:** send your message without listing or pinging anyone.
* **Town Halls and clan roles:** only the members you pick.

***

### Who Gets Pinged

ClashPerk pings the Discord user [linked](../overview/link-account.md) to each account on the list. Accounts without a link are still listed by name, but nobody is pinged for them.

**Mentions in your message**

| You write | What happens |
|-----------|--------------|
| `@user` | Pings them. With [ping exclusion](#ping-exclusion-optin-optout) on for that event, only if they are on the reminder's list and not excluded |
| `@role` | Pings the role only in **Clan Wars** reminders that don't list members: **Message only**, `exclude_participant_list`, or the `0h`, `24h` and `48h` durations. In every other reminder the role is shown, but nobody is pinged |
| `@everyone` and `@here` | Never ping |

***

### List Reminders

<mark style="color:blue;">**/reminders list**</mark> <mark style="color:purple;">**type:**</mark> `Clan Wars`

Shows all configured reminders for the selected type. Use this to find the **Reminder ID** needed for editing or deleting.

***

### Edit a Reminder

<mark style="color:blue;">**/reminders edit**</mark> <mark style="color:purple;">**type:**</mark> `Clan Wars` <mark style="color:purple;">**id:**</mark> `REMINDER_ID` <mark style="color:purple;">**duration:**</mark> `3h`

Use `/reminders list` to get the reminder ID.

***

### Delete a Reminder

<mark style="color:blue;">**/reminders delete**</mark> <mark style="color:purple;">**type:**</mark> `Clan Wars` <mark style="color:purple;">**id:**</mark> `REMINDER_ID`

***

### Send an Instant Reminder

<mark style="color:blue;">**/reminders now**</mark> <mark style="color:purple;">**type:**</mark> `Clan Wars` <mark style="color:purple;">**clans:**</mark> `#CLAN_TAG` <mark style="color:purple;">**message:**</mark> `Last call!`

Sends a one-off reminder immediately without waiting for a scheduled trigger. The `message` option is required. Useful for manually pinging before an important deadline.

***

### Ping Exclusion (OptIn / OptOut)

<mark style="color:blue;">**/reminders config**</mark>

Controls which members receive reminder pings. You can assign a role per event type and choose between two modes:

* **OptIn** — only members with the assigned role are pinged
* **OptOut** — all members are pinged *except* those with the assigned role

**Set it up**

1. Create a Discord role, like `War Pings`, and give it to the right members.
2. Run <mark style="color:blue;">**/reminders config**</mark> and pick the role for Clan Wars, Capital Raids or Clan Games.
3. Use the button to switch between OptIn and OptOut, then press **Done**.

* An event without a role pings everyone as usual.
* The role decides who gets pinged, not who is listed. Members you leave out still show in the reminder by name.
* ClashPerk follows the role as members get it or lose it, so you only set this up once.
* Clan Wars reminders that don't list members skip these rules.

To turn it off for every event, use the `reminder_ping_exclusion` option of the same command.
