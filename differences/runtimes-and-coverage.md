---
title: Runtimes, map loading and native coverage
nav_order: 10
parent: Differences from Warcraft III
---

# Runtimes, map loading and native coverage
{: .no_toc }

## Lua runtime

Lua 5.3 with 64-bit integers. A declared but missing native returns nil and logs one line.

| Native | Status | What differs |
|---|---|---|
| Lua integers | gap | 64-bit, not 32-bit. |
| `require`, `package.preload`, `package.loaded` | deliberate | Available (WC3 has none). |
| `TypeDefine` | unverified | Does nothing. |
| Strings passed to natives | gap | Invalid UTF-8 becomes U+FFFD. |
| Null string results | unverified | Appear as nil. |
| `ExecuteFunc` | gap | Queued, not run at once (see [event getters](event-getters.html)); an unknown name is logged once. |
| `SetRandomSeed`, `math.randomseed` | gap | Not implemented: logs the missing-native line, so seeding has no effect. |
| `TriggerSleepAction` outside a trigger action | unverified | The callback ends with one logged traceback. |
| `pairs`, `next`, `table.sort` ties | bugfix | Same order on every computer, independent of garbage collection, apart from the cases listed below. |
| Handles in weak tables | deliberate | Entries stay until your script removes them; Warcraft III behaviour is unverified. |
| `tostring` of frames and other handles without an engine id | bugfix | Stays the same while the object lives. |
| Local-only new keys | gap | A new table, function, coroutine or frame first used as a key there can change later `pairs` order. |
| `tostring` of tables and functions | gap | Prints an address that differs between computers. |
| `__gc`, weak tables of tables or functions | gap | Timing differs between computers; side effects or later order can differ. |
| `os.clock`, `os.time`, `os.date` | gap | Read the local clock, so values differ between computers. |
| Platform | gap | Lua maps need 64-bit Windows for now; Linux and macOS are planned. |
| `GetLocalPlayer()` stored at load time | unverified | Should work in WarMash; in Reforged call it at use time. |
| `CreateTimer`, `CreateGroup` in `config()` | works | Implemented. |

Details:

- Weak tables: delete entries for removed units yourself, or memory keeps growing.
- Local-only means code only one computer runs, such as `GetLocalPlayer()` blocks and input events.

## JASS runtime

JASS maps read `common.j` and `Blizzard.j` from the configured install (1.29 today).

| Native | Status | What differs |
|---|---|---|
| `GetTriggerUnit`, `GetFilterUnit`, `GetEnumUnit` from `main` | bugfix | Return null; before, they threw an error. |
| `Preloader` | gap | After map start, resets JASS globals declared with an initial value back to that value. |
| Integer literal with a leading zero (`010`) | bugfix | Read as octal (8), as in pjass; `08` and `09` stop the script with an error. |
| Real literal with a leading zero (`05.5`, `00.5`, `08.5`) | bugfix | Read as a decimal real (5.5, 0.5, 8.5), as in pjass. |
| 3.0.1 natives the install's `common.j` lacks | deliberate | Declared for JASS maps; Warcraft III 1.29 refuses such scripts. |
| 3.0.1 constants in JASS maps | gap | Still missing; only native declarations are added. |
| Frame API natives in JASS maps | partial | Declared even if the install lacks them; newer frame constants stay missing. |
| Script that fails to load | bugfix | The error names file and line; command-line starts exit with code 2. |
| Runtime error in global initializers | unverified | Logs a warning; the map still starts. |
| One-character rawcode (`'a'`) | unverified | Read as 0x61000000, not 97. |

Details:

- Added natives: one with engine code runs; one without returns null and logs one line.
- A native or function of the same name in the map or game data wins. A native with an unknown type is not added.

## Map loading and data

A map with `war3map.lua` is a Lua map. Data a non-melee map does not override comes from the 1.29 files.

| Native | Status | What differs |
|---|---|---|
| Lua or JASS | unverified | Lua when the archive contains `war3map.lua`. |
| Protected map unreadable during play | deliberate | A damaged or replaced `.wmmap` ends the game with one message; Warcraft III has no equivalent. |
| Protected mod data source | deliberate | `warsmash.ini` can load a [protected mod](../launch-arguments.html#protected-mods); a refused or unreadable one ends WarMash. |
| `war3mapWarMash.txt` in the map | deliberate | WarMash-only file that can switch on the [simplified damage system](../warmash-extensions.html#simplified-damage-system) and declare an [API level](../warmash-extensions.html#api-level) (`ApiLevel`). |
| `JASS_FILE_LIST` extras for Lua maps | gap | Ignored. |
| Lua maps' `common.j`, `blizzard.j` | deliberate | Bundled 3.0.1 copies, whatever the install. |
| Stock balance data for non-melee maps | deliberate | 1.29 values (Tavern sells 5 heroes, Ensnare 12 s), not Reforged's. |
| A map's `Units\CommandFunc.txt` | unverified | Replaces the stock file; missing sections use the built-in ones. |
| Model texture with replaceable id 21 or an unmapped id | deliberate | Gets an empty texture without a file lookup or a failure count. |
| Model texture path `war3mapImported\X.blp` | unverified | Does not fall back to `X.blp` at the archive root; fix the import path. |
| Missing BLP texture file | works | Logs one line and the texture stays empty. |
| Map object data changes at index above 0 | bugfix | Fields the base row lacks (button positions, per-level tooltips, attack-2 missile fields) are kept instead of dropped. |
| Map textures vs game textures | deliberate | A map file of the same base name wins, also across `.blp`, `.tga` and `.dds`. |
| `Preloader`, `LoadScriptFile`, `Preload`, `BlzFrameSetTexture`, `CreateSound`, model paths | bugfix | Paths leaving a data folder (above its root, rooted, drive or invalid forms) act like missing files; Reforged unmeasured. |

## Native coverage and constants

Missing natives are not listed one by one. Stored-only and stub natives are in their topics above.

| Native | Status | What differs |
|---|---|---|
| Unimplemented natives | gap | 503 natives of the bundled `common.j` are missing in the Lua game VM (count of 2026-11-27). |
| JASS ability script natives (`SetABConf*`, non-stacking stat buffs and others) | gap | 37 declared natives have no implementation. |
| `BlzDeleteHeroAbility` (declared by 1.29 `common.j` only) | gap | Not implemented. |
| A declared native without implementation | gap | Returns nil and logs one line; no error is raised. |
| `MathRound` | unverified | Half away from zero. |
| `PLAYER_COLOR_BLACK` | works | `ConvertPlayerColor(24)` is a valid colour for `SetPlayerColor` and `GetPlayerColor`; its lobby swatch shows red. |
| `MAP_RELOADED` | gap | nil. |
| `Convert*` anim, subanim, fog style, key and mouse values | gap | Values exist, but no native uses the new ones yet. |

Details:
- Get the list: launch a Lua map and read the sorted `[lua] natives declared without implementation` list (the second one) in the newest `Logs/*.err.log` in the game's assets folder.
- A stock JASS melee map: 261 missing (2026-11-27, before JASS maps got the 3.0.1 declarations).
