---
title: QA and debug hooks
nav_order: 5
---

# QA and debug hooks
{: .no_toc }

**Test tooling, not an API for maps.** These hooks let automated runs drive the game and read its state. They can change without notice and do not exist in real Warcraft III. Outside a test run every `WarMashQa*` name is nil.

- `-qalog <file>` writes one JSON record per line: map load, state every 5 s, exit.
- `-qalua <file>` runs a Lua file in the map's VM after load; all `WarMashQa*` functions exist only there.
- Functions marked "JSON" return a JSON string.

```
./gradlew desktop:runGame -Pargs="-loadfile <path to map>.w3x -window -qalog <output folder>/run.jsonl -qaexit 25 -qalua <output folder>/check.lua"
```

```lua
-- check.lua: put a value into the -qalog output
WarMashQaReport("local.player", tostring(GetPlayerId(GetLocalPlayer())))
```

Most launch arguments below need `-qalog` and `-loadfile` (or `-loadpacklist`). Full field lists are in the engine source (`QaStateLogger`).

## Run control

| Hook | What it does |
|---|---|
| `-qalog <file>` | JSON log of load, state and exit records; also counts script errors and missing natives. |
| `-qaexit <seconds>` | Exits that long after the map has loaded. |
| `-qaleave <seconds>` | Returns to the menu after that long and loads the map once more. |
| `-qaleavecount <n>`, `-qaleavemap <map>` | Repeats the leave `n` times; restarts load `<map>`, which cannot be a packlist (exit code 2). |
| `-qamenupick <map>` | Picks `<map>` through the main menu and logs the result. Needs `-qalog`; ignored with `-loadfile` or `-loadpacklist`. |
| `-qamapreread <seconds>` | Reads a protected map again once, that long after load. Needs `-qalog`, and `-loadfile` or `-qamenupick`. |
| `-qatrust accept`, `-qatrust refuse` | Answers the different-key confirmation; needs `-qalog`. Without it such a start exits with code 2. |
| `-qatrust ask-accept`, `-qatrust ask-cancel` | Shows that dialog, resizes the window, then presses the button twice; logs `trustDialog` events. Needs `-qalog`. |
| `-qaquestdialog <gameSeconds>` | Opens the quest dialog once at that game time, as F9 does. |
| `-qalua <file>[;<file>...]` | Runs Lua files in order in the map's VM; a failing file stops the rest. |
| `-qajass <prefix>` | With `-qalog`: sets JASS global `<prefix>frame` each frame; logs string `<prefix>results` at exit. |
| `-qareplay on`, `-qareplay off` | Overrides "Auto-Save Replays" for one run; the saved setting stays. Ignored with `-replay`. |
| `-qareplaydir <folder>` | Saves replays in this folder instead. |
| `-qareplayhashevery <ticks>` | Sets how often a recording stores a state check; default once per game second. |
| `-qamenureplay <file.wmrep>` | With `-qalog`: plays that replay through the main menu's Replays page. |
| `-qacamerapan <s> x,y` | With `-qalog`: moves the camera target there at game second `s`; repeatable. |
| `-qareplaycamera <s> player\|free` | With `-qalog`: sets the playback camera mode at game second `s`; repeatable. |
| `-qablpsync` | Turns off worker-thread BLP decoding at map load (decode on the render thread). |
| `-qasoundsync` | Decodes script sounds on the render thread instead of the background (for timing comparisons). |
| `-qablpticksync` | Keeps texture decoding during a script tick on the render thread (for timing comparisons). |
| `-qareadsync` | Keeps archive reads on the render thread (for timing comparisons). |
| `-qaunitsoundsync` | Loads unit response sounds on the render thread (for timing comparisons). |
| `-qapendingpixmap` | Uses the old pending UI texture upload (zeroed Pixmap, then a second upload) for comparison. |
| `-qagrab` | Keeps cursor catch and edge scrolling on (`-qalog` alone turns them off). |
| `-qacursorpin <x>,<y>` | Pins the cursor position the in-game UI reads (window pixels, top-left origin); the OS cursor does not move. Needs `-qalog` and `-loadfile`. |
| `WarMashQaReport(key, value)` | Writes a value into the log; at most 3000 keys per run. |
| `WarMashQaExitNow()` | Ends the run like `-qaexit`. |
| `open_spot.lua` (helper script) | `WarMashQaOpenSpot` and `WarMashQaClearance` find open walkable ground for test units. |
| `walkable_gen.mjs <outDir> <baseMap>` (Node script) | Builds the walkable bridge test map; `<outDir>` must be below the temp folder and new, empty or generator-marked. |
| `walkable_scene.lua` (scene script) | Measures walkable heights, clicks, crossing, destroy and revive on that map; ends the run itself. |
| `walkable_deck_scene.lua` (scene script) | Checks the bridge deck natives, walking over and under, and build and item limits on that map. |
| `walkable_doodad_deck_scene.lua` (scene script) | Checks the doodad bridge deck natives, rails, and build and item limits on that map. |
| `walkable_deck_draw_scene.lua` (scene script) | Checks drawn heights of units, items, effects and projectiles around a bridge deck on that map. |
| `walkable_deck_touch_scene.lua` (scene script) | Checks orders, melee, follow, pickup and unit clicks across the two levels on that map. |

