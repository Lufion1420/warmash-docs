---
title: Launch arguments
nav_order: 4
---

# Launch arguments

Desktop launcher arguments for players and map authors. None exists in real Warcraft III. Arguments starting with `-qa` are test tooling: see [QA and debug hooks](qa-hooks.html).

```
./gradlew desktop:runGame -Pargs="-loadfile <path to map>.w3x -window"
```

Inside `-Pargs`, paths must be absolute and contain no spaces (the string is split at whitespace).

## Starting a map

| Argument | What it does |
|---|---|
| `-loadfile <map>` | Starts the map directly. |
| `-loadpacklist <packlist.json>` | Starts a map from a file list, without packing; use instead of `-loadfile` (last one wins). |
| `-hotreload <folder>` | Development only: [script hot reload](warmash-extensions.html#hot-reload) with Ctrl+F5 or chat `-reload`. The VS Code extension passes it. |
| `-window` | Starts windowed. |
| `-nograb` | Does not catch the cursor (implied by `-qalog`). |

Details:

- `-loadfile` and the Custom Games browser open protected `.wmmap` maps signed with the test engine key (development builds only).
- A `.wmmap` that is not a protected map (such as a renamed archive or a folder) is refused.
- A damaged or changed protected map exits with code 2: `Cannot start the map from <path>: Protected map <path>: <reason> (<code>)`.
- A protected map damaged or replaced during play is left with one message; a command-line start exits with code 2.
- The map preview and loading screen show the signer name (self-declared) and key fingerprint of a protected map.
- The signing key is remembered per project id once the map has loaded (trust on first use).
- A different key for a known project id asks `Trust New Key` or `Cancel`; cancelling a command-line start exits with code 2.
- Menu clicks are ignored for 500 ms after that dialog closes.
- `-loadpacklist`: a list of `[name, absolute source path]` pairs, as the VS Code extension writes to `.build/packlist.json`.
- The list is the complete map (`war3map.w3i` required): unlisted files are not part of it; no `.w3x` is read or written.
- Files are read when needed, so editing them during play changes what loads later.
- A relative list path starts in `core/assets`; a broken list ends the game with exit code 2, naming it.
- A command-line start that fails, for example on a JASS script error, ends the game with exit code 2.

## Replays

| Argument or setting | What it does |
|---|---|
| Option "Auto-Save Replays" | Saves each game as a `.wmrep` file in `<WarMash home>/replays`; off by default, newest 30 kept. |
| `-replay <file.wmrep>` | Plays a replay and reports where the game state first differs from the recording. |
| Main menu "Replays" page | Lists saved replays, newest first, and plays the selected one. |
| Space during playback | Switches between the recorded player's view and a free camera; display only. |

Details:

- `-replay` loads the map named in the file, unless `-loadfile` gives another path. Your own orders and script input are ignored, and playback is not recorded.
- A different engine, map, script or game data shows a warning, then plays. An unreadable file exits with code 2.
- A map path from the file that is a network or device path, or contains `..` or a Windows device name, is refused (exit code 2); `-loadfile` overrides it.
- Recorded: unit orders, ESC and cinematic skips, and chat, selection, frame, key, mouse and dialog input.
- Camera reads return the recorded values. Frame edits that fire no registered event, can still make playback diverge.
- Older replay files lack the newer input, so they can diverge too.

## Home folder

| Setting | What it does |
|---|---|
| `-Dwarmash.home=<folder>` | Java system property: the game finds its own files in this folder instead of the working directory. |

Details:

- Covers the default `warsmash.ini`, `Logs`, icons, `abilityBehaviors`, UI files and relative `[DataSources]` paths, also from an `-ini` file.
- Paths for `-ini`, `-loadfile`, `-loadpacklist` and `-qa...` arguments still start in the working directory.
- An empty value counts as not set. A missing folder, or a file, prints one error line and exits with code 2.
- Every start prints `WarMash home: <absolute folder>, max heap: <MB> MB`, also without the property.

## Trusted signing keys

| Setting | What it does |
|---|---|
| `-Dwarmash.trustStore=<file>` | Java system property: keeps the keys of protected maps in this file. |

Details:

- Without it the file is `%APPDATA%\WarMash\protection-trust.json`.
- A file that cannot be read counts as empty and is not overwritten.

## Protected mods

| Setting | What it does |
|---|---|
| `Type<NN>=Protected` with `Path<NN>=<file>` | `warsmash.ini` `[DataSources]` entry: loads a protected mod file as game data. WarMash only. |

Details:

- Every entry is verified at startup. Only mods signed with the test engine key open, in development builds only.
- A missing, wrong-kind, tampered, unknown-key or unusable file prints one line and exits with code 2.
- A mod that cannot be read later, in the menu or in a game, also ends the process that way.
- Mods have no trust prompt.

## Exit codes

For tools that start the game and check how it ended.

| Exit code | How the game ended |
|---|---|
| `-1` | Normal close. |
| `1` | The main (render) loop crashed; the stack trace goes to the error log (console with `-nolog`). |
| `2` | A map could not start from the command line, the `warmash.home` folder is unusable, a protected mod failed, or a replay cannot be played. |
| `4` | A network game (`-nethost`, `-netjoin`) or `-qa...` run found a Lua library with the wrong `pairs()` order. |

A network or worker thread that dies does not end the game.

## Loading

These change when assets load, not what a script observes.

| Argument | What it does |
|---|---|
| `-deferredicons` | Loads icons in the background after the map shows (opt-in; can cause short stalls). |
| `-eagericons` | Loads all icons at map load (the default); wins over `-deferredicons`. |
| `-iconbudget <ms>` | Per-frame budget of the background icon loader, default 2; needs `-deferredicons`. |
| `-nopreloadfx` | Skips the effect model preload at the end of map load. |

## Memory

| Setting | What it does |
|---|---|
| `-PgameHeap=<size>` or `WARMASH_HEAP` | Game heap for `runGame`, `debug` and the start scripts; default 3g. |
| `-Xmx` in `JAVA_TOOL_OPTIONS` | Wins over both. |

## Diagnostic switches

Not needed for normal play.

| Switch | What it does |
|---|---|
| `-Dwarmash.noEmitterBatch=true` | Turns the merging of additive particle emitters off. |
| `-Dwarmash.noEmitterGlCache=true` | Turns the emitter GL-call cache off. |
| `-nodistortion` | Draws no sidecar screen distortion; accepted distortion layers stay hidden. |
| `-noscreencolor` | Draws no sidecar grey or negative spheres. |
| `-nobloom` | Draws no sidecar glare glow; the saved "Bloom" option stays. |
| `-nosoft` | Draws sidecar `softDistance` surfaces with hard edges. |
| `warsmash.ini` `[Bloom]` section | Optional tuning: `Threshold`, `Subtract`, `Luma`, `Intensity`, `LevelWeights`, `Downscale`, `DepthBias`. |
| `-nobonephysics` | Sidecar bone chains play their keyed animation instead of swinging. |
| `-qahealthbars on` or `-qahealthbars off` | Overrides "Always show Health Bars" for one run; the saved setting stays. |
| `-qacamfield <s> <field> <value>` | At game second `s`, sets a camera field (for example `FARZ`); repeatable. |

## Good to know

Files added to or removed from a folder data source (folder entries in `warsmash.ini`, folder maps) while a map runs are seen only at the next map start.
