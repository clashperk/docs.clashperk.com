---
description: >-
  Clash of Clans images and game data, hosted by ClashPerk and free to use in
  your own project with credit.
tags:
  - tag: new
    primary: true
---

# Game Assets

Everything is served from `https://assets.clashperk.com`. You don't need a passkey, and the files load from any website.

### Data files

| File | Minified | What's in it |
| --- | --- | --- |
| [`raw.json`](https://assets.clashperk.com/raw.json) | [`raw.min.json`](https://assets.clashperk.com/raw.min.json) | All game data: buildings, traps, units, skins, leagues and more, with upgrade costs, times and stats |
| [`units.json`](https://assets.clashperk.com/units.json) | [`units.min.json`](https://assets.clashperk.com/units.min.json) | Only troops, spells, heroes, pets and equipment |
| [`translations.json`](https://assets.clashperk.com/translations.json) | [`translations.min.json`](https://assets.clashperk.com/translations.min.json) | Names and descriptions in the game's languages |
| [`deeplinks.json`](https://assets.clashperk.com/deeplinks.json) | [`deeplinks.min.json`](https://assets.clashperk.com/deeplinks.min.json) | Links that open a screen in the game, like a player profile or the shop, with their parameters |

### Find an image

Most items have a `slug`. Add it to the base URL to get the image:

```javascript
const ASSETS = 'https://assets.clashperk.com';

const response = await fetch(`${ASSETS}/units.min.json`);
const units = await response.json();

const queen = units.heroes.find((hero) => hero.name === 'Archer Queen');
const icon = `${ASSETS}/${queen.slug}`;
// https://assets.clashperk.com/heroes/archer_queen/icon.webp
```

* Use the `slug` instead of building the path from a name, because some items share a name.
* Buildings and traps have one image for each level, so their `slug` is on each entry in `levels`.
* Troops, heroes, pets and guardians also have an `artwork` path for the full-size picture.
* A `slug` or `artwork` can be `null` when there is no image.

### Examples

| Type | Image | Path |
| --- | --- | --- |
| Troop | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/troops/barbarian/icon.webp" alt="Barbarian" data-size="original"> | `troops/barbarian/icon.webp` |
| Hero | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/heroes/archer_queen/icon.webp" alt="Archer Queen" data-size="original"> | `heroes/archer_queen/icon.webp` |
| Pet | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/pets/lassi/icon.webp" alt="L.A.S.S.I" data-size="original"> | `pets/lassi/icon.webp` |
| Spell | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/spells/rage_spell.webp" alt="Rage Spell" data-size="original"> | `spells/rage_spell.webp` |
| Equipment | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/equipment/barbarian_puppet.webp" alt="Barbarian Puppet" data-size="original"> | `equipment/barbarian_puppet.webp` |
| Building | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/buildings/home_village/army_camp/level_1.webp" alt="Army Camp" data-size="original"> | `buildings/home_village/army_camp/level_1.webp` |
| War league | <img src="https://assets.clashperk.com/cdn-cgi/image/height=56/war_leagues/bronze_league_iii.webp" alt="Bronze League III" data-size="original"> | `war_leagues/bronze_league_iii.webp` |

### Translations

Each item has a `tid`. Look it up in `translations.min.json` and pick a language:

```javascript
const response = await fetch(`${ASSETS}/translations.min.json`);
const translations = await response.json();

translations[queen.tid].DE; // German name
```

### Updates

The files change after game updates. Paths and fields can change too, and we announce breaking changes in the [Support Discord](https://discord.clashperk.com).

The `fingerprint` at the top of `raw.min.json` and `units.min.json` is the game version the data came from.

### Rules

* Credit ClashPerk with a link to [clashperk.com](https://clashperk.com).
* Keep a copy of the data files on your side instead of fetching them for every request.
* The images and game data belong to Supercell. Follow its [Fan Content Policy](https://supercell.com/en/fan-content-policy/) and show this notice: "This material is unofficial and is not endorsed by Supercell."
