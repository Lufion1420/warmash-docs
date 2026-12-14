---
title: WarMash script API (Wms)
nav_order: 3
---

# WarMash script API (Wms)

API that does not exist in real Warcraft III. Differences in natives that do exist in Warcraft III are on the [differences page](wc3-differences.html). Launch arguments have [their own page](launch-arguments.html), and so have the [QA and debug hooks](qa-hooks.html), which are test tooling and not for maps.

## Prefix rule

Decided 2026-11-16: every script native that exists only in WarMash carries the prefix `Wms`, capitalised the same way as Blizzard's `Blz` (for example `WmsDoSomething`), and every WarMash-only constant starts with `WMS_`. A map can therefore tell at a glance which calls will not work in real Warcraft III, and can guard them:

```lua
-- WmsDoSomething is a placeholder name, not a real native
if WmsDoSomething ~= nil then
    -- running in WarMash
end
```

## Natives

Call `Wms` natives from `main()` or later; they are not available during `config()`.

Lua maps also get the [`WmsUI` library](#wmsui-lua-library) for building frames.

JASS maps: declare every `Wms` native you call with your own `native` line above your functions, or the map script does not load (`Undefined function: ...`). Do not use `WMS_` constants in JASS; write the number. Lua maps need neither.

```jass
native WmsUnitAddBonusFlat takes unit whichUnit, integer stat, real amountInStatUnits, real durationSeconds, string sourceTag returns integer
```

| Name | Signature | Behavior | Since | Stability |
|---|---|---|---|---|
| `WmsSetUnitUntargetable` | `(unit, boolean)` | While on, no other unit's attack, unit-target spell, auto-acquire or return fire can target the unit, whatever its targets-allowed say. | 2026-11-17 | experimental |
| `WmsIsUnitUntargetable` | `(unit) -> boolean` | Reads only this flag. | 2026-11-17 | experimental |
| `WmsIsUnitInCombat` | `(unit) -> boolean` | True from the first hostile action until the combat timeout runs out. | 2026-11-20 | experimental |
| `WmsGetUnitCombatTimeLeft` | `(unit) -> real` | Seconds until the unit leaves combat; 0 when not in combat. | 2026-11-20 | experimental |
| `WmsGetUnitLastCombatSource` | `(unit) -> unit` | The last enemy that put the unit in combat or refreshed it; null if gone or never in combat. | 2026-11-20 | experimental |
| `WmsSetCombatTimeout` / `WmsGetCombatTimeout` | `(real)` / `() -> real` | Map default seconds without a hostile action before leaving combat; default 5, 0 leaves at the next tick. | 2026-11-20 | experimental |
| `WmsSetUnitCombatTimeout` | `(unit, real)` | Per-unit timeout; a negative value goes back to the map default. | 2026-11-20 | experimental |
| `WmsGetUnitCombatTimeout` | `(unit) -> real` | The timeout in effect for the unit. | 2026-11-20 | experimental |
| `WmsUnitEnterCombat` / `WmsUnitLeaveCombat` | `(unit)` | Forces the state; fires ENTER or LEAVE (enter has no source). | 2026-11-20 | experimental |
| `WmsGetCombatSourceUnit` | `() -> unit` | Event response in combat events: the other unit; null outside one. | 2026-11-20 | experimental |
| `WMS_EVENT_UNIT_COMBAT_ENTER` / `_LEAVE` | unit event | Fires for the unit itself; register with `TriggerRegisterUnitEvent`. | 2026-11-20 | experimental |
| `WMS_EVENT_PLAYER_UNIT_COMBAT_ENTER` / `_LEAVE` | player unit event | Fires for any unit of the player; register with `TriggerRegisterPlayerUnitEvent`. | 2026-11-20 | experimental |
| `WMS_EVENT_UNIT_BUFF_RECEIVED` / `_BUFF_LOST` / `_ABILITY_ADDED` / `_ABILITY_REMOVED` | unit event | Fires for the unit itself when it gains or loses a buff or ability; register with `TriggerRegisterUnitEvent`. | 2026-11-24 | experimental |
| `WMS_EVENT_PLAYER_UNIT_BUFF_RECEIVED` / `_BUFF_LOST` / `_ABILITY_ADDED` / `_ABILITY_REMOVED` | player unit event | Same four events for any unit of the player; register with `TriggerRegisterPlayerUnitEvent`. | 2026-11-24 | experimental |
| `WmsGetEventAbilityId` | `() -> integer` | Event response in those events: the rawcode of the buff or ability; 0 outside one. | 2026-11-24 | experimental |
| `WmsGetEventAbility` | `() -> ability` | Event response: the ability or buff handle, also valid in the REMOVED and LOST events. | 2026-11-24 | experimental |
| `WMS_EVENT_UNIT_ABILITY_INTERVAL` | unit event | Fires for the owner of a passive ability every N seconds; N is the per-level real field `Wmsi` (0 = off); register with `TriggerRegisterUnitEvent`. | 2026-11-24 | experimental |
| `WMS_EVENT_PLAYER_UNIT_ABILITY_INTERVAL` | player unit event | Same event for any unit of the player; register with `TriggerRegisterPlayerUnitEvent`. | 2026-11-24 | experimental |
| `Wmsi` (ability real level field) | field | Interval in seconds, passive abilities only; set with `BlzSetAbilityRealLevelField(a, ConvertAbilityRealLevelField(FourCC('Wmsi')), level0Based, seconds)`. | 2026-11-24 | experimental |
| `WmsUnitDamageTargetBySpell` | `(source, target, amount, attack, ranged, attackType, damageType, weaponType, abilityId) -> boolean` | Same as `UnitDamageTarget`, plus an ability rawcode that damage events read back with `WmsGetEventDamageAbility`. | 2026-12-07 | experimental |
| `WmsUnitDamagePointBySpell` | `(source, delay, radius, x, y, amount, attack, ranged, attackType, damageType, weaponType, abilityId) -> boolean` | Same as `UnitDamagePoint`, plus the ability rawcode; every victim carries it, also when the hit is delayed. | 2026-12-07 | experimental |
| `WmsGetEventDamageAbility` | `() -> integer` | In DAMAGING and DAMAGED events: the tagged rawcode; 0 for untagged, engine-made damage (stock abilities, buffs, attacks) and outside a damage event. | 2026-12-07 | experimental |
| `WmsIsUnitFacingUnit` | `(unit, target, coneDegrees) -> boolean` | True when the target is inside the unit's facing cone (full angle). | 2026-11-23 | experimental |
| `WmsIsUnitFacingUnitInRange` | `(unit, target, coneDegrees, range) -> boolean` | Facing cone plus centre-to-centre range (no collision size, unlike `IsUnitInRange`). | 2026-11-23 | experimental |
| `WmsIsUnitFacingPoint` | `(unit, x, y, coneDegrees) -> boolean` | Same cone test against a point. | 2026-11-23 | experimental |
| `WmsGetUnitFacingDelta` | `(unit, x, y) -> real` | Signed degrees in (-180, 180] from the unit's facing to the point; positive is left (counter-clockwise). | 2026-11-23 | experimental |
| `WmsGetUnitFacingDiffToPoint` | `(unit, x, y) -> real` | Same value as `WmsGetUnitFacingDelta`; signed degrees in (-180, 180] from the facing to the point. | 2026-11-24 | experimental |
| `WmsGetUnitFacingDiffToUnit` | `(unit, target) -> real` | Same angle towards the target unit; positive is left (counter-clockwise). | 2026-11-24 | experimental |
| `WmsAddPlayerGold` / `WmsAddPlayerLumber` | `(player, integer) -> integer` | Adds (negative spends), clamps the result to 0..2147483647, returns the change applied; HUD updates, no floating text. | 2026-11-23 | experimental |
| `WmsCanPlayerAfford` | `(player, gold, lumber) -> boolean` | True if the player holds both amounts; spends nothing; a cost of 0 or less is always covered. | 2026-11-23 | experimental |
| `WmsCreateRectCentered` | `(cx, cy, width, height) -> rect` | New rect from a centre and size; a negative, zero or NaN size becomes 0. | 2026-11-23 | experimental |
| `WmsSetRectCentered` | `(rect, cx, cy, width, height)` | Moves and resizes an existing rect the same way; null rect: no-op. | 2026-11-23 | experimental |
| `WmsGetRectWidth` / `WmsGetRectHeight` | `(rect) -> real` | Size of the rect; null rect gives 0. | 2026-11-23 | experimental |
| `WmsIsPointInRect` | `(rect, x, y) -> boolean` | Min and max edges count as inside, like `RectContainsCoords` in Blizzard.j. | 2026-11-23 | experimental |
| `WmsIsUnitInRect` | `(unit, rect) -> boolean` | Tests the unit's centre point; dead units count. Null unit or rect: false. | 2026-11-23 | experimental |
| `WmsCreateCircleRegion` | `(x, y, radius) -> region` | New region shaped as a circle; works with the normal region events and natives. | 2026-11-23 | experimental |
| `WmsSetCircleRegion` | `(region, x, y, radius)` | Moves and resizes a circle region; units standing there enter or leave at once. | 2026-11-23 | experimental |
| `WmsIsCircleRegion` | `(region) -> boolean` | True for a live circle region; false for a rect region or null. | 2026-11-23 | experimental |
| `WmsGetCircleRegionX` / `Y` / `Radius` | `(region) -> real` | Centre and radius of the circle; 0 for a rect region or null. | 2026-11-23 | experimental |
| `WmsIsPointInCircleRegion` | `(region, x, y) -> boolean` | Point test, distance to the centre at most the radius; false for a removed, rect or null region. | 2026-11-23 | experimental |
| `WmsSetUnitGeosetVisible` | `(unit, integer geosetIndex, boolean visible)` | Hides or shows one part (geoset) of the unit's current model; drawing only. | 2026-11-23 | experimental |
| `WmsIsUnitGeosetVisible` | `(unit, integer geosetIndex) -> boolean` | The flag the script set; true by default. Not a test of what is drawn. | 2026-11-23 | experimental |
| `WmsGetUnitGeosetCount` | `(unit) -> integer` | Number of geosets you can index on the unit's current model. | 2026-11-23 | experimental |
| `WmsCameraFrameUnit` | `(player, unit, distance, angleOffsetDeg, height, duration)` | Moves the camera to frame a unit once, over the duration (0 = instant). | 2026-11-23 | experimental |
| `WmsCameraFollowUnit` | `(player, unit, distance, angleOffsetDeg, height)` | Keeps the camera framed on a unit every frame until the follow ends. | 2026-11-23 | experimental |
| `WmsCameraStopFollow` | `(player)` | Ends a follow; the camera stays where it is. | 2026-11-23 | experimental |
| `WmsSetCameraLocked` | `(player, boolean)` | Locks or unlocks the player's own camera input; script camera calls still work. | 2026-11-23 | experimental |
| `WmsIsCameraLocked` | `(player) -> boolean` | The lock flag kept for that player. | 2026-11-23 | experimental |
| `WmsResetCamera` | `(player)` | Restores the map's default camera setup and ends a follow or timed pan; the target does not move. | 2026-11-23 | experimental |
| `WmsSetQuestLogHidden` | `(player, boolean)` | Hides the Quests button for that player; F9 and clicks open nothing and an open dialog closes. | 2026-11-24 | experimental |
| `WmsIsQuestLogHidden` | `(player) -> boolean` | The flag kept for that player; false for null or never set. | 2026-11-24 | experimental |
| `WmsSetMinimapHeroIcons` | `(boolean enabled)` | Shows player heroes on your minimap as small round unit icons; off by default. | 2026-12-14 | experimental |
| `WmsSetDestructableTypeOpensPathing` | `(integer destructableId, boolean flag)` | Lets a walkable destructable type open blocked terrain under its bridges; per game, default off. | 2026-11-25 | experimental |
| `WmsIsDestructableTypeOpensPathing` | `(integer destructableId) -> boolean` | The type's opt-in flag; false for unknown or non-walkable types. | 2026-11-25 | experimental |
| `WmsSetDoodadTypeWalkable` | `(integer doodadId, boolean flag)` | Gives placed doodads of the type a walk surface at model height; per game, default off. | 2026-11-25 | experimental |
| `WmsIsDoodadTypeWalkable` | `(integer doodadId) -> boolean` | The type's walkable flag; false for an unknown id. | 2026-11-25 | experimental |
| `WmsSetDoodadTypeOpensPathing` | `(integer doodadId, boolean flag)` | Lets a walkable doodad type open water, cliff and gap cells under it; default off. | 2026-11-25 | experimental |
| `WmsIsDoodadTypeOpensPathing` | `(integer doodadId) -> boolean` | The stored opt-in flag, also while the type is not walkable; false for an unknown id. | 2026-11-25 | experimental |
| `WmsAddBridgeDeck` | `(destructable, rect rampA, rect rampB) -> boolean` | Declares a walkable destructable's deck and two ramps, so units can walk over and under it. | 2026-11-26 | experimental |
| `WmsRemoveBridgeDeck` | `(destructable) -> boolean` | Removes the deck; false if the destructable has none or is null. | 2026-11-26 | experimental |
| `WmsIsBridgeDeck` | `(destructable) -> boolean` | True while a deck is declared, even if it is currently off. | 2026-11-26 | experimental |
| `WmsGetUnitPathingLayer` | `(unit) -> integer` | 1 while the unit is on a deck, else 0 (also for null). | 2026-11-26 | experimental |
| `WmsSetUnitPathingLayer` | `(unit, integer layer) -> boolean` | Puts the unit on (1) or under (0) the deck without moving it. | 2026-11-26 | experimental |
| `WmsAddDoodadBridgeDeck` | `(integer doodadId, real x, real y, rect rampA, rect rampB) -> boolean` | Declares a deck and two ramps on the placed walkable doodad near the point. | 2026-11-26 | experimental |
| `WmsRemoveDoodadBridgeDeck` | `(integer doodadId, real x, real y) -> boolean` | Removes that doodad's deck; false if there is none. | 2026-11-26 | experimental |
| `WmsIsDoodadBridgeDeck` | `(integer doodadId, real x, real y) -> boolean` | True while that doodad has a declared deck, even if it is currently off. | 2026-11-26 | experimental |
| `WmsAttachUnitToUnit` | `(unit, unit holder, string point) -> boolean` | Holds the unit at the holder's attachment point; its position follows the holder. | 2026-11-26 | experimental |
| `WmsAttachUnitToEffect` | `(unit, effect holder, string point) -> boolean` | Draws the unit at the effect's attachment point; its gameplay position does not change. | 2026-11-26 | experimental |
| `WmsDetachUnit` | `(unit)` | Releases the unit from a unit or effect holder. | 2026-11-26 | experimental |
| `WmsAttachEffectToUnit` | `(effect, unit holder, string point) -> boolean` | Moves the effect onto the unit's attachment point, like `AddSpecialEffectTarget`. | 2026-11-26 | experimental |
| `WmsAttachEffectToEffect` | `(effect, effect holder, string point) -> boolean` | Moves the effect onto another effect's attachment point. | 2026-11-26 | experimental |
| `WmsDetachEffect` | `(effect)` | Takes the effect off its holder and puts it back in the world. | 2026-11-26 | experimental |
| `WmsGetUnitAnimationCount` | `(unit) -> integer` | Number of animations on the unit's current model. | 2026-11-26 | experimental |
| `WmsGetUnitAnimationName` | `(unit, integer index) -> string` | Model name of the animation at the 0-based index. | 2026-11-26 | experimental |
| `WmsGetUnitAnimationIndex` | `(unit, string name) -> integer` | Index of the animation `SetUnitAnimation` resolves the name to, else -1. | 2026-11-26 | experimental |
| `WmsGetUnitAnimationDuration` | `(unit, string name) -> real` | Length in seconds of the named animation. | 2026-11-26 | experimental |
| `WmsGetUnitAnimationDurationByIndex` | `(unit, integer index) -> real` | Length in seconds of the animation at the index. | 2026-11-26 | experimental |
| `WmsGetEffectAnimationCount` | `(effect) -> integer` | Number of animations on the effect's model. | 2026-11-26 | experimental |
| `WmsGetEffectAnimationName` | `(effect, integer index) -> string` | Model name of the animation at the 0-based index. | 2026-11-26 | experimental |
| `WmsGetEffectAnimationIndex` | `(effect, string name) -> integer` | Index the name resolves to with the effect's sub-animations, else -1. | 2026-11-26 | experimental |
| `WmsGetEffectAnimationDuration` | `(effect, string name) -> real` | Length in seconds of the named animation. | 2026-11-26 | experimental |
| `WmsGetEffectAnimationDurationByIndex` | `(effect, integer index) -> real` | Length in seconds of the animation at the index. | 2026-11-26 | experimental |
| `WmsPlayEffectAnimationByIndex` | `(effect, integer index)` | Plays exactly that animation on the effect. | 2026-11-26 | experimental |
| `WmsSetUnitSkinKeepState` | `(unit, integer skinId)` | Like `BlzSetUnitSkin`, but keeps the unit's script look and current animation. | 2026-11-27 | experimental |
| `WmsSetUnitPortraitTexture` | `(unit, string path)` | Shows a 2D image instead of the 3D model in this unit's portrait. | 2026-11-27 | experimental |
| `WmsSetUnitTypePortraitTexture` | `(integer unitTypeId, string path)` | Same for every unit of the type without its own image. | 2026-11-27 | experimental |
| `WmsSetUnitPortraitFlipbook` | `(unit, string path, integer columns, integer rows, real framesPerSecond)` | Plays an image grid as a looping animation in this unit's portrait. | 2026-11-27 | experimental |
| `WmsSetUnitTypePortraitFlipbook` | `(integer unitTypeId, string path, integer columns, integer rows, real framesPerSecond)` | Same for every unit of the type without its own image. | 2026-11-27 | experimental |
| `WmsCreateIllusion` | `(player owner, unit source, real x, real y, real facing, real duration, real damageDealt, real damageTaken, integer hits) -> unit` | Creates an illusion of the source unit for the owner; nil if refused. | 2026-11-28 | experimental |
| `WmsSetWeatherEffectIntensity` | `(weathereffect, real intensity)` | Multiplies the effect's spawn rate and particle limit (0 to 5, default 1); does not enable it. | 2026-11-28 | experimental |
| `WmsGetWeatherEffectIntensity` | `(weathereffect) -> real` | The intensity; 0 for a null, removed or stopped effect. | 2026-11-28 | experimental |
| `WmsStartWeather` | `(rect, integer id, real intensity) -> weathereffect` | Creates an enabled weather effect on the rect; null in the same cases as `AddWeatherEffect`. | 2026-11-28 | experimental |
| `WmsStartWeatherCircle` | `(real x, real y, real radius, integer id, real intensity) -> weathereffect` | Creates an enabled effect whose particles start only inside the circle. | 2026-11-28 | experimental |
| `WmsStopWeather` | `(weathereffect)` | Creates no new particles, lets live ones finish, then removes the effect. | 2026-11-28 | experimental |
| `WmsLog` | `(string message)` | Writes one `[script] ` entry to the engine log (stdout, like Lua `print`); nothing on screen. | 2026-12-06 | experimental |
| `WmsUnitHideAbilityButton` | `(unit whichUnit, integer abilityId, boolean hidden)` | Hides the ability's command button while the ability stays usable. | 2026-12-07 | experimental |
| `WmsUnitIsAbilityButtonHidden` | `(unit whichUnit, integer abilityId) -> boolean` | Returns the flag set by `WmsUnitHideAbilityButton`. | 2026-12-07 | experimental |
| `WmsUnitHideOrderButton` | `(unit whichUnit, integer orderId, boolean hidden)` | Hides the command button that currently issues this order; the order stays usable. | 2026-12-07 | experimental |
| `WmsUnitIsOrderButtonHidden` | `(unit whichUnit, integer orderId) -> boolean` | Returns the flag set by `WmsUnitHideOrderButton`. | 2026-12-07 | experimental |
| `WmsUnitSetAbilityHiddenForReason` | `(unit whichUnit, integer abilityId, string reason, boolean hidden)` | Adds or removes a hide reason on this ability instance; hidden and unusable while any remains. | 2026-12-07 | experimental |
| `WmsUnitSetAbilityDisabledForReason` | `(unit whichUnit, integer abilityId, string reason, boolean disabled)` | Adds or removes a disable reason; the ability stays disabled while any reason remains. | 2026-12-07 | experimental |
| `WmsUnitHasAbilityHiddenReason` | `(unit whichUnit, integer abilityId, string reason) -> boolean` | True if that hide reason is set on the ability. | 2026-12-07 | experimental |
| `WmsUnitHasAbilityDisabledReason` | `(unit whichUnit, integer abilityId, string reason) -> boolean` | True if that disable reason is set on the ability. | 2026-12-07 | experimental |
| `WmsUnitClearAbilityReasons` | `(unit whichUnit, integer abilityId)` | Removes all reasons; `BlzUnitHideAbility` and `BlzUnitDisableAbility` state stays, and those never remove reasons. | 2026-12-07 | experimental |
| `WmsUnitStun` | `(unit target, real duration, unit source, integer buffId) -> boolean` | Stuns the target; false if nothing was applied. | 2026-12-07 | experimental |
| `WmsUnitRoot` | `(unit target, real duration, unit source, integer buffId) -> boolean` | Roots the target; false on flyers. | 2026-12-07 | experimental |
| `WmsUnitSilence` | `(unit target, real duration, unit source, integer buffId) -> boolean` | Silences the target and interrupts its spell cast. | 2026-12-07 | experimental |
| `WmsUnitSlow` | `(unit target, real duration, real moveSpeedReductionPercent, real attackSpeedReductionPercent, unit source, integer buffId) -> boolean` | Slows movement and attacks; 30 means 30% slower. | 2026-12-07 | experimental |
| `WmsUnitSleep` | `(unit target, real duration, unit source, integer buffId) -> boolean` | Puts the target to sleep; any damage wakes it. | 2026-12-07 | experimental |
| `WmsUnitDisarm` | `(unit target, real duration, unit source, integer buffId) -> boolean` | The target cannot attack. | 2026-12-07 | experimental |
| `WmsUnitCripple` | `(unit target, real duration, real moveSpeedReductionPercent, real attackSpeedReductionPercent, real damageReductionPercent, unit source, integer buffId) -> boolean` | Reduces move speed, attack speed and attack damage by whole percents. | 2026-12-07 | experimental |
| `WmsUnitRemoveCC` | `(unit target, integer kind) -> integer` | Removes that kind, only as added by these natives; returns the count. | 2026-12-07 | experimental |
| `WmsUnitHasCC` | `(unit target, integer kind) -> boolean` | True if the unit has that kind from any source. | 2026-12-07 | experimental |
| `WmsGetUnitCCRemaining` | `(unit target, integer kind) -> real` | Longest remaining seconds from any source; 0 without it, -1 if open-ended. | 2026-12-07 | experimental |
| `WMS_CC_STUN`, `WMS_CC_SLOW`, `WMS_CC_ROOT`, `WMS_CC_SILENCE`, `WMS_CC_SLEEP`, `WMS_CC_DISARM`, `WMS_CC_CRIPPLE` | `integer constants 1 to 7` | The `kind` values for remove, has and remaining. | 2026-12-07 | experimental |
| `WmsUnitKnockback` | `(unit whichUnit, real distance, real durationSeconds, real angleDegrees, boolean disableUnit) -> boolean` | Pushes the unit that way, slowing evenly to a stop. | 2026-12-07 | experimental |
| `WmsUnitKnockup` | `(unit whichUnit, real peakHeight, real durationSeconds, boolean disableUnit) -> boolean` | Throws the unit up in an arc that hangs at the top; lands after exactly `durationSeconds`. | 2026-12-07 | experimental |
| `WmsUnitHoldInAir` | `(unit whichUnit, real durationSeconds) -> boolean` | Freezes a knockup at its height, then the arc continues. | 2026-12-07 | experimental |
| `WmsUnitDropFromAir` | `(unit whichUnit, real durationSeconds) -> boolean` | Falls from the current height in the given time. | 2026-12-07 | experimental |
| `WmsUnitStopKnockback` | `(unit whichUnit) -> boolean` | Stops the knockback where the unit is. | 2026-12-07 | experimental |
| `WmsUnitStopKnockup` | `(unit whichUnit) -> boolean` | Lands the unit at once. | 2026-12-07 | experimental |
| `WmsGetUnitKnockbackRemaining` | `(unit whichUnit) -> real` | Seconds left; 0 without a knockback. | 2026-12-07 | experimental |
| `WmsGetUnitKnockupRemaining` | `(unit whichUnit) -> real` | Seconds until landing; 0 without a knockup, -1 if held with no end. | 2026-12-07 | experimental |
| `WmsUnitAddBonusFlat` | `(unit whichUnit, integer stat, real amountInStatUnits, real durationSeconds, string sourceTag) -> integer` | Adds a stat bonus and returns its id; 0 means refused. | 2026-12-07 | experimental |
| `WmsUnitAddBonusPercent` | `(unit whichUnit, integer stat, real percentOfBase, real durationSeconds, string sourceTag) -> integer` | Same in whole percent of the base (25 = +25%); percents add, never compound. | 2026-12-07 | experimental |
| `WmsSetBonusAmount` / `WmsSetBonusRemaining` | `(integer bonusId, real amount)` / `(integer bonusId, real durationSeconds)`, both `-> boolean` | Changes the amount, or restarts the time from now. | 2026-12-07 | experimental |
| `WmsRemoveBonus` / `WmsUnitRemoveBonusesBySource` | `(integer bonusId) -> boolean` / `(unit whichUnit, string sourceTag) -> integer` | Removes one bonus, or all with the tag and returns the count. | 2026-12-07 | experimental |
| `WmsGetBonusAmount`, `WmsIsBonusPercent`, `WmsGetBonusStat`, `WmsGetBonusUnit`, `WmsGetBonusSource`, `WmsGetBonusRemainingSeconds` | `(integer bonusId) -> real, boolean, integer, unit, string, real` | Reads one bonus; remaining seconds are -1 for a permanent one. | 2026-12-07 | experimental |
| `WmsGetUnitStatBase` / `WmsGetUnitStatBonus` / `WmsGetUnitStatValue` | `(unit whichUnit, integer stat) -> real` | The percent base, value minus base, and the current value. | 2026-12-07 | experimental |
| `WmsGetUnitBonusCount` / `WmsGetUnitBonusAt` | `(unit whichUnit) -> integer` / `(unit whichUnit, integer zeroBasedIndex) -> integer` | Counts the bonuses; returns the id at a position, oldest first. | 2026-12-07 | experimental |
| `WMS_STAT_*` | `integer` 1 to 36 | The stat kinds, listed below. | 2026-12-07 | experimental |
| `WmsIsEventDamageCritical` | `() -> boolean` | In a DAMAGED event: this hit was a critical from a stat bonus. | 2026-12-07 | experimental |
| `WmsFrameSetSpriteRotation` | `(framehandle frame, real yawDegrees, real pitchDegrees, real rollDegrees)` | Turns the model in a SPRITE frame about its origin ([details](#sprite-frame-models)). | 2026-12-07 | experimental |
| `WmsFrameSetSpriteModelScale` | `(framehandle frame, real scaleFactor)` | Multiplies the model's size on top of the other scaling; default 1. | 2026-12-07 | experimental |
| `WmsFrameSetSpriteOffset` | `(framehandle frame, real offsetX, real offsetY)` | Moves the model from the frame's bottom left (x right, y up). | 2026-12-07 | experimental |
| `WmsFrameSetSpriteAnimationByName` | `(framehandle frame, string animationName, boolean looping) -> boolean` | Plays a sequence by name or animation words; false if the model has no match. | 2026-12-07 | experimental |
| `WmsFrameSetSpriteAnimationByIndex` | `(framehandle frame, integer sequenceIndex, boolean looping) -> boolean` | Plays the sequence with this 0-based index; false for a bad index. | 2026-12-07 | experimental |
| `WmsGetWindowFrame` | `() -> framehandle` | Empty frame covering the whole window, for placing frames outside the 4:3 box ([details](#window-edges)). | 2026-12-08 | experimental |
| `WmsGetWindowLeftFrameX` | `() -> real` | The window's left edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsGetWindowRightFrameX` | `() -> real` | The window's right edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsGetWindowBottomFrameY` | `() -> real` | The window's bottom edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsGetWindowTopFrameY` | `() -> real` | The window's top edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsFrameSetTextScrollable` | `(framehandle frame, boolean scrollable) -> boolean` | Makes a script TEXT frame wrap, clip and scroll ([details](#scrollable-text-frames)). | 2026-12-08 | experimental |
| `WmsFrameSetTextScrollFraction` | `(framehandle frame, real scrollFraction)` | Scrolls to a position from 0 (top) to 1 (bottom), on this client. | 2026-12-08 | experimental |
| `WmsFrameGetTextScrollFraction` | `(framehandle frame) -> real` | The scroll position on this client; 0 if the text fits or cannot scroll. | 2026-12-08 | experimental |
| `WmsFrameSetTextScrollBarTexture` | `(framehandle frame, string trackTexturePath, string thumbTexturePath, real widthInFrameUnits) -> boolean` | Sets the scrollbar textures and width; width 0 hides the bar. | 2026-12-08 | experimental |
| `WmsFrameGetLeftFrameX` | `(framehandle frame) -> real` | The frame's laid-out left edge in frame units, on this client ([details](#frame-queries)). | 2026-12-08 | experimental |
| `WmsFrameGetRightFrameX` | `(framehandle frame) -> real` | The frame's laid-out right edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsFrameGetBottomFrameY` | `(framehandle frame) -> real` | The frame's laid-out bottom edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsFrameGetTopFrameY` | `(framehandle frame) -> real` | The frame's laid-out top edge in frame units, on this client. | 2026-12-08 | experimental |
| `WmsFrameIsShown` | `(framehandle frame) -> boolean` | True when the frame and all its parents are visible. | 2026-12-08 | experimental |
| `WmsFrameGetHiddenAncestor` | `(framehandle frame) -> framehandle` | The nearest hidden frame, from the frame itself upwards; nil if none. | 2026-12-08 | experimental |
| `WmsFrameGetUnplacedAncestor` | `(framehandle frame) -> framehandle` | The nearest frame, itself upwards, left without points by a script; nil if none. | 2026-12-08 | experimental |
| `WmsFrameFit` | `(framehandle frame, framehandle target, integer fitMode) -> boolean` | Places a frame into the visible rect of another and keeps it there ([details](#frame-fit)). | 2026-12-13 | experimental |
| `WmsFrameGetVisibleLeftFrameX` | `(framehandle frame) -> real` | Left edge of the visible rect, in frame units. | 2026-12-13 | experimental |
| `WmsFrameGetVisibleRightFrameX` | `(framehandle frame) -> real` | Right edge of the visible rect. | 2026-12-13 | experimental |
| `WmsFrameGetVisibleBottomFrameY` | `(framehandle frame) -> real` | Bottom edge of the visible rect. | 2026-12-13 | experimental |
| `WmsFrameGetVisibleTopFrameY` | `(framehandle frame) -> real` | Top edge of the visible rect. | 2026-12-13 | experimental |
| `WmsFrameSetScriptPlaced` | `(framehandle frame, boolean placed) -> boolean` | Stops the engine from moving or resizing the frame on its own ([details](#frame-fit)). | 2026-12-13 | experimental |
| `WmsAddTether` | `(unit source, string sourceAttach, unit target, string targetAttach, string texturePath, real width) -> lightning` | Draws a swaying string between attachment points of two units; drawing only. | 2026-12-10 | experimental |
| `WmsSetTetherCurve` | `(lightning, real bendFraction, real swayDistance) -> nothing` | Sets a tether's bow and wave; 0, 0 is straight. | 2026-12-10 | experimental |
| `WmsShowTextAtUnit` | `(unit whichUnit, string text, integer colorArgb, real fontSizeGui, real riseSpeedGui, real durationSeconds, player onlyForPlayer) -> texttag` | Shows centred floating text that follows the unit, hidden while the unit is not drawn; drawing only. | 2026-12-11 | experimental |
| `WmsShowTextAtPoint` | `(real x, real y, real zOffsetWorld, string text, integer colorArgb, real fontSizeGui, real riseSpeedGui, real durationSeconds, player onlyForPlayer) -> texttag` | Shows centred floating text at a map point; drawing only. | 2026-12-11 | experimental |
| `WmsIsPointPathable` | `(real x, real y, pathingtype whichType) -> boolean` | True when the point is pathable for the type now; units are not counted. | 2026-12-11 | experimental |
| `WmsCanUnitStandAt` | `(unit whichUnit, real x, real y) -> boolean` | True when the unit could stand at the point now, other units included. | 2026-12-11 | experimental |
| `WmsFrameGetTextWidth` | `(framehandle frame) -> real` | Width of the wrapped text in frame units. | 2026-12-08 | experimental |
| `WmsFrameGetTextHeight` | `(framehandle frame) -> real` | Height of the whole wrapped text, cut-off lines included. | 2026-12-08 | experimental |
| `WmsFrameHasTexture` | `(framehandle frame) -> boolean` | True when a texture is set on a TEXTURE, BACKDROP or status bar frame. | 2026-12-08 | experimental |
| `WmsFrameSetFontHeight` | `(framehandle frame, real fontHeightInFrameUnits)` | Changes the font height of a text frame and keeps the typeface. | 2026-12-08 | experimental |
| `WmsSetSunLightTint` | `(real redMultiplier, real greenMultiplier, real blueMultiplier, real fadeSeconds)` | Multiplies the day/night model's sun colour ([details](#lighting)). | 2026-12-12 | experimental |
| `WmsSetAmbientLightTint` | `(real redMultiplier, real greenMultiplier, real blueMultiplier, real fadeSeconds)` | Multiplies the day/night model's ambient colour. | 2026-12-12 | experimental |
| `WmsResetGlobalLight` | `(real fadeSeconds)` | Fades both tints back to 1. | 2026-12-12 | experimental |
| `WmsCreateLightZoneCircle` | `(real centerXWorldUnits, real centerYWorldUnits, real radiusWorldUnits, real edgeWidthWorldUnits, real redMultiplier, real greenMultiplier, real blueMultiplier, real redAddedFraction, real greenAddedFraction, real blueAddedFraction, real fadeInSeconds) -> integer` | Creates a round light zone and returns its id, or 0 ([details](#lighting)). | 2026-12-12 | experimental |
| `WmsCreateLightZoneRect` | `(real minXWorldUnits, real minYWorldUnits, real maxXWorldUnits, real maxYWorldUnits, real edgeWidthWorldUnits, real redMultiplier, real greenMultiplier, real blueMultiplier, real redAddedFraction, real greenAddedFraction, real blueAddedFraction, real fadeInSeconds) -> integer` | Creates a rectangular light zone and returns its id, or 0. | 2026-12-12 | experimental |
| `WmsSetLightZoneColor` | `(integer zoneId, real redMultiplier, real greenMultiplier, real blueMultiplier, real redAddedFraction, real greenAddedFraction, real blueAddedFraction, real fadeSeconds) -> boolean` | Fades a zone to new values; false for an unusable id. | 2026-12-12 | experimental |
| `WmsMoveLightZone` | `(integer zoneId, real centerXWorldUnits, real centerYWorldUnits) -> boolean` | Moves a zone's centre at once; a rectangle keeps its size. | 2026-12-12 | experimental |
| `WmsDestroyLightZone` | `(integer zoneId, real fadeOutSeconds) -> boolean` | Fades a zone out and removes it; false for an unusable id. | 2026-12-12 | experimental |
| `WmsDestroyAllLightZones` | `(real fadeOutSeconds)` | Fades out and removes every zone. | 2026-12-12 | experimental |
| `WmsRaiseTerrain` | `(real x, real y, real radius, real edgeWidth, real height, real durationSeconds) -> terraindeformation` | Raises a flat plateau (negative height lowers) that stays until stopped. | 2026-12-12 | experimental |
| `WmsShakeTerrain` | `(real x, real y, real radius, real amplitude, real durationSeconds) -> terraindeformation` | Shakes the ground up and down for a time, then leaves it unchanged. | 2026-12-12 | experimental |
| `WmsCreateVisionBlockerCircle` | `(real x, real y, real radius, integer blockMode, real durationSeconds) -> integer` | Creates a circle zone and returns its id, 0 if refused; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsCreateVisionBlockerRect` | `(real minX, real minY, real maxX, real maxY, integer blockMode, real durationSeconds) -> integer` | Creates a rectangle zone and returns its id, 0 if refused; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsSetVisionBlockerCircle` | `(integer id, real x, real y, real radius) -> boolean` | Reshapes a zone into this circle; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsSetVisionBlockerRect` | `(integer id, real minX, real minY, real maxX, real maxY) -> boolean` | Reshapes a zone into this rectangle; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsMoveVisionBlocker` | `(integer id, real x, real y) -> boolean` | Moves a zone's centre and keeps its size; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsSetVisionBlockerPlayerExempt` | `(integer id, player whichPlayer, boolean exempt) -> boolean` | Makes one player's vision ignore the zone, or stop ignoring it; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsDestroyVisionBlocker` | `(integer id) -> boolean` | Removes a zone; see [Vision blockers](#vision-blockers). | 2026-12-12 | experimental |
| `WmsCreateMultiboard` | `(table def) -> multiboard` (Lua only) | Builds a multiboard from one table and returns it; see [Multiboards](#multiboards). | 2026-12-12 | experimental |
| `WmsMultiboardSetCell` | `(multiboard board, integer row, integer column, string text, string icon, real widthFrameUnits) -> boolean` | Changes one cell without an item handle; row and column count from 1. | 2026-12-12 | experimental |
| `WmsSetUnitInventorySize` | `(unit whichUnit, integer slots) -> boolean` | Sets the unit's inventory slot count, 0 to 36; see [Inventory slots](#inventory-slots). | 2026-12-13 | experimental |
| `WmsSetUnitInventoryMoveUp` | `(unit whichUnit, boolean enabled) -> boolean` | Turns move-up of hidden items on or off for one unit; see [Inventory slots](#inventory-slots). | 2026-12-13 | experimental |
| `WmsIsUnitInventoryMoveUp` | `(unit whichUnit) -> boolean` | True when move-up is on for the unit. | 2026-12-13 | experimental |
| `WmsSetUnitMaxMoveSpeed` | `(unit whichUnit, real unitsPerSecond)` | Caps the unit's final move speed; see [Move speed limits](#move-speed-limits). | 2026-12-13 | experimental |
| `WmsSetUnitMinMoveSpeed` | `(unit whichUnit, real unitsPerSecond)` | Floors the unit's final move speed; see [Move speed limits](#move-speed-limits). | 2026-12-13 | experimental |
| `WmsGetUnitMaxMoveSpeed` | `(unit whichUnit) -> real` | The script maximum; 0 when none. | 2026-12-13 | experimental |
| `WmsGetUnitMinMoveSpeed` | `(unit whichUnit) -> real` | The script minimum; 0 when none. | 2026-12-13 | experimental |
| `WmsGetApiLevel` | `() -> integer` | The API level the map runs with, 0 when none is declared; see [API level](#api-level). | 2026-12-13 | experimental |
| `WmsGetEngineApiLevel` | `() -> integer` | The newest API level this engine supports; see [API level](#api-level). | 2026-12-13 | experimental |

Details for stat bonuses:

- `WMS_STAT_` 1 to 12: `DAMAGE`, `ARMOR`, `MAX_HP`, `MAX_MANA`, `HP_REGEN`, `MANA_REGEN`, `ATTACK_SPEED` (percent only), `MOVE_SPEED`, `STRENGTH`, `AGILITY`, `INTELLIGENCE`, `SIGHT_RANGE`.
- 13 to 16, flat only, whole percent: `MAGIC_RESISTANCE`, `CRIT_CHANCE`, `CRIT_DAMAGE` (150 = x2.5), `EVASION`. Their stat value counts only `Wms` bonuses.
- 17 and 18, flat only, whole percent: `LIFE_STEAL`, `COOLDOWN_REDUCTION`. Their stat value counts only `Wms` bonuses.
- 19 to 22, flat only: `MISS_CHANCE`, `DAMAGE_BLOCK` (life points), `DAMAGE_REDUCTION`, `SPELL_POWER`; the others are whole percent. Their stat value counts only `Wms` bonuses.
- 23 and 24, flat only, whole percent: `SPELL_LIFE_STEAL`, `HEALING_RECEIVED`. Their stat value counts only `Wms` bonuses.
- 25, flat only, whole percent: `TENACITY`. Its stat value counts only `Wms` bonuses.
- 26 to 30, flat only: `MANA_COST_REDUCTION`, `ATTACK_RANGE`, `CAST_RANGE`, `XP_GAIN`, `GOLD_BOUNTY`; ranges are distance units, the others percent. Their stat value counts only `Wms` bonuses.
- 31 and 32, flat only: `CLEAVE` (percent), `CLEAVE_RADIUS` (distance units, base 200). `CLEAVE` counts only `Wms` bonuses; the radius value is the whole radius.
- 33 to 36, flat only: `ARMOR_PENETRATION_PERCENT`, `ARMOR_PENETRATION_POINTS`, `MAGIC_PENETRATION_PERCENT`, `MAGIC_PENETRATION_POINTS`. Their stat value counts only `Wms` bonuses.
- Penetration (of the damage source): percent first (total 0 to 100), then points (at least 0); armor or magic resistance never drops below 0.
- Penetration ignores negative armor or resistance and ability reductions; it works with and without the [simplified damage system](#simplified-damage-system).
- Cleave: the unit's own melee attacks that hit a unit; enemies near the attacked unit that the attack may target. Not the attacked unit, allies or illusion attackers.
- Cleave takes its percent of the damage dealt, after the attacked unit's armor; each splash target's armor and attack-type ratio reduce it again (no ratio in the simplified damage system).
- Cleave splash is not an attack: no further cleave, critical, life steal or spell power. Bonuses add, total at least 0; it stacks with Cleaving Attack.
- Tenacity (of the unit under crowd control): bonuses multiply (20 and 20 = 36); negative lengthens, at most 1000 times; 100 still lands for one tick.
- Tenacity shortens timed `Wms` crowd control and timed hostile buffs that stun, slow, root, silence, sleep, disarm or cripple (the whole buff), with any buff id.
- Hostile: engine stuns, Thunder Clap slows, Ensnare, Polymorph; ability-builder buffs on non-allies; else buffs classed negative. Never an ability-builder buff on its own caster, or `Wms` crowd control whose source is the unit itself.
- Tenacity does not change knockback, knockup, auras, endless crowd control, buffs that are not hostile, or crowd control already running.
- A `CreateTimedBuff` buff without a caster is hostile only if classed negative, so a custom buff id is not shortened.
- Spell life steal (of the damage source): heals from the life its spell damage removes (as spell power defines it), also from allies and mechanical units; not from buildings or self damage. Bonuses add.
- Healing received (of the healed unit): bonuses add, total at least -100. Changes healing by spells, items, life steal, `HealUnit` and positive regeneration.
- Healing received does not change degeneration, `SetWidgetLife`, `SetUnitState`, max life changes, revive, resurrection, repair, construction or negative damage.
- A Moon Well's mana cost still follows the heal before healing received.
- Miss chance: the unit's own auto attacks only. Bonuses (each 0 to 100) multiply (50 and 50 = 75); artillery and splash misses deal the reduced miss damage.
- Damage block: taken off each auto attack hit, not spells or script damage. Bonuses add; total at least 0.
- Damage reduction: all damage taken. Bonuses multiply (20 and 20 = 36); negative amplifies. Applied after armor and resistance, before block and criticals.
- Spell power: bonuses add, total at least -100. Boosts positive non-`DAMAGE_TYPE_NORMAL` damage to another unit, whatever the attack flag, before `DAMAGING`.
- Spell power never boosts engine attacks, splash, bounce, cleave or thorns. Bladestorm deals `NORMAL` damage, so it is not boosted.
- Spell power boosts Holy Light, Death Coil and ability-builder heals; not potions, items, regeneration, life steal, `HealUnit` or `SetWidgetLife`.
- Life steal heals from the life that attack hits remove (no overkill; splash: primary target only), not from spells or `UnitDamageTarget`. Bonuses add.
- No life steal from buildings, mechanical units or allies, from magic immune units where game data blocks leech, or for illusions.
- Cooldown reduction multiplies (20 and 20 = 36); negative values lengthen. It applies when a cooldown starts; running cooldowns do not change.
- `BlzStartUnitAbilityCooldown` and `StartUnitAbilityCooldown` are not reduced; `BlzGetAbilityCooldown` and tooltips show the unreduced value.
- A duration of 0 or less is permanent. Timed bonuses end at death; permanent ones stay through revive, morph and level-up.
- The same non-empty tag, stat and form replaces the old bonus (new id). An empty tag never replaces and removes nothing.
- Id 0: null, removed or illusion unit, timed bonus on a dead unit, unknown stat, hero stat on a non-hero.
- A max life or max mana bonus keeps the current percentage. Move speed bonuses have no upper limit unless [a script maximum](#move-speed-limits) is set.
- Resistance reduces spell and magic attack types (simplified damage system: all magic damage), at most 100; a negative total amplifies.
- Criticals: auto attack hits on enemy non-buildings only (never a miss or `UnitDamageTarget`), applied after shields, reductions and block. Needs chance and damage above 0.
- Evasion rolls only for the primary target, not splash or cleave; no attack is marked never-miss.
- Mana cost reduction: spells and item abilities, also per-second drains. Bonuses multiply (20 and 20 = 36); negative raises the cost.
- The command card shows the reduced cost; `BlzGetAbilityManaCost` and `BlzGetUnitAbilityManaCost` stay base. `SetUnitState`, burn by others and training costs are unchanged.
- Attack range: ranged attacks only; melee gets no bonus. Bonuses add, range at least 16; a positive total also widens auto-acquire.
- Cast range: target and point spells, items included. Bonuses add, range at least 0. Areas, auras, projectile travel, harvest, repair and item handling are unchanged.
- Cast range also leaves Eat Tree, Entangle Gold Mine and partner abilities unchanged. An acquire range of 0 stays 0.
- Weapon field, acquire range and cast range getters return base values.
- XP gain: heroes only, from kills; each receiving hero uses its own bonus. Not `AddHeroXP`, `SetHeroXP`, `SetHeroLevel` or tomes. Total at least -100.
- Gold bounty: the killer's bonus, rounded down, total at least -100. A removed killer gets the base bounty; lumber bounty is unchanged.

```lua
local id = WmsUnitAddBonusPercent(u, WMS_STAT_ATTACK_SPEED, 25.0, 10.0, "haste")
```

Details for ability interval events:
- Passive abilities only (built-in passives, auras, ability-builder passives). Handlers use `GetTriggerUnit`, `GetTriggerPlayer`, `WmsGetEventAbilityId`, `WmsGetEventAbility`.
- The first event comes one interval after the ability becomes active. Read the field back with `BlzGetAbilityRealLevelField`. Not a JASS constant: use `ConvertAbilityRealLevelField(FourCC('Wmsi'))`.
- No events while the ability is disabled, or the unit is dead, under construction, upgrading or an entangled gold mine; the timer restarts after those gaps. A paused unit or a script-hidden ability keeps firing.
- At most one event per tick, no catch-up. The interval rounds to the nearest tick (50 ms), minimum 1 tick; 0 turns it off.
- A level change keeps the phase and re-reads the interval; a morph keeps the timer of kept abilities. Setting only `Wmsi` does not re-run the ability's level-change code.
- No ability-JSON option for the interval yet.

```lua
BlzSetAbilityRealLevelField(abil, ConvertAbilityRealLevelField(FourCC('Wmsi')), 0, 2.0)
```

Details for the quest log:
- The flag is stored for every player; only the local player's HUD changes. `FlashQuestDialogButton` and `ForceQuestDialogUpdate` do not open the dialog while hidden. Null player: no-op.
- Un-hiding shows the button again in its `QuestSetEnabled` state. If the map hid the button with `BlzFrameSetVisible`, un-hiding shows it anyway.
- `BlzFrameSetVisible(button, true)` while hidden shows the button, but it stays unclickable.

Details for terrain opening:
- Applies at once to existing destructables of the type (pre-placed or script-created) and to later ones. `false` closes the cells again.
- Cells under non-black pixels of the alive pathing texture become walkable, swimmable, buildable and flyable. Rails and other overlays then block on top.
- Open only while alive and shown: kill, hide and remove close; revive and show reopen. Overlapping bridges keep a cell open while any covers it.
- Never opens cells outside the playable area or boundary cells. Units on closing cells stay alive and in place; a later move order walks them off.
- Non-walkable type: no effect, one warning per type. Unknown id: no effect, a warning on every call.
- Tree-bridge types with swapped textures never become walkable over water.
- For one tick after `RemoveDestructable`, the removed bridge's destroyed-state blocking still applies.

```lua
local bridgeId = FourCC('B000') -- your walkable destructable type
WmsSetDestructableTypeOpensPathing(bridgeId, true)
print(WmsIsDestructableTypeOpensPathing(bridgeId)) --> true
```

Details for walkable doodads:
- Applies to already placed plain doodads. Terrain (cliff-type) doodads are not supported: the call is stored and has no effect.
- Turning walkable off removes the surfaces and leaves units where they are; a unit over water drops to the bed.
- A doodad whose model file is missing gets no walk surface, but opening and deck declaring still work on it.
- Opening works only while the type is walkable. Blocking pixels, such as rails, still block, except under a declared doodad deck.
- A type without a pathing texture (`none`, `_`, empty or a missing file) opens nothing. An unknown id is logged once per id per game.
- The Doodads.slk `walkable` column has no effect, as in Warcraft III.
- Height comes from each player's model files, as for walkable destructables. There is one height per point.
- Many surfaces stacked on one point are slow: about 68 µs per height lookup with 2000 stacked, under 1 µs spread out.
- Not yet checked in game: items, effects, projectiles, clicks on a doodad walk surface, tilted or unevenly scaled doodads on slopes.

```lua
local deckId = FourCC('D000') -- your doodad type; call from main() or later
WmsSetDoodadTypeWalkable(deckId, true)
WmsSetDoodadTypeOpensPathing(deckId, true)
```

Details for bridge decks (declaring):
- The deck is the cells under pathing texture pixels that are neither black nor red. Ramps are the cells centred in each rect.
- Needs two separate ramps touching the deck, each at least 2 cells (64 units) deep.
- A ramp fits a unit when `2 * collision size <= 32 * depth in cells`: up to 32 needs 2 cells, 40 or 48 need 3, 56 needs 4.
- Deck cells are walkable on top, even over water. Ramp cells and the space under the deck use the terrain's pathing.
- Decks may not share cells or touch another deck; two decks' ramps may touch each other.
- False plus a log line: destructable null, removed, not walkable, already declared or without deck pixels.
- Also false and logged: a ramp null, empty or off the map, a broken deck rule, or a building on deck, ramp or rails.

Details for bridge decks (in play):
- Walking units change layer only at the ramps. A clicked or script point order onto a deck cell targets the top of the deck.
- Units on the deck do not collide with units under it.
- New units on a deck cell start on the deck. Moves over 256 onto it land on top; shorter ones follow the walking rule.
- Flyers and ships ignore layers.
- The deck is off while the destructable is dead or hidden; revive and show bring it back. `RemoveDestructable` removes it.
- When it goes off, units on it drop to the ground alive where they are, even over water.
- On return it lifts only the units it dropped that have not moved or died. The first activation lifts every ground unit on its deck cells.
- A deck that cannot come back (building or other deck in the way) stays off until the next revive or show.
- `WmsSetUnitPathingLayer` returns false for null, flyers, ships, structures, 1 off a deck cell, or while no deck is active.
- Layer numbers other than 0 and 1 return false and are logged.
- A unit under an active deck stands on the ground, hidden by the bridge model. Its health bar shows through, its selection circle does not.
- Ramps must reach where the model meets the ground; short ramps make ground units sink into the slope, then jump up.
- Model ends that miss the ground cause height jumps at the deck ends: about 195 on a stock bridge at flat-ground height.
- Projectiles launch from the height of the unit at the launch point, also bounces and Storm Bolt.
- Removing the deck declaration turns the bridge back into an ordinary single-level walkable surface.

Limits while a deck is active:
- Build orders are refused on deck, ramp and rail cells. Buildings made with `CreateUnit` are still allowed there.
- Ancients cannot root where their footprint covers a deck or ramp cell.
- Items created, moved, dropped or already lying on deck or ramp cells go to the nearest spot off them. An item moved onto the rails is drawn on top of the bridge, but only a ground-level unit can pick it up.
- Destructable rails no longer block walking underneath, but still block building and, on vision-blocking bridges, sight.
- On bridges pre-placed over water or cliffs in the World Editor, the terrain pathing under the deck is lost.
- Units with collision size 40 or more can get stranded on 2-cell ramps when created or teleported onto a deck.
- A portrait click on a unit sends a plain point, so on a two-layer point the deck wins.

Details for orders and actions across levels:
- Patrol and guard return points keep the unit's level.
- Orders on a unit walk to its level and track changes. A follower is with its target only where they could touch.
- Melee attacks (instant attacks up to range 128 included) need the same level.
- So do item pickup, give, drop and pawn, repair, building, gold-mine harvest and returning resources.
- So do load, unload, way gates, shop service and unit merging.
- Ranged attacks, spells, auras, area effects, script natives and tree harvest ignore levels.
- Auto-acquire and retaliation prefer a touchable target at equal priority. Units that cannot walk skip untouchable ones.
- A target that cannot be reached is given up like any unreachable target.
- Clicking picks the nearest unit hit; a declared bridge never hides a unit from clicks.

Details for doodad decks:
- The doodad is the placed plain doodad of that type nearest to the point, within 128; a tie takes the first placed.
- The type must be walkable (`WmsSetDoodadTypeWalkable`). Terrain (cliff-type) doodads are not supported.
- Deck, ramp, deck-to-deck, failure and limit rules are the same as for destructable decks.
- Add also returns false and logs for an unknown type, no doodad near the point or no pathing texture.
- Turning the type walkable off drops units to the ground alive and keeps the declaration.
- Turning it on brings the deck back and lifts only the dropped units that have not moved or died.
- A deck that cannot come back stays off until the type is switched off and on again.
- While the deck is on, rails stop blocking walking only over dry, level ground without ramps.
- A rail cell stays blocked if its 128 tile has any water (also shallow, so shores), a ramp or two cliff levels.
- Rails outside the playable area also stay blocked. Rail cells always stay unbuildable.
- `WmsSetDoodadTypeOpensPathing` still opens the whole pathing texture, water and cliffs included.

```lua
-- bridge: a walkable destructable; westRamp, eastRamp: rects over its two ends
if WmsAddBridgeDeck(bridge, westRamp, eastRamp) then
    local u = CreateUnit(Player(0), FourCC('hfoo'), GetWidgetX(bridge), GetWidgetY(bridge), 0)
    print(WmsGetUnitPathingLayer(u))    --> 1 if that point is a deck cell
    WmsSetUnitPathingLayer(u, 0)        -- now under the deck
end

-- doodad deck: x, y at (or within 128 of) a placed doodad of your type
local deckId = FourCC('D000')
WmsSetDoodadTypeWalkable(deckId, true)
print(WmsAddDoodadBridgeDeck(deckId, x, y, westRamp2, eastRamp2))
WmsSetDoodadTypeWalkable(deckId, false) -- deck off, still declared
print(WmsIsDoodadBridgeDeck(deckId, x, y)) --> true if the Add succeeded
```

Details for attaching:
- Point names match as in `AddSpecialEffectTarget`, including its fallback; nil means origin. Null handles never raise an error.
- Warcraft III has none of these natives.

Details for units held by units:
- Drawn at the point, moving with it; facing, scale and animation stay the unit's own, and fly height does not affect drawing.
- Selection circle, health bar and clicks follow the drawn unit.
- Gameplay x, y follow the topmost holder every tick, overriding script moves; deck layer follows the holder and region events fire.
- The held unit has no collision and cannot walk. It can attack and cast; a move order is kept and resumes.
- It stays targetable at its gameplay position. Its projectiles start there; projectiles aimed at it fly to the drawn height.
- Chains work, and attaching a held unit again changes holder and point.
- False for cycles, itself, a held building, a dead or hidden holder, a dead unit, or either unit inside a transport.

Details for releasing a unit held by a unit:
- Released by `WmsDetachUnit`, death or removal of either unit, a hidden or loaded holder, or the held unit loading or becoming a building.
- On death the release happens before death triggers run. A dead, loaded or removed held unit is not moved.
- Otherwise it goes to the nearest standable spot by the holder, on the holder's layer first, kept inside the map.
- If there is none, it goes near the spot where it was grabbed, else onto that spot.
- Carrying a unit across cliffs or rivers and dropping it therefore works. Pause and stun are not changed.

Details for units held by effects:
- Drawing only: set the gameplay position from the script.
- True for any living unit that is not a building or in a transport, even with a null or broken effect (drawn normally).
- The call also releases the unit from a unit holder, placed as on any release.

Details for attached effects:
- The effect inherits the point's rotation and scale; position, orientation and alpha natives do nothing while it is attached.
- `WmsDetachEffect`, or destroying the holder effect, returns it to its earlier point, else to the former holder's x, y.
- False for a null, destroyed or model-less effect or holder effect, a null or removed holder unit, itself or a cycle.
- The results of `WmsAttachEffectToUnit` and `WmsAttachEffectToEffect` differ per player: do not branch gameplay on them.
- A holder unit that changes model (skin, morph, Polymorph) keeps attached effects and held units on the matching point, else origin.
- A later model that has the point gets them back there. Reforged behaviour is not confirmed.
- A destroyed effect whose holder unit was removed is freed on the next frame; `WmsDetachEffect` then cannot bring its death back.

```lua
if WmsAttachUnitToUnit(victim, carrier, "hand right") then
    -- later: drop the victim next to the carrier
    WmsDetachUnit(victim)
end
```

Details for animation queries:

- Index is 0-based, as in `SetUnitAnimationByIndex`. Lengths are at speed 1, ignoring attack speed, blend time and time scale.
- Bad input reads 0, "" or -1; an invalid play does nothing. The getters change nothing playing.
- Units: dead, hidden, loaded and off-screen units answer, also right after a morph or skin change. Removed units read 0, even in removal handlers.
- Units: names resolve with the unit's animation tags and spell fallback. Effects use their sub-animations, without the spell fallback.
- A nil, unknown or unmatched name gives -1, although `SetUnitAnimation` may still play an untagged animation for an unknown name.
- Several variants: the lowest index is read (maybe a rare variant), with no random draw. Play that index to match the length.
- Effects: null, placeholder and freed effects read empty. Living effects whose holder unit was removed still answer.
- `WmsPlayEffectAnimationByIndex` follows `BlzPlaySpecialEffect`: Stand and Walk repeat; others play once, then Stand or hold.
- On a destroyed effect that is still there, the played animation runs, then the effect leaves.
- Values match across players only with identical model files; per-player paths, skins or data can desync gameplay timed from them.

```lua
local index = WmsGetUnitAnimationIndex(u, "attack")
if index >= 0 then
    SetUnitAnimationByIndex(u, index)
    local seconds = WmsGetUnitAnimationDurationByIndex(u, index)
end
```

Details for `WmsSetUnitSkinKeepState`:

- Kept: `SetUnitScale` scale, vertex colour, `SetUnitColor`, `SetUnitTimeScale`, animation properties, look-at, current animation and queue.
- Not kept: `SetUnitBlendTime` and the position inside the animation. `BlzSetUnitSkin` resets are unchanged.
- A null unit, an unknown skin id or the current skin id does nothing.

```lua
WmsSetUnitSkinKeepState(u, FourCC("hkni"))
```

Details for illusions (arguments):

- Returns nil for a nil owner, a nil, dead or removed source, a structure, or a NaN or infinite `x` or `y`.
- A position off the map is moved onto it.
- `duration` 0, negative or NaN: permanent.
- `damageDealt` and `damageTaken` are factors: negative or NaN counts as 0, the maximum is 1000000.
- Warcraft III's item illusion values, for reference: dealt 0, taken 2, duration 60.
- `hits` above 0: that many hits kill the illusion. 0 or less: no limit.

Details for illusions (damage):

- A hit is damage still above 0 after armor, `DAMAGING` changes and the source's dealt factor, before the taken factor.
- Both factors apply before `DAMAGED`. The dealt factor also scales damage to destructables and items.
- Cleave, life steal and similar effects after a hit use the amount without the taken factor.
- A `DAMAGED` handler that sets the damage also sets the amount those effects use.

Details for illusions (what is copied):

- Type, skin, name, hero proper name, level, XP, stats, current life and mana; no level-up events.
- Items: a copy of each item in the same slot, with type and charges. Each copy is a new item handle.
- Learned hero skills: display-only icons at the source's level. No skill points.
- Items and skills are a snapshot: later changes on the source do not reach the illusion.

Details for illusions (limits):

- Counts as summoned. The summon events fire last, with the source as summoning unit.
- Uses and gives no food; no hero limit, hero button, altar revive or tech count. It cannot be revived.
- Keeps only basic abilities and item stat bonuses: it cannot cast, learn skills, build, repair or harvest. Heroes gain no XP.
- Cannot pick up, buy, use, drop or give items, be a shop patron or be sacrificed.
- Item stat bonuses: damage, armor, attributes, life, mana, attack speed, move speed, mana regeneration and sight.
- Gives no aura but receives auras. Friendly autocasts skip it.
- `UnitAddItem` returns false, `UnitAddItemById` and `UnitAddItemToSlotById` return nil.
- `UnitAddAbility` returns false for any ability an illusion cannot keep.
- A morph keeps it an illusion. `IsUnitIllusion` returns true for it.

Details for illusions (death and look):

- Death or expiry shows the pop effect and removes the unit: no corpse. Death events fire.
- The killer gets no bounty and no XP.
- A paused illusion does not expire, but its end time does not move.
- The owner, allies (the viewer's `IsUnitAlly`) and observers see a blue tint, also in the portrait; enemies see none.
- Hex does not kill an illusion.

```lua
-- 60 s, deals no damage, takes double, no hit limit
local copy = WmsCreateIllusion(GetOwningPlayer(u), u, GetUnitX(u), GetUnitY(u), GetUnitFacing(u), 60, 0, 2, 0)
```

Details for crowd control:

- No target check: untargetable, magic immune and invulnerable units are affected, and hero durations are not reduced.
- False for a nil, dead or removed target. `source` may be nil; an enemy source starts combat unless the target is invulnerable.
- A buff with the same buff id is replaced. Buff id 0 uses `BPSE` (stun), `Bslo` (slow), `Beng` (root), `BNsi` (silence), `BUsl` (sleep), `BNdh` (disarm), `Bcri` (cripple).
- Duration 0 or less lasts until removed.
- Slow percents are capped at 100; several slows from these natives do not add up, the strongest counts. Cripples follow the same rule and add to slows.
- A root ends if the unit turns into a flyer, and stops a channel. Silence leaves attacks and physical abilities alone.
- A root that stops a channel keeps the unit's queued orders.
- Silence on item abilities: free perishable or powerup item spells and free healing or mana potions stay usable. Mana-costing and free reusable item spells are blocked. Stock silences do the same.
- `WmsUnitHasCC` with `WMS_CC_SLOW` is true for any move or attack speed penalty.
- `WmsGetUnitCCRemaining` returns -1 for an open-ended state, also for one not tied to a buff.
- A disabling knockback or knockup counts as a stun; `WmsUnitRemoveCC` does not end it.

```lua
WmsUnitSlow(target, 3.0, 30, 0, caster, 0) -- 30% slower movement for 3 s
```

Details for knockback and knockup:

- False for a nil, dead, removed, hidden or attached unit, a structure, a duration of 0, or negative values. Knockup also refuses netted flyers.
- A ground knockback stops at cliffs, trees and buildings, not at units. Airborne units pass over and land on walkable ground.
- `peakHeight` is measured above the fly height before the knockup. A new knockup mid-air keeps that landing height.
- Fly height writes such as `SetUnitFlyHeight` are ignored during a knockup.
- Hold with 0 or less lasts until dropped or stopped; a hold delays the landing. Drop with 0 or less lands at once.
- `disableUnit` true: the unit cannot act while in motion, then resumes its order.

Details for 2D portraits:

- Local drawing only: for a per-player portrait, call inside a `GetLocalPlayer` check. There are no getters.
- A unit's own image beats its type's image. `""`, nil or `"NONE"` removes that entry, whatever the grid.
- The type is the current `GetUnitTypeId`. Polymorph keeps it in WarMash, so the original type's image stays; a skin change keeps it too.
- A unit's own image stays through model changes and revives, until the unit is removed.
- Only the in-game unit portrait changes. Talking heads stay 3D on purpose; items and destructables stay 3D.
- The image is centred on black at its own aspect ratio.
- A `.png` is read by its exact path. Other paths load like HUD textures.
- A `.png` must be real PNG data: at most 4096x4096 pixels in total, 8192 per side and 96 MB.
- A failed or refused load leaves the 3D model; each exact path spelling is tried and logged once per map.
- A unit's own image that failed to load shows the 3D model, not the type's image.
- Flipbook frames run row by row from the top left. A rate of 0 or less shows the first frame.
- Columns and rows are 1 to 256, at most 4096 frames; otherwise the call is ignored and logged once per native.
- A flipbook restarts when the shown unit or its image changes; setting the same values again does not restart it.
- Null or removed unit, or a map without a HUD: no-op.

```lua
local u = CreateUnit(Player(0), FourCC("Hpal"), 0, 0, 0)
WmsSetUnitTypePortraitTexture(FourCC("Hpal"), "war3mapImported\\paladin.png")
if GetLocalPlayer() == Player(0) then
    WmsSetUnitPortraitFlipbook(u, "war3mapImported\\paladin_sheet.blp", 4, 2, 8.0)
end
-- later: remove the unit's own image, the type image shows again
WmsSetUnitPortraitTexture(u, nil)
```

Details for facing:
- Cone: true when `|delta| <= cone/2` (inclusive); `cone >= 360` is always true, a negative cone false. Angles: 0 = east, 90 = north.
- A point on the unit's own position, and `unit == target`, counts as facing (delta 0), so a group-enum cone filter includes the caster; exclude it in the script. A negative range is never met.
- Null or dead unit: false, delta 0. The `DiffTo` natives also give 0 for a null or dead target and for a target on the same position.

Details for resources:
- Goes through the same player gold and lumber setter as `SetPlayerState`. Null player: 0 / false.
- WarMash has no resource cap and `SetPlayerState` is unclamped; only these natives clamp.

```lua
if WmsCanPlayerAfford(Player(0), 100, 0) then WmsAddPlayerGold(Player(0), -100) end
print(WmsIsUnitFacingPoint(u, 0, 0, 90))
```

Details for circle regions:
- A circle region is a normal region handle: `TriggerRegisterEnterRegion`/`LeaveRegion`, `GetTriggeringRegion`, `GetEnteringUnit`, `GetLeavingUnit` and `IsUnitInRegion` work unchanged.
- A unit is inside when its collision rect touches the circle (the rule rects use); `IsPointInRegion` and `WmsIsPointInCircleRegion` test a point.
- Units already inside at creation get no enter event. `WmsSetCircleRegion` fires enter and leave at once for standing units (`RegionAddRect`/`RegionClearRect` stay silent, as measured in Reforged).
- Called inside an enter or leave trigger, the shape changes at once, but unit events and the tree removal of `RemoveRegion` wait until that unit's region check ends.
- Dead and hidden units (also loaded into a transport) are skipped when the circle moves or resizes. Not confirmed against Warcraft III.
- A negative or NaN radius becomes 0; values are limited to plus or minus 1e6.
- `RegionAddRect`, `RegionClearRect` and `AddCell` on a circle region do nothing. A removed circle fires nothing and fails point checks. A null or rect handle gives false, 0 or a no-op.

```lua
local zone = WmsCreateCircleRegion(0, 0, 400)
local t = CreateTrigger()
TriggerRegisterEnterRegion(t, zone, nil)
TriggerAddAction(t, function() print(GetEnteringUnit()) end)
WmsSetCircleRegion(zone, 256, 0, 600) -- units now inside enter at once
```

Details for geosets:
- Index is 0-based among the drawn parts (level of detail 0). Lower-detail geosets are skipped, so on HD models it is not always the raw index in the model file.
- Only drawing changes: collision, attachments, emitters and geoset animations keep running. A part with geoset-animation alpha 0 stays invisible even when the flag is true.
- The state is kept per model and re-applied after animation and selection changes.
- A model change (skin, morph, Polymorph) draws the new model whole; switching back hides the old parts again.
- The selection portrait is unaffected. Local only: not synced in multiplayer.
- Null or removed unit, or a bad index: no-op, reads false (visible) or 0 (count).

```lua
WmsSetUnitGeosetVisible(u, 2, false)
print(WmsIsUnitGeosetVisible(u, 2), WmsGetUnitGeosetCount(u)) --> false  <count>
```

Details for camera helpers:
- Angle offset is in degrees: 0 puts the eye in front of the unit looking at its face, 180 behind it. Height is the eye height above the target; distance is the 3D eye-to-target distance.
- Null or non-finite arguments do nothing. Only the local player's camera is moved; for another player the call does nothing.
- Follow reads the drawn unit and snaps on its first frame (no easing); it keeps following when the unit's drawn model is replaced. It ends on unit removal or decay, `WmsCameraStopFollow`, `WmsResetCamera` or `SetCameraTargetController(unit)`.
- Height uses the exact ground while following, then eases over 0.5 s to the smoothed ground; instant camera jumps snap.
- While following, player input cannot change the framing, and script position or pan calls are overridden each frame.
- The lock blocks edge scroll, arrow keys, Insert and Delete, the wheel, minimap click and drag, middle-mouse drag, the hero-centre hotkey and holding the portrait. Script camera calls still work. The flag is kept per player.

```lua
WmsCameraFrameUnit(Player(0), u, 400, 0, 120, 1.0) -- look at its face
WmsSetCameraLocked(Player(0), true)
WmsCameraFollowUnit(Player(0), u, 600, 180, 250)   -- behind it
-- later
WmsCameraStopFollow(Player(0)); WmsSetCameraLocked(Player(0), false)
```

Details for `WmsSetUnitUntargetable`:
- Refused orders show the error "unable to target this unit"; a right-click by another unit becomes follow. Dummy casters and autocast are blocked too.
- Not affected: utility orders (load, repair, Moon Well, harvest, mounting, Mass Teleport, Entangle Gold Mine), area effects, script damage and missiles already in flight.
- Works from Lua and JASS; a map function with the same name shadows it.

```lua
local u = CreateUnit(Player(0), FourCC("hfoo"), 0, 0, 0)
WmsSetUnitUntargetable(u, true)
print(WmsIsUnitUntargetable(u)) --> true
```

Details for buff and ability events:
- Fire when the outermost add or remove ends, in the order the list changed; the unit is the triggering unit. Script-added buffs and abilities count.
- A timed-buff refresh fires nothing; replacing a buff with the same id fires LOST, then RECEIVED. A change a handler undoes before its event fired cancels both events.
- Nothing fires for unit creation, built-in abilities (Move, Attack, Hero, Inventory, Rally), a building's in-progress build ability, or units being removed.
- Death clears buffs: LOST fires after the DEATH trigger conditions and before the DEATH actions. A unit type change fires ABILITY_REMOVED for lost abilities, then ADDED for new ones, buffs kept.
- Handlers nest up to 32 deep; deeper changes are logged and skipped. Warcraft III has no such events (maps poll `GetUnitAbilityLevel`).

Details for combat state:
- Enters combat (both units, once per ENTER): hostile damage above 0, an attack swing, a hostile unit-target spell (also without damage), enemy buffs and enemy auras. Each repeat refreshes the timer.
- Does not enter: allies, self, zero damage. An invulnerable target enters neither unit; an invulnerable attacker hitting a vulnerable enemy enters both.
- Death has no special handling: the timer runs and the corpse gets its LEAVE. A dead unit still in combat when removed (decay, explode, `RemoveUnit`) gets one LEAVE at removal, on the next update; a living unit removed by `RemoveUnit` gets none.
- Limits: buff-only area spells without damage or a unit target are not covered; during the removal LEAVE the unit is already out of the handle table, so `ReviveHero`-style lookups fail; if a source's ENTER handler removes the target, the target's ENTER still fires and no LEAVE follows.
- Handlers run inline up to their first wait. A LEAVE handler may remove other units safely. A null unit is a no-op (getters return false, 0 or null).

```lua
local t = CreateTrigger()
TriggerRegisterPlayerUnitEvent(t, Player(0), WMS_EVENT_PLAYER_UNIT_COMBAT_LEAVE, nil)
TriggerAddAction(t, function() print(GetTriggerUnit(), WmsGetCombatSourceUnit()) end)
```

Details for weather:

- Drawing and ambient sound only, in Lua and JASS; sound rules are on the [camera, effects and sound page](differences/camera-effects-and-sound.html).
- Intensity is clamped to 0..5. The setter ignores NaN; the two start natives read NaN as 1. Lowering it removes no live particles.
- `WmsStartWeatherCircle` returns null for a radius of 0 or less, a non-finite x, y or radius, or an unknown id.
- From the `WmsStopWeather` call on, `EnableWeatherEffect` and `WmsSetWeatherEffectIntensity` are ignored for that effect.

Details for the hidden button natives:

- Per unit. The flag survives morphs and level changes and can be set before the unit has the ability.
- Letter hotkey mode: the key acts like a left click, and a visible button with the same key wins. Grid mode gives no key.
- The Stop button responds only to `WmsUnitHideOrderButton`. Spell Book children can be hidden.
- Hiding a build or hero skill ability also hides its sub-menu buttons. A single learn button cannot be picked by skill rawcode.
- `WmsUnitHideOrderButton` matches a train button by unit type id.
- A toggle button reappears when it switches to its off order, because only the current order is matched.
- Autocast of a hidden ability cannot be toggled by hand.
- Do not set the flag inside `GetLocalPlayer()` and then branch game logic on the getter: this desyncs.

Details for `WmsLog`:

- Local only, not synced. Works from Lua and JASS, also at map init (before `main()`).
- Lua accepts any value (numbers and booleans as text, tables, functions and userdata as `table: 0x...`; `__tostring` and `__name` are never called); nil or no argument logs an empty entry.
- Line breaks are kept; only the first line gets the `[script] ` prefix.
- A message over 8192 characters is cut and ends with `...[truncated]`.
- Warcraft III has no equivalent.

```lua
if WmsLog ~= nil then WmsLog("boss phase 2") end
```

`Stability` is `experimental` (may change without notice) or `stable`.

## Minimap hero icons

```lua
WmsSetMinimapHeroIcons(true)
```

- Local display only, so it is safe inside `GetLocalPlayer`. It is off again after each map load.
- Only heroes of players that you can see get an icon: not hidden, dead or fogged. Neutral players' heroes keep the usual marker.
- The ring is white for a passive ally and red otherwise. Illusions get the same kind of icon as real heroes.
- The icon follows the unit type, not a `BlzSetUnitSkin` skin.

## Tethers

`WmsAddTether` is deliberately WarMash-only. It returns a `lightning` handle and changes drawing only.

- Attach names ignore case and `Ref`; a missing or empty name uses chest, then origin, then chest height.
- `width` is in world units: 0 or less gives 3, the maximum is 128.
- `texturePath` `""` is the built-in teal placeholder, also used for a texture that cannot be loaded.
- Terrain, units and doodads in front hide it. It is not drawn while either end is hidden or fogged.
- Removed when either unit dies or is removed; a revive does not restore it. A null, dead or removed unit gives nil.
- `DestroyLightning`, `SetLightningColor` and `GetLightningColorR/G/B/A` work; `MoveLightning` and `MoveLightningEx` return false.
- `bendFraction` is the bow as a fraction of length (default 0.14, at most 1).
- `swayDistance` is the wave size in world units (default 10, at most 256).
- Negative values count as 0. `WmsSetTetherCurve` does nothing for other lightning.

```lua
local s = WmsAddTether(caster, "weapon", puppet, "chest", "", 3)
WmsSetTetherCurve(s, 0.2, 10)
```

## Floating text

`WmsShowTextAtUnit` and `WmsShowTextAtPoint` make a text tag in one call. They are deliberately WarMash-only and change drawing only.

- `fontSizeGui` and `riseSpeedGui` are the World Editor's font size and speed numbers.
- `colorArgb` is `0xAARRGGBB`; the text fades over the last third of the duration.
- `durationSeconds` of 0 or less keeps the text until `DestroyTextTag`; otherwise it is freed by itself.
- `onlyForPlayer` nil shows it to everyone.
- At a unit, the text is not drawn while the unit is not (hidden, loaded, fogged or invisible to the local player). It still ages and expires; `SetTextTagVisibility` is not changed.
- At a unit, the text stays at the last spot when the unit dies or is removed. A null, dead or removed unit gives nil.
- The result is an ordinary `texttag`, so the text tag natives work on it; `SetTextTagPos` ends the following.
- WarMash sets no limit on the number of tags.

```lua
WmsShowTextAtUnit(hero, "+50", 0xFFFFD700, 10, 64, 2, nil)
```

## Pathing queries

`WmsIsPointPathable` and `WmsCanUnitStandAt` change nothing. Both return true for "yes, pathable", unlike the inverted `IsTerrainPathable`.

- `WmsIsPointPathable` counts terrain and building or destructable footprints, not units.
- Its types are walkability, flyability, buildability, floatability and amphibious (walkable or floatable). Bridge decks are walkable, never buildable.
- It returns false off the map, for NaN, and for a nil or unsupported type.
- `WmsCanUnitStandAt` uses the current movement type (overrides included), collision size, deck layer and other blocking units, never the unit itself.
- A structure follows the whole build placement rule. A spot overlapping its own footprint elsewhere counts as blocked.
- A unit with no movement type gets true anywhere on the map, deep water and cliffs included.
- It returns false for a nil or removed unit and off the map. It does not search for a nearby free spot.

```lua
if WmsCanUnitStandAt(hero, x, y) then SetUnitPosition(hero, x, y) end
```

## Lighting

The global tint colours the day/night light; light zones change the light in one area. Both change drawing only and give no vision.

- Multipliers run from 0 to 4; NaN or a negative value counts as 1. Nothing gets brighter than full light.
- Fade times are real seconds, at most 3600; NaN or a negative value counts as 0.
- Safe inside `GetLocalPlayer()` blocks. The portrait is not affected.

### Global tint

- Colours units, doodads and terrain while time of day keeps working.
- No effect on a map without a day/night model.

```lua
WmsSetSunLightTint(0.4, 0.4, 0.8, 3.0)     -- blue, dim sun over 3 seconds
WmsSetAmbientLightTint(0.6, 0.6, 1.0, 3.0)
-- later
WmsResetGlobalLight(3.0)
```

### Light zones

A zone multiplies the light inside its shape and adds a colour, so it can light a black night area.

- Added colour runs from 0 to 1 (1 is full light); NaN or a negative value counts as 0.
- Full strength inside the shape; the edge fades outward over `edgeWidthWorldUnits`.
- Overlapping zones multiply their multipliers and add their added colours.
- Light is computed per vertex; terrain vertices are 128 units apart, so small zones between them barely show.
- Use an edge width of 128 or more for a smooth edge on the ground.
- HD models are not lit by zones.
- At most 256 zones (ids 1 to 256); create returns 0 when full or when a coordinate is NaN.
- Only the oldest 32 zones in view are drawn.
- A zone that is fading out rejects set, move and destroy (false), and counts towards 256 until gone.
- Ids and create results are per client; never use them for game logic in multiplayer.

```lua
local torch = WmsCreateLightZoneCircle(0.0, 0.0, 256.0, 256.0, 1.0, 1.0, 1.0, 0.6, 0.4, 0.2, 0.5)
-- later
WmsDestroyLightZone(torch, 1.0)
```

## Terrain raise and shake

Both move the ground you see and `GetLocationZ`; pathing, fog and water do not change. Ground points are 128 units apart.

- Raise: full height out to `radius - edgeWidth`, then a smooth slope down to 0 at the radius.
- Edge width 0 or less gives a hard rim; at least the radius gives a hill.
- A raise eases in over `durationSeconds`; 0 or less raises at once.
- `TerrainDeformStop(handle, durationMs)` eases a raise back and removes it.
- `TerrainDeformStopAll` keeps finished raises; raises still easing in or out are removed at once.
- Shake: 5 times a second, weaker toward the radius, fading out over the second half. A negative amplitude counts as positive.
- Height and amplitude are capped at 4096, duration at 3600 seconds.
- Nil is returned for NaN or infinite position, size or height, a radius of 0 or less, or a full limit.
- A shake duration of 0 or less also returns nil.
- At most 1024 raises, covering 1,000,000 ground points in total.
- Shakes and easing raises count toward the 256 active deformations and their area limit, shared with `TerrainDeform*`.
- Stopping very many finished raises with a fade can fill that active limit until the fades end.

```lua
local hill = WmsRaiseTerrain(0.0, 0.0, 512.0, 256.0, 200.0, 1.0)
WmsShakeTerrain(0.0, 0.0, 768.0, 24.0, 2.0)
-- later
TerrainDeformStop(hill, 1000)
```

## Vision blockers

A vision blocker is a circle or rectangle that unit sight cannot cross (smoke, mist, a bush). Lua and JASS.

| Mode | Value | Effect |
|---|---|---|
| `WMS_VISION_BLOCK_BOTH_WAYS` | 1 | Units inside see nothing outside, units outside see nothing inside. |
| `WMS_VISION_BLOCK_INSIDE_CANNOT_SEE_OUT` | 2 | Only units inside are blocked. |
| `WMS_VISION_BLOCK_OUTSIDE_CANNOT_SEE_IN` | 3 | Only units outside are blocked. |

- Accurate to one fog cell (128 units): a cell is inside when its centre is. Use a radius or half size of 192 or more.
- No height: air units are blocked too. Outside units also lose the ground behind a zone they cannot see into.
- Vision stays per player: what one of your units sees, all of them can target.
- You always see your own units and those of shared-vision allies. Script fog modifiers and `FogEnable(false)` override zones.
- An intervening zone ends a running attack when the attacker loses sight of the target, except that units already attacking each other keep fighting (the attack reveals the attacker).
- Spells already cast and missiles in flight are not affected.
- Create, set, destroy, exempt and expiry apply at the end of the tick; `WmsMoveVisionBlocker` at the next fog pass (once a second). Do not resize every tick.
- `durationSeconds` above 0 removes the zone after that game time; 0, negative or NaN keeps it until destroyed.
- A positive duration below one game tick lasts about one tick (same rounding as buffs).
- Create returns 0 for NaN or infinite numbers, a radius of 0 or less, a zero-size rectangle, another mode, 256 active zones, or in `config()`.
- Coordinates and radius are clamped to 1000000. A minimum above the maximum is swapped.
- Nothing is drawn: show your own effect.
- Simulation state: never call these inside `GetLocalPlayer()` blocks.

```lua
local mist = WmsCreateVisionBlockerCircle(0.0, 0.0, 384.0, WMS_VISION_BLOCK_BOTH_WAYS, 10.0)
WmsSetVisionBlockerPlayerExempt(mist, Player(0), true)
-- later
WmsDestroyVisionBlocker(mist)
```

## Inventory slots

A unit with the Inventory ability can have 0 to 36 slots. Lua and JASS.

- `UnitInventorySize` returns the count you set; items past slot 6 count as carried.
- The stock HUD shows slots 1 to 6 (1 to 9 with `UseNineItemInventory`).
- Shrinking moves items into free kept slots; the rest drop at the unit with drop events.
- A new inventory (ability re-added, morph to another inventory) starts with its object data count.
- Item-use order for slot 7 and up: `85200800 + slot`, with `slot` counted from 0.
- Illusions get the source's slot count.
- Both setters return false for a nil or removed unit, or one without an inventory.

Move-up is off by default:

- An emptied slot among 1 to 6 takes the item from the lowest occupied slot past 6, without events.
- Switching it on fills the empty slots at once. Swaps do not trigger it.
- With `UseNineItemInventory` it still fills slots 1 to 6 only.

## Move speed limits

Per-unit limits in world units per second, for JASS and Lua. Warcraft III has no equivalent.

- A maximum limits the final speed, bonuses included; a minimum floors it, also under slows.
- Each replaces the map or unit type bound on its side for that unit, also for `SetUnitMoveSpeed`.
- 0 or less removes a limit. Positive values are kept in 1 to 100000. If both conflict, the maximum wins.
- Limits survive morph, Polymorph and level-up. Unit types with speed 0 stay at 0.
- `SetUnitMoveSpeed` stores the clamped value: 800 written under a maximum of 800 stays 800 after removal, not the value you asked for.
- Illusions do not copy the limits.
- A following unit may still walk slower than its script minimum while pacing its target.

## Multiboards

`WmsCreateMultiboard` (Lua only) returns a normal multiboard, so the `Multiboard*` natives work on it. `WmsMultiboardSetCell` works in Lua and JASS.

```lua
local board = WmsCreateMultiboard({
    title = "Score",
    widthsFrameUnits = { 0.1, 0.05 },
    rows = {
        { "Player", "Kills" },
        { { text = "Red", icon = "ReplaceableTextures\\CommandButtons\\BTNFootman.blp" }, 0 },
    },
})
WmsMultiboardSetCell(board, 2, 2, "5")
```

| Key of `def` | Value |
|---|---|
| `title` | String. |
| `rows` | List of rows, each a list of cells; the longest row sets the column count. |
| `widthsFrameUnits` | One width per column. |
| `display` | Boolean, `true` by default. |

- A cell is a string, a number or `{ text =, icon =, widthFrameUnits = }`.
- Widths run from 0 to 1 frame units, as in `MultiboardSetItemWidth` (0.8 is a 4:3 screen width).
- A width belongs to the whole column: `widthsFrameUnits`, else the first cell width there, else 0.05.
- Cells without an icon have the icon style off; `MultiboardSetItemIcon` alone draws nothing there.
- Turn an icon on with `WmsMultiboardSetCell` or `MultiboardSetItemsStyle`.
- At most 100 rows and 20 columns; texts and icon paths are cut at 1024 characters.
- `WmsMultiboardSetCell`: `nil` leaves a property unchanged (JASS: `null`, or a negative width).
- An empty `icon` removes the icon; a new column width shows at once.
- It returns `false` for a missing or destroyed board, or a cell outside it.
- Bad input is logged and ignored.

## Sprite frame models

The `WmsFrameSetSprite*` natives are deliberately WarMash-only. They change drawing only.

- Rotation order: yaw about the model's up axis, then pitch about the screen's up axis, then roll about the screen's right axis.
- A unit model stands upright, facing the viewer, with rotation `(-90, 0, -90)`.
- Offsets are in frame units and are not multiplied by `BlzFrameSetScale`.
- Models with their own camera get the transforms, but the camera framing is ignored.
- SPRITE frames named `*Portrait` ignore these natives; the animation natives return false.
- On a destroyed frame the animation natives return true, but nothing plays.

```lua
BlzFrameSetModel(sprite, "units/human/Footman/Footman.mdx", 1)
BlzFrameSetScale(sprite, 0.001)
WmsFrameSetSpriteRotation(sprite, -90, 0, -90)
WmsFrameSetSpriteAnimationByName(sprite, "walk", true)
```

## Window edges

These are deliberately WarMash-only. They are local to each player and for UI only: never use their values in game logic.

- Anchor frames to the window frame, or make it their parent; it follows window resizes.
- Frames placed with `BlzFrameSetAbsPoint` from the four getters do not move on resize.
- Anchoring is also safer for scaled frames, because `BlzFrameSetScale` multiplies `BlzFrameSetAbsPoint` coordinates.
- The window frame takes no clicks, cannot be destroyed or reparented, and its size and points cannot be changed.
- In replay playback the getters return the recorded size, while the window frame follows your own window.

```lua
BlzFrameSetPoint(button, FRAMEPOINT_BOTTOMLEFT, WmsGetWindowFrame(), FRAMEPOINT_LEFT, 0, 0)
```

## Frame fit

WarMash-only and for UI only. `WmsFrameFit(frame, target, mode)` places `frame` into the visible rect of `target`.

| Mode | Result |
|---|---|
| `WMS_FIT_STRETCH` | Fills the visible rect. |
| `WMS_FIT_CONTAIN` | Keeps the aspect ratio, fits inside, centred. |
| `WMS_FIT_COVER` | Keeps the aspect ratio, covers the rect, centred. It does not clip. |

| Target frame | Visible rect |
|---|---|
| BACKDROP | Inside its background insets. |
| Buttons, edit boxes, sliders, menus, scroll bars with a backdrop | Inside that backdrop's insets. |
| Status bar with a bar inset | Inside the bar inset. |
| Everything else | The whole frame. |

- Edge and corner sizes and texture transparency are not measured.
- The fit stays when the target moves, resizes or hides, and when the window is resized.
- The aspect ratio is the frame's assigned width and height; `BlzFrameSetSize` changes it. Without one, the size on screen when first fitted is used.
- `BlzFrameSetScale` on the fitted frame does not change the fitted rect.
- A destroyed target leaves the frame where it was.
- A later point or parent change that makes the target follow the fitted frame ends the fit; the frame stays where it is.
- A stock frame the game moves itself (multiboard, tooltips) is followed from the next drawn frame.
- `BlzFrameSetPoint`, `SetAbsPoint`, `SetAllPoints` and `ClearAllPoints` on the frame end the fit.
- Refused (false, nothing changes): nil or destroyed frames, the UI root or window frame as the moved frame, an unknown mode, a fit that would loop, and contain or cover on a frame with no aspect ratio.

A fitted frame, and one placed by `WmsUI`, is script-placed: the engine no longer moves it (hero buttons under UI auto position) or resizes it (the multiboard). `WmsFrameSetScriptPlaced(frame, false)` hands it back. `Blz` natives do not set this.

```lua
WmsFrameFit(icon, button, WMS_FIT_CONTAIN)
```

## Scrollable text frames

These are deliberately WarMash-only. The scroll position is display state of each player: never use it in game logic.

- Only script-made TEXT frames work. TEXTAREA, button labels, stock UI frames and destroyed frames return false.
- The frame needs a width and a fixed height, set by size or points. Without them it does not scroll.
- The scrollbar appears only when the text does not fit; drag it or use the mouse wheel.
- The wheel over an overflowing frame does not zoom the camera; `FRAMEEVENT_MOUSE_WHEEL` still fires.
- New text starts at the top; setting identical text keeps the position.
- A BACKDROP or TEXT drawn over the frame takes the wheel and bar clicks away from it.
- The wheel does not scroll during replay playback.
- Default bar width is 0.006, at most half the frame. An empty texture path leaves that part undrawn.
- A negative width or a missing texture returns false and changes nothing.

```lua
BlzFrameSetSize(text, 0.2, 0.1)
WmsFrameSetTextScrollable(text, true)
```

## Frame queries

Warcraft III has no matching natives. All values describe this player's screen, so use them for UI only, never for game state.

- A nil or destroyed frame, or one of the wrong type, gives 0, false or nil; the setter does nothing.
- The edge and text getters apply pending layout changes before they answer.
- Text size and font height work on TEXT frames and text button labels. Empty text measures 0.
- `WmsFrameIsShown` follows visibility flags only; it does not check position, size or covering frames.
- `WmsFrameHasTexture` checks a BACKDROP's background, not its edge; buttons always give false.
- Font height is limited to 1 to 256 pixels. Values of 0 or less, infinity and NaN are ignored.

## WmsUI Lua library

`WmsUI` is a ready-made Lua global for building UI over the Frame API. It is experimental (since 2026-12-08), for Lua maps in game only.

```lua
local ui = WmsUI
local box = ui.panel({ x = 0.05, y = 0.05, width = 0.2, height = 0.1 })
ui.button({ parent = box, x = 0.01, y = 0.01, text = "OK",
    onClick = function(player, button) box:hide() end })
```

Creators, each taking one options table:

| Creator | Extra options | Default size |
|---|---|---|
| `ui.panel` | none | 0.2 x 0.15 |
| `ui.image` | `texture` | 0.04 x 0.04 |
| `ui.text` | `text`, `fontHeight`, `align` (`"left"`, `"center"`, `"right"`), `wrap` | width 0.2 |
| `ui.button` | `text`, `texture`, `onClick` | 0.1 x 0.03; with texture 0.04 x 0.04 |
| `ui.sprite` | `model` | 0.04 x 0.04 |
| `ui.wrap(frame)` | takes a framehandle, no options | unchanged |

- All creators except `wrap` accept `parent`, `name`, `x`, `y`, `width`, `height`, `visible`, `alpha` (0 to 255), `level` and `tooltip` (text or frame).
- `x` and `y` count from the parent's top-left corner, with y down; values are in frame units.
- `parent` is a `WmsUI` object or a framehandle; without one, the frame goes on the game UI root.
- `object.handle` is the framehandle, for use with `Blz` and `Wms` natives.

Methods, which return the object so calls can be chained:

| Method | Effect |
|---|---|
| `setText`, `setFontHeight` | Text objects, buttons and wrapped frames. |
| `setTexture` | Images, wrapped frames and buttons created with a texture. |
| `show`, `hide`, `setAlpha`, `setEnabled` | Visibility, transparency and enabled state. |
| `destroy` | Destroys the frame and everything below it. |
| `onClick(fn)` | `fn(player, object)`; buttons and wrapped frames. |
| `onEnter(fn)`, `onLeave(fn)` | `fn(player, object)`; buttons, text and wrapped frames. |
| `onWheel(fn)` | `fn(player, object, delta)`; buttons, text and wrapped frames. |

Passing `nil` to an `on...` method removes the function.

Placement methods, since 2026-12-08, also chain:

| Method | Effect |
|---|---|
| `place(x, y, width, height)` | Position from the parent's top-left corner, plus size. |
| `anchor(point, other, otherPoint, dx, dy)` | Puts `point` on `otherPoint` of another frame; `dx`, `dy` default to 0. |
| `fill(other, inset)` | Covers another frame; `inset` defaults to 0. |
| `fit(other, mode)` | Fits into another frame's visible rect: `"stretch"` (default), `"contain"` or `"cover"` ([details](#frame-fit)). Since 2026-12-13. |

- `x`, `y`, `dx` and `dy` count x right, y down. Raw `Blz` calls keep Warcraft III's y up.
- A positive `inset` shrinks the frame on all four sides; a negative one reaches past the other frame.
- Each of the four replaces the whole placement.
- All four keep the engine from moving or resizing the frame ([details](#frame-fit)).
- `anchor` keeps the last size that was set, not a size that came from `fill`.
- Points are `"topleft"`, `"top"`, `"topright"`, `"left"`, `"center"`, `"right"`, `"bottomleft"`, `"bottom"`, `"bottomright"` or `FRAMEPOINT_*` values.
- `other` is a `WmsUI` object or a framehandle. The game UI root and the window frame cannot be moved.
- `WmsUI.window` is an object covering the whole window. Read it first outside `GetLocalPlayer()` blocks.
- A one-line text created without `height` follows `setFontHeight` until `place` or `fill`.
- A raw `BlzFrameSetSize` on `object.handle` is not tracked, so a later `setFontHeight` can override it.

Getters, which describe this player's screen, so use them for UI only:

| Getter | Returns |
|---|---|
| `rect()` | `x, y, width, height` as laid out; `x, y` from the parent's top-left, y down. |
| `isShown()` | Whether this frame and all its parents are set to shown. |
| `isVisible()` | Shown, placed, with a size, and at least partly inside the window. |
| `whyHidden()` | The reason as text when `isVisible()` is false, else nil; works on destroyed objects. |
| `textSize()` | Width and height of the wrapped text; text objects, buttons and wrapped frames. |

- `isVisible` ignores alpha and covering frames.
- It is `false` after `BlzFrameClearAllPoints` until a point is set, for near-zero sizes and for empty containers.

Containers, since 2026-12-08, are panels that position the frames created with them as `parent`:

| Creator | Layout | `align` start, center, end |
|---|---|---|
| `ui.row` | Left to right. | Top, middle, bottom. |
| `ui.column` | Top to bottom. | Left, middle, right. |
| `ui.grid` | Cells, filled row by row. | Top-left, center, bottom-right of the cell. |

- All take `gap`, `padding` (0 to 10, default 0), `align` (default `"start"`) and `keepSpace`, plus the common options.
- `ui.grid` requires `columns` (whole number, 1 to 1000), `cellWidth` and `cellHeight` (above 0, at most 10).
- Children are laid out in creation order. A hidden child frees its slot unless `keepSpace = true`.
- An omitted `width` or `height` follows the content; `place` or `fill` on a container fixes both.
- `place`, `anchor`, `fill` and the `x`, `y` options are refused for a container's children.
- `ui.wrap` never adds an existing frame to a container.

Container limits:

- Frames made with raw `BlzCreateFrameByType` under a container are not laid out.
- A raw `BlzDestroyFrame` on a child leaves its slot empty until the next library change in that container.
- A raw `BlzFrameSetVisible` or `BlzFrameSetSize` on a child is not seen by the layout; use the library methods.
- A child larger than its grid cell overlaps its neighbours and logs a warning.

Errors and multiplayer:

- With `WmsUI.strict` true, a bad call raises an error at your line. With `false`, it is only reported.
- `strict` defaults to `false` in protected maps and `true` otherwise; a value your script sets wins.
- Error reports go to the log and to the screen.
- Create, destroy and register callbacks outside `GetLocalPlayer()` blocks.

Warnings and debugging, since 2026-12-08:

- Warnings never stop the script. They are always logged, and shown on screen only while `strict` is true.
- They cover an image without size, a frame completely outside the window and an oversized grid child.
- Each appears once per object and cause. Hidden frames are not warned.
- Showing a parent does not re-check children created while it was hidden.
- `WmsUI.debugOutlines(true)` outlines every creator-made frame, including later ones; `false` removes the outlines.
- Call `debugOutlines` outside `GetLocalPlayer()` blocks. Wrapped frames and `WmsUI.window` get no outline.
- While outlines are on, `BlzFrameGetChildrenCount` on outlined frames is 4 higher.

Known limits:

- `wrap = false` (the default) only gives the text frame a one-line height.
- A missing sprite model is only logged by the engine.
- `setTexture` on a wrapped frame that already has a texture ignores a missing file silently.

### HUD parts by name

Since 2026-12-08. Lua gets `ui.hud(name)` and `ui.hudList(prefix)`; both script languages get `WmsGetHudFrame(hudPartName)`, `WmsGetHudFrameCount()` and `WmsGetHudFrameName(index)` (from 0).

```lua
local ui = WmsUI
ui.hud("resourceBar"):hide()
ui.hud("commandCard.button.11"):place(0.1, 0.1, 0.05, 0.05)
for _, name in ipairs(ui.hudList("heroBar.button.")) do print(name) end
ui.inspect(true) -- hover anything to read its name
```

- `ui.hud` returns the same object every time, the one `ui.wrap` gives. An unknown name is an error.
- `hudList` returns dotted names only, not the aliases.
- A HUD part cannot be destroyed through `WmsUI`, however it was fetched; hide it. Do not call `BlzDestroyFrame` on one (`WmsFrameIsHudPart(frame)` tells).
- Fetching `portrait.model`, `minimap`, `worldFrame` or `uberTooltip` hands that part to the script, as `BlzGetOriginFrame` does.

What the game still changes on its own:

- Command and inventory buttons are shown or hidden again whenever the card or inventory is filled, for example on a selection change.
- The info panel parts (`infoPanel.*`, `buffBar.label`) are shown, hidden and filled on selection changes. Their texts are rewritten.
- `infoPanel.armor` sits in an engine wrapper that moves with the number of attacks.
- Hero buttons moved with `Blz` natives snap back to their stock place while `BlzEnableUIAutoPosition` is on (the default). `WmsUI` placement and `WmsFrameFit` keep them where put.
- A moved command button keeps its place across selections. A hidden `resourceBar` or `portrait.hpText` stays hidden.
- `clock` has no size of its own, so it reads as not visible.

| Dotted name | WC3 name (alias) |
|---|---|
| `gameUI`, `worldFrame`, `commandCard`, `inventory`, `inventory.title`, `heroBar`, `tooltip`, `uberTooltip` | |
| `console` | `ConsoleUI` |
| `console.backdrop` | `ConsoleUIBackdrop` |
| `minimap` | `MiniMapFrame` |
| `minimap.buttonBar` | `MinimapButtonBar` |
| `minimap.button.0` to `.4` | `MinimapSignalButton`, `MiniMapTerrainButton`, `MiniMapAllyButton`, `MiniMapCreepButton`, `FormationButton` |
| `portrait` | `UnitPortrait` |
| `portrait.model` | `UnitPortraitModel` |
| `portrait.hpText`, `portrait.manaText` | `UnitPortraitHitPointText`, `UnitPortraitManaPointText` |
| `commandCard.button.0` to `.11` | `CommandButton_0` to `_11` |
| `inventory.button.0` to `.5` | `InventoryButton_0` to `_5` |
| `heroBar.button.0` to `.6`, also `.hpBar.`, `.manaBar.`, `.indicator.` | |
| `systemBar` | `UpperButtonBarFrame` |
| `systemBar.menuButton`, `.alliesButton`, `.chatButton`, `.questsButton` | `UpperButtonBarMenuButton`, `...AlliesButton`, `...ChatButton`, `...QuestsButton` |
| `resourceBar` | `ResourceBarFrame` |
| `resourceBar.goldText`, `.lumberText`, `.supplyText`, `.upkeepText` | `ResourceBarGoldText`, `...LumberText`, `...SupplyText`, `...UpkeepText` |
| `clock` | `TimeOfDayIndicator` |
| `messages.chat`, `messages.unit`, `messages.error` | |
| `buffBar`, `buffBar.label` | |
| `infoPanel` | |
| `infoPanel.unit` | `SimpleInfoPanelUnitDetail` |
| `infoPanel.unit.name`, `.class` | `SimpleNameValue`, `SimpleClassValue` |
| `infoPanel.unit.heroLevelBar`, `.progressBar` | `SimpleHeroLevelBar`, `SimpleProgressIndicator` |
| `infoPanel.unit.actionLabel`, `.buildTimeBar` | |
| `infoPanel.building` | `SimpleInfoPanelBuildingDetail` |
| `infoPanel.building.name`, `.description` | `SimpleBuildingNameValue`, `SimpleBuildingDescriptionValue` |
| `infoPanel.building.actionLabel`, `.buildTimeBar` | `SimpleBuildingActionLabel`, `SimpleBuildTimeIndicator` |
| `infoPanel.item`, `.name`, `.description` | `SimpleInfoPanelItemDetail`, `SimpleItemNameValue`, `SimpleItemDescriptionValue` |
| `infoPanel.destructable`, `.name` | `SimpleInfoPanelDestructableDetail`, `SimpleDestructableNameValue` |
| `infoPanel.attack1`, `.attack2`, each with `.icon`, `.value`, `.level` | |
| `infoPanel.armor` | `SimpleInfoPanelIconArmor` |
| `infoPanel.armor.icon`, `.value`, `.level` | |
| `infoPanel.hero` | `SimpleInfoPanelIconHero` |
| `infoPanel.hero.primaryIcon` | `InfoPanelIconHeroIcon` |
| `infoPanel.hero.strValue`, `.agiValue`, `.intValue` | `InfoPanelIconHeroStrengthValue`, `...AgilityValue`, `...IntellectValue` |
| `cinematic` | `CinematicPanel` |
| `cinematic.speakerText`, `.dialogueText` | `CinematicSpeakerText`, `CinematicDialogueText` |

Not reachable by name: multi-select and cargo icons, build queue icons, the inventory cover, the command tooltip box, floating health bars, the multiboard, the quest dialog and the game menu. WarMash has no command bar or leaderboard frames.

### HUD inspector

`ui.inspect(true)` (native `WmsSetHudInspectorShown(shown)`) draws a box at the mouse with the frame's HUD name, frame name, rect and parents; `false` removes it.

- It shows the script frame or the HUD part, whichever is drawn on top; the smallest of that kind wins.
- It takes no mouse input and affects only your own screen, so it may be called for one player.

## API level

A map can state which WarMash API level it targets, in the file `war3mapWarMash.txt` in its root.

```ini
[WarMash]
Version=1
ApiLevel=1
```

The key is independent of `SimpleDamageSystem`. A settings window for it in HiveWE is planned, not yet available.

The newest level is 1. No behaviour depends on the level yet: level 1 behaves like a map without a declaration.

| Native | Signature | Returns | Since | Stability |
|---|---|---|---|---|
| `WmsGetApiLevel` | `() -> integer` | The level the map runs with; 0 when none is declared. | 2026-12-13 | experimental |
| `WmsGetEngineApiLevel` | `() -> integer` | The newest level this engine supports (1). | 2026-12-13 | experimental |

| Declared value | Result |
|---|---|
| No file or no `ApiLevel` key | No declaration, level 0. |
| `1` | Level 1. |
| Above the newest level | One warning in the log; the map runs with the newest level. |
| Not a whole number, or below 1 | One warning in the log; treated as no declaration. |

Only the map's own files count: game data and mods cannot set it.

## Simplified damage system

A map turns it on with a file `war3mapWarMash.txt` in its root. Without the file nothing changes.

```ini
[WarMash]
Version=1
SimpleDamageSystem=1
```

| Rule | With the system on |
|---|---|
| Damage kinds | Physical is reduced by armor, magic by magic resistance, true by neither. |
| Auto attacks and cleave | Physical, whatever the weapon's attack type. |
| `ATTACK_TYPE_MELEE`, `PIERCE`, `SIEGE`, `HERO` | Physical, with any damage type. |
| `ATTACK_TYPE_NORMAL`, `MAGIC`, or `nil` | Magic. |
| `ATTACK_TYPE_CHAOS` | True. |
| `BlzSetEventAttackType` in `DAMAGING` | Changing the type sets the kind from the new type. |
| Armor type table | Not used; percent damage reduction still applies to every kind. |
| Magic immunity | Blocks all magic damage; `DAMAGE_TYPE_UNIVERSAL` passes if game data says immunity does not resist ultimates. |
| Ethereal | No physical damage and cannot be auto attacked; magic damage keeps its ethereal bonus. |

## Model effect sidecar (`.wmfx.json`)

An optional JSON file that changes how WarMash draws parts of a model. Warcraft III does not support it and shows the plain MDX model (not checked in game). Since 2026-11-25, experimental.

| Topic | Rule |
|---|---|
| File name | `Name.wmfx.json` beside `Name.mdx`; import both into the same folder. |
| Models | MDX version 800, and 1000 or newer (skinned geosets included, since 2026-12-04). Others log `sidecar ignored`. [Bone physics](#bone-physics-physics) works on any version. |
| `geoset` | The geoset's index in the MDX file, counting from 0, LOD geosets included. |
| Required | Root `version` = 1; per surface `geoset`, `layer` (inside its material) and `vertexCount` (must match). |
| Texture paths | Resolved like MDX texture paths, from the map or data-source root, never the model's folder. |
| Texture names | Give each texture a path, without extension, that no other map image has, such as suffix `_sa`. |
| Errors | The model still loads; the bad file, surface or field is skipped and logged with `[wmfx]`. |
| World Editor, HiveWE | Whether they keep the imported file is not confirmed. |

Fields that work today, per entry in `surfaces`:

| Field | Effect (a missing field keeps the MDX value) |
|---|---|
| `hideOtherLayers` | Draws no other layer of this geoset's material, on this geoset only. |
| `keepColor` | Boolean, default false: a translucent layer stays coloured inside `screenColor` spheres. Since 2026-12-04. |
| `twoSided`, `depthTest`, `depthWrite`, `unshaded`, `unfogged` | Booleans that override the layer flags. |
| `textures` with `role` `color0` | Replaces the layer texture; takes `path`, `uvSet` (default 0), `wrapU`, `wrapV`. |
| `textures` with `role` `color1` | Second texture, combined with the colour texture in one pass; same entry keys as `color0`. |
| `combine` | How `color1` combines: `over`, `mix`, `multiply` (default) or `multiplyAddAlpha`. |
| `weight0`, `weight1`, their tracks | Combine weights, 0 to 1, default 1; the track wins. |
| `tracks.uv1Offset`, `tracks.uv1Scale` | Moves and scales `color1`: `uv * scale + offset`. |
| `alphaRef`, `tracks.alphaRef` | Discards pixels whose tested alpha is at or below it; 0 to 1; the track wins. |
| `textures` with `role` `falloff` | View-angle ramp (`path` only); its green channel multiplies alpha, RGB is untouched. |
| `falloff`, `tracks.falloff` | Picks the ramp row; 0 (default, top) to 1; the track wins. |
| `vertexColor` | Per-vertex RGBA, integers 0 to 255 (255 = 1.0), multiplying colour and alpha. |
| `positionCrc32` | Optional check that `vertexColor` matches the geoset's vertex positions. |
| `tracks.opacity` | Replaces the layer alpha; 0 to 1. |
| `tracks.color` | RGB multiplier, 0 or more; values above 1 brighten. |
| `tracks.uv0Offset` | Moves the texture: `uv * scale + offset`. |
| `tracks.uv0Scale` | Scales U and V separately from UV (0, 0); zero and negative values work. |
| `glare`, `tracks.glare` | [Bloom](#bloom-glare) strength, 0 (default, no glow) or more; the track wins. Since 2026-12-13. |
| `softDistance` | [Soft edge](#soft-edges-softdistance) distance in world units, 0 (default, off) or more. Since 2026-12-14. |
| `uv0Rotation`, `uv0RotationSpeed`, `uv1Rotation`, `uv1RotationSpeed` | [UV rotation](#uv-rotation) of `color0` and `color1`, in degrees and degrees per second. Since 2026-12-14. |
| `cel` | [Cel shading](#cel-shading-cel): the sun light falls in 2 to 4 hard tones. Since 2026-12-14. |

The root also takes [`events`](#screen-flash-and-camera-shake-events): screen flashes and camera shakes. Since 2026-12-14.

Parsed but ignored for now: ribbon tracks, and, on colour surfaces, `normal` textures and the `distortion` track.

Surfaces with `pass` `distortion` are covered under "Screen distortion" below, `pass` `screenColor` under "Screen colour".

Details:
- Tracks are `{"interp": "linear" or "step", "keys": [[ms, value...], ...]}`; `ms` is MDX time, ascending. Default `linear`.
- Only keys inside the playing sequence count; the first and last of them are held. Without any, the MDX value applies.
- `alphaRef` is tested before opacity, geoset and effect alpha, so fading keeps the shape. It replaces the model's fixed cutoffs; 0 discards nothing.
- The tested alpha is texture alpha (combined with `color1`) x falloff x vertex alpha; shadows leave out falloff.
- Without an `alphaRef` field and a key in the playing sequence, the model's fixed cutoffs apply and see vertex alpha.
- Falloff ramp columns: left is a surface seen edge-on, right faces the camera, measured against the camera view axis.
- Falloff applies before `alphaRef` and the fixed cutoffs, not to shadows; the ramp is always clamped (`uvSet`, wrap ignored).
- A `falloff` field or track without a falloff texture does nothing; a missing or undecodable one is dropped with one log line.
- Falloff needs real surface normals in the MDX; non-uniform bone scale is handled.
- While a `uv0Offset` or `uv0Scale` track or a `color0` [UV rotation](#uv-rotation) applies, the layer's MDX texture animation is off.
- `vertexColor` holds 4 x `vertexCount` values in final MDX vertex order, per surface (one geoset and layer).
- `positionCrc32` is the CRC-32 of the MDX vertex positions as stored (x, y, z floats). Without it only `vertexCount` is checked.
- A wrong length, bad value or CRC mismatch skips `vertexColor` with one log line; the rest of the surface applies.
- A key exactly at a sequence's end is never shown in normal playback, for any model. End at least 33 ms after the last key.
- `color0` also overrides texture flipbooks, replaceable textures (team colour) and texture swaps on that layer.
- Paths must end in `.blp`, `.tga` or `.dds`. Among map files with the same path without extension, `.blp` wins over `.tga`, then `.dds`.
- A missing or broken `color0` file leaves the MDX texture; a broken `.blp` may draw empty instead. Extra loader log lines can appear.
- A `color0` entry without `uvSet` reads UV set 0, whatever the layer's MDX `coordId` says.
- Surfaces on LOD 1 or higher geosets, HD materials or HD layers are refused with a `[wmfx]` log line.

### Two textures (`color1`)

A is the `color0` (or MDX) sample, B the `color1` sample, r1 is `weight0`, r2 is `weight1`.

| `combine` | Colour | Alpha |
|---|---|---|
| `over` | `A * (1 - B.a*r1) + B * (B.a*r1)` | `A.a` |
| `mix` | `A*r1 + B*(1 - r1)` | Same formula on alpha. |
| `multiply` | `(1 + (A-1)*r1) * (1 + (B-1)*r2)`, clamped to 0..1 | Same formula on alpha. |
| `multiplyAddAlpha` | `B * (1 + (A-1)*r1)`, clamped to 0..1 | `A.a*r1 + B.a*r2`, clamped to 0..1 |

- The result replaces the texture sample before vertex colour, falloff, `alphaRef` and opacity.
- For the second UV set write `uvSet` 1 (default 0); the MDX geoset must have two UV sets.
- An invalid `uvSet` on `color1` drops that entry with one log line.
- A missing or undecodable `color1` draws `color0` alone; a broken `.blp` may draw empty instead.
- Without a loaded `color1`, `combine` and the weights do nothing.
- `color1` ignores MDX texture animation; only `uv1Offset`, `uv1Scale` and its [UV rotation](#uv-rotation) move it.
- Wrap defaults to the layer's MDX texture wrap flags; set `wrapU` and `wrapV` on a scrolling `color1`.
- Use straight (not premultiplied) alpha, and a unique base name.
- On additive layers using `combine` or `alphaRef`, also override `color0` with a straight-alpha texture.
- Without OpenGL 3 sampler objects, or if the shaders fail to compile: one log line, no `color1`.

### UV rotation

A surface can turn its textures at a constant speed. No tracks and no other pivot. Since 2026-12-14.

| Surface field | Meaning (default 0) |
|---|---|
| `uv0Rotation` | Start angle of `color0` (or the MDX texture) in degrees. |
| `uv0RotationSpeed` | Speed of `color0` in degrees per second. |
| `uv1Rotation`, `uv1RotationSpeed` | The same for `color1`, independent of `color0`; no effect without a drawn `color1`. |

- Positive values turn the picture counter-clockwise (texture upright, unmirrored); negative values turn the other way.
- The UV turns about (0.5, 0.5) first, then scale and offset apply: `(R(uv - 0.5) + 0.5) * scale + offset`.
- The angle follows each instance's animation clock: it runs on a held last frame and stops at time scale 0 or without a playing sequence.
- `BlzSetSpecialEffectTime` does not move the angle.
- A `color0` rotation turns off the layer's MDX texture animation, with or without a `color0` texture, also outside track key sequences.
- A `color0` angle of whole turns with speed 0 counts as absent; `uv0` tracks still apply with a rotation.
- A value that is not a finite number within +-1000000 is ignored with one log line.
- Ignored with a log line on `distortion` and `screenColor` surfaces; HD materials, particles and ribbons are not rotated.

### Cel shading (`cel`)

A surface can band the sun light into hard steps, per pixel. No tracks and no outline (model the outline into the mesh). Since 2026-12-14.

| Key of `cel` (both required) | Meaning |
|---|---|
| `cuts` | 1 to 3 numbers from 0 to 1, strictly ascending: where the next tone starts. |
| `tones` | One more entry than `cuts`, darkest side first: a number (grey) or `[r,g,b]`, each 0 to 1. |

```json
"cel": {"cuts": [0.33, 0.67], "tones": [0, 0.5, 1]}
```

- `cuts` are compared with `0.5 * dot(normal, sun direction) + 0.5`: 0 faces away from the sun, 1 faces it. A value equal to a cut takes the upper tone.
- Each tone multiplies the sun light only. Ambient and point lights stay smooth and are added on top, so the darkest band keeps the map's ambient light.
- Without a sun (directional) light there are no bands.
- Ignored with one log line on unshaded (sidecar or MDX flag), `distortion`, `screenColor` and HD surfaces; ribbons and particles are not affected.
- An invalid value drops the whole `cel` field with one log line.
- If the shaders fail to compile: one log line, smooth lighting.

### Screen flash and camera shake (`events`)

A root array `events` lets a model flash the screen or shake the camera at set times of its animation. Since 2026-12-14.

```json
"events": [
  {"type": "flash", "ms": 133, "color": [1, 0.9, 0.6], "alpha": 0.6, "hold": 50, "fadeOut": 200, "blend": "add", "radius": 2000},
  {"type": "shake", "ms": 133, "amplitude": 16, "frequency": 12, "duration": 300}
]
```

| Key | Meaning |
|---|---|
| `type`, `ms` | Required: `flash` or `shake`, and the MDX animation time (whole number, 0 or more). |
| `radius` | Fires only this close to the camera target, in world units, up to 16384; default no limit. |
| `color`, `alpha` (flash) | `[r,g,b]` and strength, each 0 to 1; default white and 1. |
| `fadeIn`, `hold`, `fadeOut` (flash) | Milliseconds, 0 (default) to 5000 each; `fadeOut` 0 is a hard cut. |
| `blend` (flash) | `alpha` (default) or `add`. |
| `amplitude` (shake) | World units, up to 64. |
| `frequency` (shake) | Hz, 0.5 to 30, default 12. |
| `duration` (shake) | Milliseconds, up to 3000; the shake fades out linearly (`fade` has no other kind). |

- An event fires once each time playback passes it, on every loop; jumping or playing backwards fires nothing.
- Nothing fires at effect alpha 0, at a spot you cannot currently see (fog or black mask) or beyond `radius`.
- A flash covers the game view only; the HUD stays on top. A shake does not move the camera position or target.
- Each player sees flashes and shakes from their own view; no script event or game state changes.
- Up to 4 flashes and 4 shakes run at once, with at most 8 new fires per frame.
- A repeated fire of the same event of a model restarts it without dropping its current strength, also from another copy.
- Additive flashes add up; of `alpha` flashes and of shakes only the strongest shows.
- At most 16 events per file. A file may hold only `events`.
- Out-of-range numbers are clamped. A bad value or an event that would show nothing is dropped with a `[wmfx]` line.

### Screen-fixed layers (`screenLayers`)

A surface can blend up to 2 textures that stay fixed to the screen while its mesh moves. Since 2026-12-13.

| Key, per entry in `screenLayers` | Accepted values |
|---|---|
| `path` | Required: a `.blp`, `.tga` or `.dds` texture, resolved like other sidecar textures. |
| `wrapU`, `wrapV` | Booleans, default true; keep `wrapV` true, because `v` goes past 1. |
| `scale` | `[x, y]`, default `[1, 1]`. |
| `offset` | `[x, y]`, default `[0, 0]`. |
| `weight` | 0 to 1, default 1. |
| `tracks` | `scale`, `offset` and `weight`, in the same form as other tracks. |

- `u = scale.x * (px / W + offset.x)`, `v = 1 + scale.y * (py / H - offset.y)`.
- `px`, `py` are the pixel position from the drawing view's left and top; `W`, `H` are its size.
- Colour moves toward the layer's colour by layer alpha x `weight`; surface alpha is unchanged.
- Applies to the lit colour, after `combine`, the view-angle ramp and tints, and before fog.
- More than 2 entries: the first 2 are used, with one log line.
- A bad or missing `path` drops only that layer.
- Ignored with a log line on `distortion` and `screenColor` surfaces.
- Without OpenGL 3 sampler objects, or if the shaders fail to compile: one log line, no layers.
- The vertical direction has not been compared with the game these effects come from.

### Bloom (glare)

A surface with `glare` above 0, or a `tracks.glare` key, glows in the world view. Since 2026-12-13. Warcraft III has no equivalent.

| Topic | Rule |
|---|---|
| Values | `glare` is a number, 0 or more, default 0; inside the playing sequence `tracks.glare` overrides it. |
| Bad values | A bad field is dropped; a bad or negative key drops the whole track. One log line each. |
| No glow | `Modulate` and `Modulate2x` layers, `distortion` and `screenColor` surfaces, ribbons, particle emitters. |
| Hidden surfaces | A surface hidden by another surface's `hideOtherLayers` does not glow. |
| Player option | Options row "Bloom", default On. |
| Off for one run | Launch argument [`-nobloom`](launch-arguments.html#diagnostic-switches). |

### Soft edges (`softDistance`)

A translucent surface with `softDistance` above 0 fades where it meets the ground, cliffs or opaque models. Since 2026-12-14. Warcraft III has no equivalent.

| Topic | Rule |
|---|---|
| Fade | Full from `softDistance` world units in front of what is behind it, measured along the view; gone where they meet. |
| Water | Not counted: there is no fade at the water surface. |
| View | World view only; portraits and UI models are not faded. |
| Blend, Additive, AddAlpha | Alpha fades. |
| Modulate, Modulate2x | Colour fades toward white (Modulate) or 50% grey (Modulate2x). |
| Glow | [Bloom](#bloom-glare) fades with the surface. |
| Ignored, one log line | Opaque layers (filter None or Transparent) and surfaces without a depth test. |
| Not covered | Particles, ribbons, HD materials, `distortion` and `screenColor` surfaces. |
| Unavailable | Without OpenGL 3, with a multisampled (MSAA) window, or after a failed shader build or depth copy. |
| Off for one run | Launch argument [`-nosoft`](launch-arguments.html#diagnostic-switches). |

### Screen distortion

A surface with `"pass": "distortion"` bends the picture behind its mesh. Since 2026-11-29.

| Field | Effect |
|---|---|
| `textures` with `role` `normal` | Required, `.tga` only: R shifts x, G shifts y, A masks. |
| `distortion`, `tracks.distortion` | Strength as a fraction of the world view, default 0; the track wins. |
| `normal0Scale`, `normal1Scale`, `maskScale` | `[u, v]` tiling of both normal lookups and the mask; the second swaps U and V. |
| `normal0Offset`, `normal1Offset`, `maskOffset` | `[u, v]` offsets, also as `tracks`; the track wins. |
| `maskUvSet` | UV set of the mask, 0 (default) or 1. |
| `vertexColor` | R scales the strength, A is the blend weight. |
| `tracks.opacity` | Scales the strength, 0 to 1; replaces the layer alpha. |
| `twoSided`, `hideOtherLayers` | As on colour surfaces. |

- Bent: terrain, cliffs, water and opaque draws. Translucent draws, particles and ribbons stay sharp on top.
- Only the world view shows it, not portraits, UI models or the minimap. Distortion surfaces never bend each other.
- An accepted surface's MDX layer is not drawn; another surface's `hideOtherLayers` does not hide the distortion.
- A dropped surface, for example without a usable normal texture, leaves its MDX layer drawing as authored.
- Make that MDX layer invisible (Blend, alpha 0 texture, no depth write), since Warcraft III shows it.
- At most 32 distortion surfaces per model; HD materials draw none.
- Launch argument `-nodistortion` draws none; accepted layers stay hidden.
- Without OpenGL 3 sampler objects, with a multisampled window or after a failed colour copy or shader build, none are drawn.

### Screen colour (`screenColor`)

A surface with `"pass": "screenColor"` turns what is seen through its mesh grey, negative or both. Since 2026-12-04; only partly tested in game.

| Field | Accepted values |
|---|---|
| `mode` | `grey` (default, also `gray`), `negative` or `greyNegative`. |
| `amount`, `tracks.amount` | 0 to 1, default 1. |
| `tint`, `tracks.tint` | `[r, g, b]`, each 0 or more, default `[1, 1, 1]`. |
| `edgeSoftness` | 0 to 1, default 0. |
| `vertexColor`, `tracks.opacity` | As on other surfaces. |
| `hideOtherLayers` | As on colour surfaces. |

- Greys the world including translucents, particles and ribbons; weather stays coloured. World view only.
- Translucents in front of the sphere, inside its outline, usually turn grey too. Opaque objects in front stay coloured.
- `keepColor` on a translucent colour layer keeps that layer's own colour; see below. The look is not yet accepted.
- With the camera inside, the view through the wall is affected. Instances with such a surface are never culled.
- Launch argument `-noscreencolor` draws none.
- An accepted surface's MDX layer is not drawn. A dropped surface leaves its layer drawing as authored.
- At most 32 `screenColor` surfaces per model; HD materials draw none.
- Make that MDX layer invisible (Blend, alpha 0 texture, no depth write), since Warcraft III shows it.

#### Staying coloured (`keepColor`)

Set `"keepColor": true` on the colour surface of the layer to exempt. Warcraft III has no such field.

| Topic | Rule |
|---|---|
| Effect | The layer keeps its own colour inside every sphere; what shows through it still changes. |
| Draw order | Drawn after the spheres, so translucents in front of it appear behind it. Opaque objects still hide it. |
| No effect | Opaque layers (filter None or Transparent), HD materials, particles, ribbons (also `ribbons` entries). |
| One log line each | Non-boolean value, opaque layer, `distortion` or `screenColor` surface, HD geoset. |

### Ribbons (`ribbons`)

Each entry in the root `ribbons` list changes one ribbon emitter. Since 2026-11-25.

| Key | Effect |
|---|---|
| `ribbon` | Required: index in the MDX ribbon emitter list. |
| `uvScroll` | `[u, v]` in texture units per second; positive `u` moves the texture toward the head. |
| `ageColor` | Stops `[age, r, g, b, a]` multiplying the ribbon's MDX colour and alpha per segment. |

- `uvScroll` needs rows = columns = 1 and the layer texture's wrap flag on each scrolled axis.
- The scroll runs on each model instance's animation clock: it continues on a held last frame and stops at time scale 0.
- `age` runs from 0 (newest) to 1 (oldest); list stops in ascending order. Values blend linearly.
- Outside the stops the first or last value holds; equal ages make a step, and the later stop wins.
- Colour and alpha components are clamped to 0..1.
- A bad or duplicate `ribbon` index drops the entry; bad, empty or unsorted stops drop only `ageColor`.
- An unusable `uvScroll` or a dropped entry or field logs one line.
- Ribbons ignore `surfaces`. A ribbon without an entry draws as before.

```json
{ "version": 1, "surfaces": [ {
  "geoset": 0, "layer": 0, "vertexCount": 4, "depthWrite": false,
  "textures": [ { "role": "color0", "path": "war3mapImported\\ring_sa.tga" } ],
  "tracks": { "opacity": { "keys": [[0, 1], [1000, 0]] } }
} ] }
```

### Bone physics (`physics`)

Named bone chains swing like hair, cloaks, tails or ropes, on units and effects. It changes only the drawing, never gameplay. Since 2026-12-08.

```json
{ "version": 1, "physics": { "version": 1, "chains": [
  { "name": "tail", "bones": ["tail01", "tail02", "tail03"],
    "stiffness": 0.1, "damping": 0.1, "gravity": 0, "maxBendDegrees": [30, 30, 45] }
] } }
```

| Field | Meaning |
|---|---|
| `physics.version` | Required, 1. |
| `name` | Optional label used in log lines and by `ties`. |
| `bones` | Required node names, root to tip, ignoring letter case; each is the parent of the next. |
| `mode` | Optional: `physics` (default, swings) or `wave` (steady sine motion). Any other value refuses the chain. |
| `wave` | Object of wave settings, see below; on a `physics` chain it moves the pose the chain swings toward. |
| `stiffness` | 0 to 1, default 0.1: pull back to the model's bind pose, per 1/60 s. |
| `damping` | 0 to 1, default 0.1: speed lost per 1/60 s. |
| `maxBendDegrees` | 0 to 180, default 180: largest bend of each bone from its bind direction. |
| `gravity` | World units per second squared, default 0. |
| `tipLength` | Model units past the last bone's pivot; default is the last segment's length. |
| `clipStrength` | Object of sequence name prefix to 0..1, default 1; 0 plays the keyed animation, 1 swings or waves. |

`stiffness`, `damping` and `maxBendDegrees` take one number or a list with one value per bone.

Swinging chains can stay out of simple shapes on the body and above the ground. Since 2026-12-08.

```json
{ "version": 1, "physics": { "version": 1, "substeps": 2,
  "colliders": [ { "name": "hips", "bone": "pelvis", "shape": "capsule", "a": [0, 0, -10], "b": [0, 0, 20], "radius": 18 } ],
  "chains": [ { "bones": ["tail02", "tail03"], "colliders": ["hips"], "pointRadius": 3, "floor": true } ]
} }
```

| Collision field | Meaning |
|---|---|
| `physics.substeps` | 1 to 8, default 1: finer solver steps for better collision. |
| `physics.colliders` | Up to 32 shapes, each fixed to a model node. |
| Collider `name`, `bone` | Required: a unique label and the node the shape follows. |
| Collider `shape` | `sphere` (default) or `capsule`. |
| Collider `a`, `b` | Offsets from the node's pivot in model axes: sphere centre or capsule ends. `a` defaults to zero. |
| Collider `radius` | Required, above 0, in model units. |
| Chain `colliders` | Names of the shapes this chain avoids; not shapes on its first bone or below it. |
| Chain `pointRadius` | 0 to 1000, default 0: thickness at each bone's far end; one number or one per bone. |
| Chain `floor` | `true` keeps the chain above the unit's own height; default `false`. |

By default only bone end points collide, not the links between them. `wave` mode chains do not collide.

Cloth such as a cloak can opt in to more collision. Since 2026-12-10.

```json
{ "version": 1, "physics": { "version": 1,
  "colliders": [ { "name": "hips", "bone": "pelvis", "radius": 18 } ],
  "chains": [
    { "name": "cloakL", "bones": ["cloakL1", "cloakL2"], "linkCollision": true,
      "outside": { "direction": [-1, 0, 0], "colliders": ["hips"] } },
    { "name": "cloakR", "bones": ["cloakR1", "cloakR2"] }
  ],
  "ties": [ { "chains": ["cloakL", "cloakR"], "slack": 0.1 } ]
} }
```

| Cloth field | Meaning |
|---|---|
| Chain `linkCollision` | `true` makes the links between points collide too; default `false`. |
| Chain `outside` | Shapes the chain stays on one side of. |
| `outside.direction` | Required: that side as `[x, y, z]` in model axes, not all zero; turns with the chain's parent node. |
| `outside.colliders` | Required: shape names, tested one-sided, also if listed in `colliders`. |
| `physics.ties` | Up to 64 ties that stop neighbouring chains from separating. |
| Tie `chains` | Two different chain names, ignoring letter case; their first bones need the same parent. |
| Tie `slack` | 0 to 10, default 0.1: allowed stretch, as a share of the bind pose distance. |

- Use `outside` only where the inner side is clear, such as back panels; on front or side strips it pushes cloth over a lifted leg.
- Ties only pull together. Fast or squeezed cloth can still dip slightly into a shape.
- `wave` mode chains ignore `linkCollision` and `outside` and cannot be tied.

Each bone in a wave rotates back and forth, a little later than the bone before it. Since 2026-12-08.

```json
{ "name": "serpent", "mode": "wave", "bones": ["neck01", "neck02", "neck03"],
  "wave": { "amplitudeDegrees": 15, "frequencyHz": 0.8, "delaySecondsPerBone": 0.1, "axis": "z", "tipFalloff": 0.5 } }
```

| `wave` field | Meaning |
|---|---|
| `amplitudeDegrees` | 0 to 180, default 15: peak rotation of one bone. |
| `frequencyHz` | 0 to 20, default 1: cycles per second. |
| `delaySecondsPerBone` | -10 to 10, default 0.1: lag per bone; negative makes the tip lead. |
| `axis` | `x`, `y` or `z` (default), in the bone's own space. |
| `tipFalloff` | 0 to 1, default 0: share of the amplitude lost at the last bone. |

A `wave` mode chain ignores `stiffness`, `damping`, `gravity`, `maxBendDegrees` and `tipLength`, and moving the model adds no swing.

| Topic | Rule |
|---|---|
| Keyed animation | On chain bones, at strength 1 swinging or waving replaces keyed rotation and translation; keyed scale still applies. |
| `clipStrength` names | Matches names starting with the key, ignoring case; the longest wins. Changes fade over up to 0.15 s. |
| Bones allowed | Bones or helpers with unique names; no billboarding or "don't inherit" flags; one chain each. |
| Limits | 32 chains per model, 64 bones per chain. A one-bone chain needs a parent bone. |
| Models without sequences | Never simulate or wave. |
| Time | Follows the animation speed; at speed 0 swinging chains move rigidly and waves stand still. |
| Swinging chains reset | On first draw, after being off screen or hidden, or after a jump over 256 units. |
| Errors | The model still loads; a bad chain, collider or field is logged with `[physics]`. |
| Turn off | Launch argument `-nobonephysics` shows the keyed motion. |

## Effect packs (`.wmpack`)

A `.wmpack` file bundles models with their textures and sidecars, and works like a read-only folder in asset paths. Warcraft III cannot load it. Since 2026-11-28.

| Topic | Rule |
|---|---|
| Path | `war3mapImported\Shot.wmpack\Shot.mdx` names entry `Shot.mdx` in that pack; write `\\` in Lua strings. |
| Where it works | Script and object data paths: `AddSpecialEffect`, `Preload`, model art, icons, `BlzFrameSetTexture`. No new native. |
| Contents | `.mdx` models, `.blp`, `.tga` and `.dds` textures, `.wmfx.json` sidecars, `meta.json`; no sounds. |
| Model versions | MDX 800, and since format 1.1 (2026-12-04) MDX 1000 or newer. A wrong version code logs one `[wmpack]` line and still loads. |
| DDS textures | DXT1 and DXT5 with a DX9 header are verified; DX10 headers and BC7 are not. |
| Entry names | Exact, ignoring letter case; `/` equals `\`. No `.blp` or `.dds` substitution inside a pack. |
| Model name variants | The `.mdl` to `.mdx` swap and the `_portrait`, `_V0` and `_V1` variants still apply. |
| No extension | A texture path asks for `.blp`, a model path for `.mdx`. |
| Which file wins | A loose file at the exact full path wins over the pack entry. |
| Finding the pack | Like any file, map before game data; packs with the same path are never merged. |
| Textures and child models | A packed model looks in its own pack first, then in normal map and game data. |
| Sidecar | A packed model reads `Shot.wmfx.json` only from its own pack, never a loose file. |
| Team colour | Replaceable textures are never taken from the pack. |
| Disabled icons | Not taken from the pack; ship the `DIS` file under `ReplaceableTextures\CommandButtonsDisabled\`. |
| Path without an entry | `Shot.wmpack` alone loads nothing and logs one line. |
| Errors | A missing or broken pack logs one `[wmpack]` line; a missing entry acts like a missing file. |
| Packer | WarMash ships no packer for map authors. |

## Hot reload

For map development, Lua only: the running game takes edited scripts without a restart. Not in Warcraft III.

- **Start:** **Run Map** in the WarMash VS Code extension, or `warmash run --hotreload`.
- **Mark:** make `--@hotreload` the first line of each file that may reload.
- **Reload:** save, then press **Ctrl+F5** in the game or type `-reload` in the chat.
- **Off:** normal play, network games and replay playback. A hot-reload game records no replay.

What objects that already exist pick up:

| Picked up | Not picked up |
|---|---|
| New methods and fields on global tables and classes | Closures made in constructors (new objects get the new ones) |
| A named function already given to a timer or trigger action | Anonymous functions already given to a timer or trigger |
| Values the file assigns while loading (counters reset) | Local copies, such as `local f = Spell.damage` |

Watch out:

- A function also held in a second place keeps its old code in existing timers if only one holder changed.
- Timers, triggers and other handles created while the file loads can run twice; the game warns.
- A changed unmarked file, or a new file, shows "restart needed".
- A syntax or runtime error keeps the old code of that file; handles it already created remain.

## Planned

Direction only, no design yet: a Lua-facing custom UI API (beyond the Frame API that follows WC3) and WarMash's own extended native API on top of `common.j` and the `Blz*` natives.

## Runtime extensions without the prefix

These exist today and predate the prefix rule. They are described in the rows of the [differences page](wc3-differences.html):

- `require`, `package.preload` and `package.loaded` in Lua maps (Lua runtime).
- `GroupEnumUnitsInRangeOfUnit` and its `Counted` form (Regions and unit groups).
- `SetAbilityDisabled`, `SetAbilityIconShowing` and the extra disable type `ConvertAbilityDisableType(7)` (Abilities and spells).
- `SetUnitAnimationToWalk` (Units and heroes).

Except for the first entry (`require` and `package`), a Lua map cannot call these: they are declared only in the ability API scripts, which the Lua loader does not read.