## Log fields worth knowing

| Field | What it holds |
|---|---|
| `exit.missingNatives`, `missingNativeCalls`, `stubNativeCalls` | Missing and stub natives with call counts. |
| `hotReloadsOk`, `hotReloadFailures`, `hotReloadRestartNeeded` | Only with `-hotreload`: reloaded files, failed reloads, files that need a restart. |
| `map`, `mapStartFailed` | A packlist map shows as `packlist:<path>`; the event reports a map that could not start. |
| `exit.missingNativesInjected`, `missingNativesInjectedNames` | JASS maps: unimplemented natives among the added 3.0.1 declarations, not in `missingNativesDeclared`. |
| `exit.offThreadReads`, `blpAsync.deferredReads`, `soundAsync.deferredReads` | Archive reads done off the render thread, and reads deferred to workers. |
| `exit.luaCaughtErrors`, `exit.luaCaughtErrorMessages` | Errors caught by `xpcall` handlers (up to 20 messages). |
| `state.cursor.edgeScroll` | Edge-scroll counters: frames on the edge, scrolled or not (with reason), focus changes. |
| `state.camera`, `localSelection` | Camera fields and the local player's selection. |
| `state.camera.projectionFarZ`, `state.worldPixelRows` | Actual far plane; dark share of 7 world rows (black-cut check). |
| `state.worstFrame`, `state.frameGapMaxMs` | The slowest frame and its top 10 natives. |
| `state.worstFrame.unitCreate`, `unitResponses` | Unit creation cost per part; unit response sound counters (plays, late or silent plays, dropped files). |
| `state.worstFrame.frameTexture`, `gcCount`, `gcMs`, `gcByCollector` | `BlzFrameSetTexture` cost per part in the slowest frame; JVM collections since map load. |
| `hud` | World frame, hero buttons, tooltip, buff bar, multiboard, chat, FPS text. |
| `state.healthBars` | Floating bars and text tags. Text tags include `centered`, `followUnit`, `baseAlpha`, `velocityScreen`. |
| `damageEvents` (exit) | Counts and last values of damage events. |
| `mapLoaded.phases`, `loadCost` | Load time by phase and cost bucket. |
| `mapLoaded.loadDetail`, `exit.loadDetail` | BLP decode steps, sound read and decode (5 slowest), paths of missing textures (`imageInputNull`). |
| `effectPreload` timing fields | `wallMs`, `blpSummedMs`, `blpThreads`, `blpWallShare`, `workWallShare`. |
| `exit.blpAsync` | Worker decode counters: `enabled`, `threadsPerBatch`, `batches`, `submitted`, `completed`, `workerFailures`, `workerTimeouts`, `inlineRuns`, `maxInFlight`, `waits`, `waitMs`, `lateFailures`, `threads`. |
| `loadCost.blpDecode` vs `loadDetail.blpMs` | With workers on, `blpDecode` is render-thread time only; `blpMs` sums all threads. `blpAsync.submitted` also counts UI and command-card icons. |
| `assetLoadFailures` | Distinct missing asset paths, each counted once (not every load attempt). |
| `state.mapTextures`, `groundTextures`, `exit.textureFailures` | Textures served from the map, ground tiles, failed paths. |
| `state.wmpack` | Effect pack counters: packs opened, refused or missing; entries missing or unusable; bare paths; reads. |
| `state.unitLights`, `state.sceneMdxLights`, `state.scriptLighting` | Unit light rows (day/night row included), model lights in the world, the script light tint and light zones. |
| `state.distortion` | Screen distortion: enabled or off, depth rejection, frames copied, surfaces drawn, copy errors. |
| `state.visionBlockers` | Vision blocker counters, the same fields as `WarMashQaVisionBlockerInfo()`. |
| `iconPreload` | Icon loading progress and frame cost. |

