---
description: "Delete a player flag. Options for /flag delete in ClashPerk, the Clash of Clans bot for Discord."
---

# /flag delete

Delete a player flag.

{% hint style="info" %}
For setup steps and examples, read [Flags (Ban/Strike)](../../../features/flags-ban-strike.md).
{% endhint %}

## Options

| Name | Type | Description |
|------|------|-------------|
| `flag_type` | Text | The type of the flag (ban or strike)<details><summary>View Options</summary>`Ban`, `Strike`</details> |
| `player` | Text | The tag of a player to delete. |
| `flag_ref` | Text | Flag reference of this player. |
| `clan` | Text | Clan tag or name or alias. |

## Related commands

* [/flag create](create.md): Create a player flag to mark the player as banned or flagged.
* [/flag edit](edit.md): Change a flag's reason, points or expiry.
* [/flag list](list.md): List all player flags.

