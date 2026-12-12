---
title: Ability fields and levels
nav_order: 12
parent: Differences from Warcraft III
---

# Ability fields and levels
{: .no_toc }

Field writes change one ability instance and act at once on most abilities. Many UI and type fields are stubs: WarMash stores the value and nothing uses it.

```lua
local id = FourCC("A000")
local abil = BlzGetUnitAbility(hero, id)
BlzSetAbilityRealLevelField(abil, ABILITY_RLF_COOLDOWN, 0, 5.0) -- 0 is level 1
```

### Field natives

| Native | Status | What differs |
|---|---|---|
| `BlzGetAbility*Field`, `BlzSetAbility*Field` (Boolean, Integer, Real, String) | partial | Per ability instance; getters return your value first, then object data. Some setters are stubs. |
| `BlzGetAbilityBooleanLevelField`, `BlzSetAbilityBooleanLevelField` | unverified | Per instance, 0-based level; safe to call, while Reforged crashed on a built Spell Book, as measured. |
| `BlzSetAbilityStringLevelField` | partial | Per instance, 0-based level; tooltip and art fields are stubs. |
| `BlzSetAbilityStringLevelField` on list fields (targets, buffs, effects) | unverified | Replaces that level's whole list; commas separate entries and are not trimmed; `""` empties it. |
| `BlzGet`, `BlzSet`, `BlzAdd`, `BlzRemoveAbility*LevelArrayField` | unverified | 0-based index; Add appends duplicates, Remove takes the first match, Set cannot grow the list. |
| Field writes (non-level, level, array) | deliberate | Act at once, without a level refresh; a running cooldown keeps its time. |
| Writes with item life or mana bonus | deliberate | Change the carrier at once; adding `BlzSetUnitMaxHP` or `BlzSetUnitMaxMana` counts the bonus twice. |
| Writes on Inventory, Invulnerable, Purchase Item, Stand Down, Cold Arrows | gap | Stored only. |
| Writes and running Slow, Bloodlust, Unholy Frenzy, Ensnare, Avatar buffs | deliberate | Buffs cast at that level change at once; running durations stay. |
| Writes on ability-builder abilities | deliberate | Act at once, including running buffs, passives, aura templates and toggle drain. |
| Map JSON abilities without an `onFieldChange` block | deliberate | `Inc`, `Dec` and `SetUnitAbilityLevel` at an unchanged level do not apply writes. |
| Writes on built-in auras | deliberate | Apply on the next tick. |
| Written summon, target, wave, corpse and item level counts | deliberate | Limited to 0..1000; a negative item level gain does nothing. |
| Ability-builder `for` and `while` loops | deliberate | Stop after 1000 runs. |
| New field natives: foreign or unknown field, bad level | unverified | Refused with one log line: getters return 0, false or "", setters false. |
| New field natives: wrong field shape | unverified | Per-level field through a non-level native, or single-value field through an array native, is refused. |
| Setters for `ABILITY_BF_HERO_ABILITY`, `ABILITY_SF_NAME` | works | Return false; `common.j` marks both as get only. |
| Ability field natives on a removed ability's handle | bugfix | Setters return false and getters give 0 or "", as measured. |
| Removed ability's handle with an `ABILITY_REMOVED` listener | unverified | A write can still succeed until the current batch of removal events ends. |
| Ability handles after `RemoveUnit` or an item drop | unverified | Refused like a removed ability's handle. |

Details:
- "New field natives" are all ability field natives except the five older ones in the last table.
- Array index out of range: getters return 0, false or "", Set returns false.
- List fields: `"ground, enemy"` silently ignores `" enemy"`, as in object data; unknown entries are kept but ignored.
- List fields: the string getter returns the first entry, the array natives return all entries.
- Limited counts: water elemental, phoenix, grizzly, hawk, quilbeast, feral spirit, force of nature and figurine summons; item levels gained.
- Also limited: Blizzard shards and waves, cluster rocket missiles, chain lightning targets, mass teleport units, resurrected corpses.

### Stub fields

| Native | Status | What differs |
|---|---|---|
| Setters for button positions, icons, sounds, missile arc, effect art and tooltip fields | stub | The value is stored and read back; nothing in game uses it. |
| Setters for `'alev'`, `'apri'`, `'alsk'`, `'aite'`, `'achd'`, `'atac'`, `'acac'` | stub | The value is stored and read back; nothing in game uses it. |
| `BlzSetAbilityIcon` | works | Sets the normal icon on all levels; the disabled icon is unchanged. |

### Older level field natives

| Native | Status | What differs |
|---|---|---|
| `BlzGetAbilityRealLevelField`, `BlzGetAbilityIntegerLevelField` | works | Level is 0-based; a script-set value is returned first. |
| `BlzSetAbilityIntegerLevelField`, `BlzSetAbilityRealLevelField` | partial | Act at once, with the exceptions listed above; some fields stay stored-only. |
| `BlzSetAbilityIntegerLevelField`, `BlzSetAbilityRealLevelField`: huge levels | bugfix | On list fields, list index 10000 or higher, past the type's list, reads back but is not applied. |
| `BlzGetAbility*LevelField`, `BlzSetAbility*LevelField` for Integer and Real | unverified | Accept fields of other ability classes and any level from 0, unlike the newer natives. |
| `BlzGetAbilityStringLevelField` | partial | Script-set value first, then object data for art, tooltip and the ability's own string fields. |
| `BlzGetAbilityStringLevelField`: other classes' fields | unverified | Return "" for any level. |
| Tooltip text from `BlzGetAbilityStringLevelField` | unverified | Returned raw, placeholders unresolved. |
| `BlzSetAbilityRealLevelField(ABILITY_RLF_CASTING_TIME)` on ability-builder spells | bugfix | Read on every cast. |

Details:
- `BlzSetAbility*LevelField` stays stored-only for abilities without an engine class.

### Level changes

| Native | Status | What differs |
|---|---|---|
| `IncUnitAbilityLevel`, `DecUnitAbilityLevel`, `SetUnitAbilityLevel` at an unchanged level | deliberate | Re-apply nothing; field writes already act when made. |
| `IncUnitAbilityLevel`, `DecUnitAbilityLevel`, `SetUnitAbilityLevel` inside that ability's own level change | unverified | Applied right after the running change; level getters already read the requested level. |
| Level changes from a handler run by a field write | bugfix | `Inc`, `Dec` and `SetUnitAbilityLevel` take effect after the write's refresh. |
| Level changes of item abilities | bugfix | Item mana bonus, heal, mana regain, tomes, cargo range and repair ratios now follow the level. |
| Level change of Repair; aura level data | bugfix | Repair no longer errors; aura templates no longer read one level too high. |
| `DecUnitAbilityLevel` | works | Lowers by 1, not below 1; returns 0 without the ability. |
| `IncUnitAbilityLevel`, `SetUnitAbilityLevel`, `SetAbilityLevel` out of range | bugfix | Clamped to the ability's levels instead of a script error. |
| `GetUnitAbilityLevel` | bugfix | Returns the real level, 0 without the ability (was 1). |
| Level change inside the ability's own `SPELL_EFFECT` handler | bugfix | The cooldown just started takes the new level's value. |

Details:
- Level change inside a level change: at most 4 follow-up passes; dropped if the ability or unit is removed; still applied on a dead unit.