## Frames and HUD

| Hook | What it does |
|---|---|
| `-qaclick <frame[#ctx]> <s>` | Clicks a script frame once. |
| `-qahover`, `-qawheel`, `-qamouseup <frame[#ctx]> <s>` | Fires mouse enter, wheel or mouse-up on a script frame. |
| `-qahideorigin <s>` | Calls `BlzHideOriginFrames` once. |
| `-qadump <prefix>`, `-qadumpat <turn>` | Dumps script frames by name prefix, at a given game turn. |
| `-qatooltip <s> <slot>` | Shows a command card tooltip (slot 100+i: hero button i). |
| `-qahealthbars on` or `-qahealthbars off` | Overrides "Always show Health Bars" for one run. |
| `-qaherobuttonclick <s> <index>` | Clicks a hero button. |
| `WarMashQaFrameInfo`, `WarMashQaFrameJson`, `WarMashQaFrameDump`, `WarMashQaStockFrameDump` | Frame state, by frame or name (JSON). |
| `WarMashQaUiPointer(frameX, frameY, kind, value)` | One mouse move, wheel, down, drag or up at a point in frame units. |
| `WarMashQaTextLayout(frame)` | Line and segment layout of a TEXT frame (JSON). |
| `WarMashQaHudInfo()` | World frame, hero name bar, menu buttons, resource texts, minimap (JSON). |
| `WarMashQaCommandCard()` | The 4x3 command card with hotkeys, icons and disabled state (JSON). |
| `WarMashQaShowTooltip(slot)`, `WarMashQaTooltipInfo()` | Shows a tooltip and reports its box (JSON). |
| `WarMashQaHeroButtons()`, `WarMashQaHeroButtonClick(i)`, `WarMashQaHeroHotkey(i)` | Hero button state, click and F-key press (JSON). |
| `WarMashQaMultiboard()`, `WarMashQaMultiboardMinimizeClick()` | Drawn multiboard state and its minimize button. |
| `WarMashQaHealthBars()`, `WarMashQaHoldAlt(held)`, `WarMashQaHoverUnit(u)` | Floating bar state, Alt and hover simulation. |
| `WarMashQaHotkeyMode(mode)` | Hotkey mode for the run: 0 letters, 1 grid, -1 config. |
| `WarMashQaPortraitInfo()`, `WarMashQaPortraitClick([right])` | Portrait state and a click on it. |
| `WarMashQaReadPixels`, `WarMashQaSetStockFrameVisible`, `WarMashQaStockOnScreen` | Pixel readback and stock frame checks. |
| `WarMashQaArmUnitTarget(orderId)` | Arms a unit-target command of the selected unit; also arms attack and move. |
| `WarMashQaIconPreload()` | Icon loading state (JSON). |

## Units, input and camera

