---
icon: diagram-nested
description: >-
  Give Discord roles automatically from each member's Clash of Clans clan role,
  Town Hall, Builder Hall and league. ClashPerk keeps them up to date.
---

# Auto Roles for Clan Role, Town Hall and League

ClashPerk auto roles give members Discord roles from their linked Clash of Clans accounts: their clan role, Town Hall, Builder Hall, league and more. Roles update on their own as members get promoted, upgrade or leave. Members need [linked accounts](../overview/link-account.md) for auto roles to find them.

### Clan Roles

Roles will be given based on the in-game clan role. `/autorole clan-roles` is a single command with a named option for each role:

<mark style="color:blue;">**/autorole clan-roles**</mark> <mark style="color:purple;">**clans:**</mark> [`#CLAN_TAG`](#user-content-fn-1)[^1] <mark style="color:purple;">**leader\_role:**</mark> `@role` <mark style="color:purple;">**co\_leader\_role:**</mark> `@role` <mark style="color:purple;">**elder\_role:**</mark> `@role` <mark style="color:purple;">**member\_role:**</mark> `@role` <mark style="color:purple;">**everyone\_role:**</mark> `@role` <mark style="color:purple;">**only\_verified:**</mark> [`True/False`](#user-content-fn-2)[^2]

**Several clans**

* Roles are saved for each clan. Pick several clans in one command to give them the same roles, or run the command once per clan to give each its own.
* Options you leave out keep the role they already had.
* `everyone_role` goes to every member of the clan, on top of their Leader, Co-Leader, Elder or Member role.

**Several linked accounts**

* In one clan, only the highest role counts. Someone with a Co-Leader and a Member account there gets the Co-Leader role, not both.
* In different clans, each clan gives its own role. An Elder account in one clan and a Leader account in another give both roles.
* If you didn't set a role for their highest rank, the next rank they hold in that clan is used. With none set, they get only `everyone_role`.

***

### Town Hall Roles

Roles will be given based on Town Hall levels. There's one option per level, from `th_1` to `th_19`. Set only the levels you want.

<mark style="color:blue;">**/autorole town-hall**</mark> <mark style="color:purple;">**th\_17:**</mark> `@TH17` <mark style="color:purple;">**th\_18:**</mark> `@TH18` <mark style="color:purple;">**th\_19:**</mark> `@TH19` <mark style="color:purple;">**allow\_non\_family\_accounts:**</mark> `True/False`

**Several linked accounts:** a member gets the Town Hall role of every linked account, not only the highest. With a TH18 and a TH16 account, they get both roles. To show a single Town Hall, leave these roles out and put it in the [nickname](nickname.md) instead.

**Members outside your clans:** a member needs at least one linked account in your clans. Once they have one, all their linked accounts count, including the ones in other clans. Set <mark style="color:purple;">**allow\_non\_family\_accounts**</mark> to `True` to also give roles to members with no account in your clans. Builder Hall roles work the same way.

***

### Builder Hall Roles

Roles will be given based on Builder Hall levels (BH1–BH10).

<mark style="color:blue;">**/autorole builder-hall**</mark> <mark style="color:purple;">**bh\_9:**</mark> `@BH9` <mark style="color:purple;">**bh\_10:**</mark> `@BH10`

***

### League Roles

Roles will be given based on the player's Home Village league (Unranked, Skeleton, Barbarian, Archer, Wizard, Valkyrie, Witch, Golem, P.E.K.K.A, Titan, Dragon, Electro, Legend 3, Legend 2, Legend), with optional roles for Legend trophy ranges.

<mark style="color:blue;">**/autorole leagues**</mark> `[ELECTRO_ROLE]` `[LEGEND_ROLE]` `[5500_5749_ROLE]` `[MORE...]`

***

### Builder Base League Roles

Roles will be given based on the player's Builder Base league (Wood, Clay, Stone, Copper, Brass, Iron, Steel, Titanium, Platinum, Emerald, Ruby, Diamond).

<mark style="color:blue;">**/autorole builder-leagues**</mark> `[WOOD_ROLE]` `[IRON_ROLE]` `[DIAMOND_ROLE]` `[MORE...]`

***

### War Role

A role given to members who are currently in the war lineup for a specific clan.

<mark style="color:blue;">**/autorole wars**</mark> <mark style="color:purple;">**clan:**</mark> `#CLAN_TAG` <mark style="color:purple;">**role:**</mark> `[WAR_ROLE]`

Each clan can have its own war role. The role is assigned when war starts and removed when it ends.

***

### EOS Push Role

A role given to members who are participating in an End-of-Season push for selected clans.

<mark style="color:blue;">**/autorole eos-push**</mark> <mark style="color:purple;">**role:**</mark> `[EOS_PUSH_ROLE]` <mark style="color:purple;">**clans:**</mark> `#CLAN_TAG`

***

### Family Roles

`/autorole family` is a single command — set any combination of the named options below in one call.

<mark style="color:blue;">**/autorole family**</mark> <mark style="color:purple;">**family\_role:**</mark> `@role` <mark style="color:purple;">**exclusive\_family\_role:**</mark> `@role` <mark style="color:purple;">**guest\_role:**</mark> `@role` <mark style="color:purple;">**verified\_role:**</mark> `@role` <mark style="color:purple;">**account\_linked\_role:**</mark> `@role` <mark style="color:purple;">**family\_leaders\_role:**</mark> `@role`

| Option | Role is given when… |
|--------|---------------------|
| `family_role` | Any of their linked accounts is in the family |
| `exclusive_family_role` | All of their linked accounts are in the family |
| `guest_role` | None of their accounts are in the family |
| `verified_role` | They verified an account with the `/verify` command |
| `account_linked_role` | They have at least one linked account |
| `family_leaders_role` | They are a Leader or Co-Leader of a family clan (supports selecting multiple roles) |

***

### List Configured Roles

View all roles currently configured in the server.

<mark style="color:blue;">**/autorole list**</mark>

***

### Refresh Roles

Manually trigger a role refresh for all members.

<mark style="color:blue;">**/autorole refresh**</mark>

***

### Disable a Role Type

Remove the configuration for a specific role type without affecting other settings.

<mark style="color:blue;">**/autorole disable**</mark> <mark style="color:purple;">**type:**</mark> `Town Hall Roles`

***

## <mark style="color:yellow;">Additional Settings</mark>

{% tabs %}
{% tab title="Role Removal Delay" %}
<mark style="color:yellow;">If people temporarily leave their home clans for any reason, they lose their roles. To address this issue, a role removal delay can be enabled.</mark>\ <mark style="color:yellow;">Their roles will not be removed immediately but will remain for a specified period.</mark>\ <mark style="color:yellow;">However, if they do not return within this time frame, their roles will be removed.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `role_removal_delays: Off/Duration`
{% endtab %}

{% tab title="Role Addition Delay" %}
<mark style="color:yellow;">A delay can be set before roles are added to new members. Useful if you want to verify a member has settled in before granting roles.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `role_addition_delays: Off/Duration`
{% endtab %}

{% tab title="Delay Exclusion" %}
<mark style="color:yellow;">Certain role types can be excluded from the removal delay — for example, guest roles or league roles can still be removed instantly even when a global delay is active.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `delay_exclusion_roles: Town Hall Roles / League Roles / Guest Role / ...`
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Token Verification" %}
<mark style="color:yellow;">Token verification can be enabled to ensure that only legitimate users receive</mark> [#clan-roles](auto-role.md#clan-roles "mention")\ <mark style="color:yellow;">Verification is performed using the</mark> <mark style="color:yellow;">**/verify**</mark> <mark style="color:yellow;">command with an in-game API token.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `verified_only_clan_roles: Yes/No`
{% endtab %}

{% tab title="Allow Non-Linked Members" %}
<mark style="color:yellow;">By default, members without a linked account are skipped. Enable this to still assign applicable roles to unlinked members.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `allow_not_linked: Yes/No`
{% endtab %}

{% tab title="Toggle Auto Mode" %}
<mark style="color:yellow;">Auto Role updates roles whenever changes are detected in the game. This behavior can be disabled for manual control using the /autorole refresh command.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `auto_update_roles: Yes/No`
{% endtab %}

{% tab title="Force Refresh" %}
<mark style="color:yellow;">When enabled, every role refresh cycle re-evaluates all members regardless of whether changes were detected. Useful for servers where role drift occurs.</mark>\
\
<mark style="color:blue;">**/autorole config**</mark> `always_force_refresh_roles: Yes/No`
{% endtab %}
{% endtabs %}

[^1]: One or multiple clans can be selected.

[^2]: If enabled, roles will be given to verified players only.
