---
description: "Change a flag's reason, points or expiry. Options for /flag edit in ClashPerk, the Clash of Clans bot for Discord."
---

# /flag edit

Change a flag's reason, points or expiry.

{% hint style="info" %}
For setup steps and examples, read [Flags (Ban/Strike)](../../../features/flags-ban-strike.md).
{% endhint %}

## Options

| Name | Type | Description |
|------|------|-------------|
| `flag_type` | Text | The type of the flag (ban or strike)<details><summary>View Options</summary>`Ban`, `Strike`</details> |
| `player` | Text | Show all flags against a player |
| `flag_ref` | Text | The flag ID, as /flag list shows it. |
| `reason` | Text | New reason for the flag. |
| `flag_impact` | Whole number | New number of points this flag counts as. |
| `flag_expiry_days` | Whole number | Days from now until it expires, 0 for never. |

## Related commands

* [/flag create](create.md): Create a player flag to mark the player as banned or flagged.
* [/flag delete](delete.md): Delete a player flag.
* [/flag list](list.md): List all player flags.