| Hook | What it does |
|---|---|
| `-qaspawn <s> <rawcode>` | Creates a unit for the local player at its start location. |
| `-qaselect <s>`, `-qaselectcycle <s>` | Selects a hero, or cycles through unit types every 0.5 s. |
| `-qaorder <s> <order> <target>` | Orders the selection `s` seconds after load; target `none`, `point:x,y`, `offset:dx,dy`, `unit:<rawcode>` or `unit:self`. Repeatable; no build orders. |
| `-qacamfield <s> <field> <value>` | Applies `SetCameraField` at game second `s`; repeatable. |
| `-qadialogclick <s> <n>` | Clicks script dialog button `n` (creation order, from 0), if it is visible. |
| `-qakey <s> <key>` | Presses a key (LibGDX name, case-sensitive). |
| `-qachat <s> <n>` | Posts `n` chat lines. |
| `-qafogprobe <s>` | Compares the visibility natives with the raw fog of war. |
| `-qaplace <s> <rawcode> <dx> <dy>`, `-qabuildmode <s> <rawcode> <hold>` | Building placement checks and build mode. |
| `WarMashQaUnitInfo(u[, detail])` | Unit state: screen position, guard, pause, buffs, speed and more (JSON). |
| `WarMashQaKeyPress(name)`, `WarMashQaChat(line)`, `WarMashQaChatType(text)` | Key presses and chat input. |
| `WarMashQaKeyPress("Ctrl+<key>")` | Presses the key with Control held, for example `"Ctrl+F5"`. |
| `WarMashQaHotReloadState()` | Two numbers: the build generation in the `-hotreload` folder and the one the last reload saw; 0, 0 without it. |
| `WarMashQaTargetClick`, `WarMashQaPointerPress`, `WarMashQaPointerRelease` | Clicks at a world point or unit. |
| `WarMashQaTargetClick(x, y, right, z)` | The optional `z` clicks at that height instead of the terrain (JSON). |
| `WarMashQaWalkable(op, ...)` | Read only (JSON): `"at", x, y`; `"dest"`, `"item"` or `"unit"` with a handle; `"projectiles"`. |
| `WarMashQaMouseMove(x, y)` | Fires a mouse move event at a ground point. |
| `WarMashQaMouseButton(x, y, button, down)` | Fires a mouse down or up event at a ground point. |
| `WarMashQaFrameInput(name, ctx, kind[, value])` | Frame input; `kind` is `click`, `text`, `enter`, `slider` or `popup`. |
| Input hooks during replays | While recording or playing, key, chat, mouse and frame input hooks return `"queued"`; `-qalua` runs before the first game turn. |
| `WarMashQaRayPickAt(unit)`, `WarMashQaCursorAt(x, y)`, `WarMashQaCursorInfo()` | Picking and cursor tint. |
| `WarMashQaCanPlace`, `WarMashQaBuildMode`, `WarMashQaBuildModeInfo` | Placement checks (JSON). |
| `WarMashQaShopInfo(unit[, player])` | What a shop sells and its stock (JSON). |
| `WarMashQaItemInfo(item[, modelFilter[, mode]])` | How a ground item is drawn: model, scale, colour, visibility and picking (JSON). |
| `WarMashQaQueueOrder(unit, orderId[, target])` | Queues an order (Shift) on a unit or widget target, or with no target; true when an ability took it (stop needs none). |
| `WarMashQaVisionBlockerInfo()` | Vision blocker counters as a Lua table: `active`, `created`, `fogPasses`, `forcedFogPasses`, `filteredSightPasses`, `rejectedCells`. |
| `WarMashQaFogAt(x, y)` | Local player's fog at a point: Lua table `raw` (0 visible, 127 explored, -1 masked), `gpu` (-1 none); nil off grid. |
| `WarMashQaTimeFogPass(n)` | Runs 1 to 200 fog passes and returns mean microseconds (-1 without a game); changes fog state. |

## Effects, sound and performance

Runs with `-qamem`, `-qadsverify` or `-qablpverify` are slow: never use them for timing.

| Hook | What it does |
|---|---|
| `WarMashQaEffectInfo(effect)` | Script and render state of an effect (JSON). |
| `WarMashQaEffectScan(text)`, `WarMashQaEffectWatch(text, frames)` | Logs live effects whose model path contains the text. |
| `WarMashQaAttachInfo(unitOrEffect)` | Attach state of a unit or effect, simulation and drawn positions (JSON). |
| `WarMashQaBoneInfo(unitOrEffect, boneName)` | Drawn position of a model node and its bone physics state, including wave phase, collision contacts and tie group (JSON). |
| `WarMashQaTetherInfo(lightning)` | State of a `WmsAddTether` string: ends, curve points, lag, visibility, attach nodes (JSON). |
| `WarMashQaProject(x, y, z)` | Screen position of a world point, in `WarMashQaReadPixels` pixels (JSON). |
| `WarMashQaRenderEffects()` | Counts of live and stuck entries in the effect list (JSON). |
| `WarMashQaDnc()` | State of the day and night light models (JSON). |
| `WarMashQaLightingInfo()` | Light counts, script light tint and light zones now (JSON). |
| `WarMashQaPixelAt(worldX, worldY)` | Ground brightness 0 to 255 in the last frame; nil on the first call or off screen. |
| `WarMashQaModelInfo(path)`, `WarMashQaEffectCandidates()` | Model contents and preload candidates (JSON). |
| `WarMashQaWmfxInfo(pathSuffix)` | Load counts of a `.wmfx.json` sidecar, including `softSurfaces` (JSON); `{}` if none was read. |
| `WarMashQaScreenFxInfo()` | Running sidecar flashes and shakes, camera eye positions and fired or refused counters (JSON); `{}` without a map. |
| `WarMashQaScreenFxReset()` | Zeroes those counters and the shake maximum. |
| `WarMashQaScreenColorSet(on)` | Turns grey or negative sphere drawing on or off for this map. |
| `WarMashQaScreenColorInfo()` | Draw counters (JSON), as `state.screenColor` in `-qalog`. |
| `WarMashQaDistortionCompare(tag[, boxes[, "nodepth"]])` | Draws a frame without and with screen distortion; stores differences and per-box shift as `dc.<tag>.*`. |
| `WarMashQaDistortionSet(on)` | Switches screen distortion on or off during the run. |
| `WarMashQaDistortionInfo()` | The `state.distortion` counters now (JSON). |
| `WarMashQaBloomCompare(tag, boxes)` | Draws a frame without and with bloom; stores per-box differences as `bloom.<tag>.*`. |
| `WarMashQaBloomSet(on[, "rgba8"])` | Switches bloom on or off for this map; `"rgba8"` forces the fallback format. |
| `WarMashQaBloomInfo()` | The `state.bloom` counters now (JSON). |
| `WarMashQaSoftCompare(tag, boxes)` | Draws a frame without and with soft edges; stores per-box differences as `soft.<tag>.*`. |
| `WarMashQaSoftSet(on)` | Switches soft edges on or off for this map. |
| `WarMashQaSoftInfo()` | The `state.soft` counters now (JSON). |
| `WarMashQaResult(key)` | A stored QA result, such as a pixel-read value, as text; nil if not set. |
| `-qaperf`, `WarMashQaPerfBegin`, `WarMashQaPerfEnd`, `WarMashQaPerfFrames`, `WarMashQaPerfSnapshot` | Frame profiler and measuring windows. |
| `-qanovsync` | Turns vsync and the 60 fps cap off. |
| `-qanoloadcost` | Turns load-cost tracking off. |
| `-qamem`, `WarMashQaMemory()`, `WarMashQaGlSites()` | Memory and live GL object reports. |
| `-qablpverify` | Checks every BLP decode against the old decoder. |
| `-qadsverify` | Checks every folder file lookup against the disk. |
| `-qauitexturekeys` | Lists UI texture cache keys in the exit record. |
| `WarMashQaBatchCompare(tag[, points[, files[, mode]]])` | Compares a frame with emitter merging on and off; `mode` `"cache"` or `"ribbonscroll"` switches that instead. |
| `-Dwarmash.qa.portraitInPass=true` | JVM switch for portrait drawing checks. |
