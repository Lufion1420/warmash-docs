---
title: Camera, effects and sound
nav_order: 9
parent: Differences from Warcraft III
---

# Camera, effects and sound
{: .no_toc }

## Camera

| Native | Status | What differs |
|---|---|---|
| Camera setup field slots 7 to 13 | gap | Accepted and ignored. |
| `SetCameraField`, `AdjustCameraField` | unverified | Interpolated over the duration; Insert and Delete drop the script values. |
| `CAMERA_FIELD_ANGLE_OF_ATTACK` at exactly 270 | bugfix | Billboards and particle quads draw at full size, not half; view-angle effects are corrected. |
| `CAMERA_FIELD_ROLL` and the local pitch, yaw and roll fields | stored-only | The view does not change. |
| `GetCameraField` | unverified | Radians for angles. |
| `GetCameraEyePositionX/Y/Z/Loc`, `GetCameraTargetPositionX/Y/Z/Loc` | unverified | Implemented. |
| Camera target height over terrain, `GetCameraTargetPositionZ` | bugfix | Follows smoothed terrain including cliffs, ignoring water and deformations; the exact smoothing is unverified. |
| `GetCameraField`, camera eye and target getters during replay playback | deliberate | They return the recorded player's values, not your viewing camera. |
| `SetCameraPosition` | bugfix | Cancels a running pan. |
| `CAMERA_FIELD_ZOFFSET` | deliberate | Replaces the preset height until the camera is reset. |
| Mouse wheel zoom | deliberate | Changes only the distance (WC3 steps presets and changes the angle); zoom-out limit is the larger of the largest preset and 5000, and a script distance widens it. |
| `GetCameraField(CAMERA_FIELD_TARGET_DISTANCE)` | deliberate | Returns the wheel-zoomed distance; a script distance replaces the wheel zoom, and a camera reset clears it. |
| Wheel and script camera fields | deliberate | The wheel keeps script angle, rotation, field of view and far plane; Insert and Delete presets still use their own far plane. |
| `CAMERA_FIELD_FARZ` | deliberate | The far plane is raised when the view needs more, so zooming out no longer cuts the ground to black; larger values apply, `GetCameraField` returns the set value. |
| `CameraSetupApplyForceDurationWithZ` | works | Height changes linearly over the duration; a camera move, scroll or plain z set cancels it and keeps the height reached. |
| `PanCameraToWithZ`, `PanCameraToTimedWithZ` | bugfix | Z is an absolute target height floored at the ground, advancing only while xy moves; the floor is the smoothed camera ground. Was additive. |
| `PanCameraToWithZ` height after the pan | unverified | Persists until `ResetToGameCamera`, `CAMERA_FIELD_ZOFFSET` or a `CameraSetupApply*WithZ`; WC3 not confirmed. |
| `ResetToGameCamera(d)` | bugfix | Z offset and target height return to default linearly over d; a timed pan stops; the additive z offset is cleared too. |
| `PanCameraTo`, timed `CameraSetupApply` pan | bugfix | Pan at 3000 units/s (measured for `PanCameraTo` only; the `CameraSetupApply` speed is unverified). |
| `SetCameraTargetController` with inherit orientation | bugfix | The camera sits behind the unit and turns with its facing (the angle was converted wrongly). |
| Camera height around `WmsCameraFollowUnit` | deliberate | Exact ground while following, then eases over 0.5 s; instant camera jumps snap. |
| `CameraSetSourceNoise`, `CameraSetTargetNoise` and their Ex forms | bugfix | A sinusoidal sway (shape inferred). |
| Camera bounds | unverified | The target is clamped every frame, as in a Reforged run. |
| `BlzCameraSetupApplyForceDurationSmooth`, `BlzCameraSetupGet/SetCameraType`, `BlzCameraSetupGet/SetLabel`, `BlzGet/SetCameraAllowsHotkeyTargetLock`, `CameraSetDepthOfFieldScale`, `CameraSetFocalDistance`, `CameraSetSmoothingFactor`, `Get/SetCameraFieldControlledByInput`, `SetCameraQuickPosition`, `SetCameraRotateMode`, `SetCinematicCamera`, `StopCamera` | gap | Not implemented (16 natives). |

## Special effects and sound

Effects attached to a unit ignore position, orientation and alpha. Images are not drawn.

### Special effects

| Native | Status | What differs |
|---|---|---|
| `BlzSetSpecialEffect*` position, scale, orientation, colour, alpha, time and `BlzPlaySpecialEffect` | works | Angles in radians, colour 0 to 255; a missing animation falls back to Stand. |
| Position, orientation or alpha natives on an attached effect | deliberate | Ignored without a crash (Reforged reportedly crashes). |
| Effects on bones of a faded-out geoset | bugfix | Drawn at their current spot, not frozen. |
| `BlzSpecialEffectAddSubAnimation`, `RemoveSubAnimation`, `ClearSubAnimations` | partial | `ROOTED`, `ENTANGLE` and `BERSERK` are ignored. |
| `AddSpecialEffectTarget` attachment names | unverified | Case-insensitive token match; an unknown name attaches to origin. |
| `AddSpecialEffectTarget` with a missing model | unverified | Returns a null handle (nil in Lua). |
| Attached effects when a unit changes model (skin, morph, Polymorph) | unverified | They move to the matching point of the new model, else origin; Reforged may lose them. |
| `DestroyEffect` | bugfix | Death plays once, at once; particles fade out. Effects of removed units are freed next frame. |
| Effect whose model has no Stand | unverified | Holds its last frame until `DestroyEffect`. |
| Effect with only Birth and Death | bugfix | Appears once and holds its last frame; before, Birth restarted in a loop. Reforged: pulses until destroyed. |
| `DestroyEffect` at time scale 0 | deliberate | Death plays at speed 1 so the effect is removed. |
| `BlzSetSpecialEffectAlpha`, `BlzSetSpecialEffectColor` on particles | unverified | Do not reach particles and ribbons. |
| `BlzSetSpecialEffectPositionLoc`, `BlzResetSpecialEffectMatrix` | gap | Not implemented. |
| Drawn position of a moved effect | deliberate | Smoothed between ticks; getters return the script value. |
| Global sequences of a held effect | bugfix | Keep running, as seen in Reforged. |
| One-shot engine art off-screen | bugfix | Finishes and leaves. |
| `BlzPlaySpecialEffect` with a type other than STAND or WALK | deliberate | Plays once, then Stand. |
| `BlzSetSpecialEffectTimeScale(e, 0)` with `BlzSetSpecialEffectTime` | bugfix | The set frame is held. |
| `AddSpecialEffect`, `AddSpecialEffectLoc` with an empty model path | bugfix | Returns an invisible handle instead of nil, placed on ground or walkable surface. |
| `CreateImage` family | stored-only | State is kept; nothing is drawn. |
| `TerrainDeformCrater`, `TerrainDeformRipple`, `TerrainDeformWave`, `TerrainDeformRandom` | works | Deform the visible ground; bad input or too many active deformations return a null handle. |
| `TerrainDeformStop`, `TerrainDeformStopAll` | unverified | Finished permanent shapes stay; a growing shape keeps growing while fading. |
| `TerrainDeform*` shapes and overlaps | unverified | Ripple, Wave and Random shapes are WarMash's own; overlapping deformations add; `count` is ignored. |
| `TerrainDeform*` scope | unverified | Pathing, fog, camera, doodads, `GetUnitFlyHeight` and water ignore deformations; `SetWaterDeforms` is not implemented. |

Details:

- `TerrainDeform*`: `GetLocationZ` and the z of script-created effects and destructables include the offset.
- Limits: 256 active deformations and a total area budget; temporary ones vanish at once when `duration` ends.

### Lightning

| Native | Status | What differs |
|---|---|---|
| `MoveLightningEx` | bugfix | Moves both ends of the bolt, the target included. |
| `GetLightningColorR`, `G`, `B`, `A` | works | Return the bolt's colour; 0 for a nil or destroyed bolt. |

### Weather

| Native | Status | What differs |
|---|---|---|
| `AddWeatherEffect`, `EnableWeatherEffect` | partial | Draw particles from `TerrainArt\Weather.slk` and play its ambient sound; effects start disabled. |
| `RemoveWeatherEffect` | works | Clears the effect and its particles at once. |
| `EnableWeatherEffect(e, false)` | unverified | No new particles; live ones finish. |
| `AddWeatherEffect` with a null rect or unknown id | unverified | Returns nil and logs once; Reforged-only ids missing from the loaded data are unknown. |
| `RemoveWeatherEffect`, `EnableWeatherEffect` on a nil or removed handle | unverified | Does nothing. |
| Weather look and density | unverified | Not measured; particles appear only near the camera target. |
| Weather particle limit | deliberate | At most 20000 live particles in total; later effects get fewer. |
| Animated weather textures | unverified | The last image of the animation is never shown. |
| Weather over fog of war and black mask | unverified | Drawn on top of both; Warcraft III behavior is not confirmed. |
| Hidden scenery in unexplored areas under weather | unverified | Shows as dark silhouettes against the particles. |
| Weather during pause or changed game speed | gap | No game pause (`PauseGame` is a stub) or game-speed effect exists to scale weather. |
| Weather ambient sound | unverified | One 2D loop per sound label while an enabled effect with intensity above 0 overlaps the camera area. |
| Weather set in map or region settings | unverified | Not read; only the map script creates weather, as editor-generated scripts do. |
| `GetHandleId` on weather effects | deliberate | Counts from 0x50000000; creating inside a `GetLocalPlayer` block shifts later weather ids on that client. |

Details:

- Weather ambient sound: volume comes from the sound data row; no fade, and overlapping effects are not louder.
- [`WmsStopWeather`](../warmash-extensions.html) ends the effect's part in the sound at once.

### Models and textures

| Native | Status | What differs |
|---|---|---|
| MDX texture wrap flags | bugfix | Applied per model; one model no longer changes another. |
| MDX texture animation id out of range | unverified | Ignored instead of failing the model. |
| MDX texture animation scale | unverified | U scales with the key's x, V with its y. |
| Skinned MDX v1400+ models | partial | Bone weights now work; Reforged HD materials draw diffuse texture only, and many stock v1800 models fail to load. |
| Geoset alpha and colour animations on LOD models | bugfix | They and bone geoset references now apply to the right geoset. |
| `Preload` with a model path | bugfix | Loads the model for `AddSpecialEffect`. |
| Effect model preload at map load | deliberate | Model paths in the script are loaded during the loading screen; `-nopreloadfx` turns it off. |
| Ribbon with no visibility key in the animation | unverified | Does not emit. |
| Splats and ribbons under distance fog | bugfix | Each uses its own fog setting; no flicker. |
| Models spawned by model events (gibs, blood) | unverified | Leave within 5 s of their end. |
| TGA types 3, 10 and 11, other origins | bugfix | Load. |
| 32-bit TGA with 0 alpha bits | unverified | The 4th byte is alpha if any pixel uses it. |
| TGA above 8192x8192 | unverified | Rejected. |
| JPEG BLP with an implausible size | deliberate | Decoded the old way; no visible difference. |
| `.wmpack` asset paths | deliberate | Load from a WarMash [effect pack](../warmash-extensions.html#effect-packs-wmpack); Warcraft III cannot load packs. |
| Texture path without extension, dot in a folder name | bugfix | `.blp` is appended; the folder's dot is no longer read as an extension. |

### Sound

| Native | Status | What differs |
|---|---|---|
| `StopSound` | gap | Stops at once, ignoring `fadeOut`; on stacked one-shots only the newest stops. |
| `KillSoundWhenDone`, `SetSoundVolume`, `ClearMapMusic` | partial | Ignore label and MIDI sounds; `SetSoundVolume` reaches only the newest of stacked one-shots. |
| `StartSound` on a playing looping sound | unverified | Does nothing; a refused start is retried by the next call. |
| Decoded sound data | deliberate | Shared per file; only memory and start time differ. |
| `CreateSound` decoding | deliberate | The handle is valid at once and the file decodes in the background; a `StartSound` before that finishes plays a frame or so late. |
| `TriggerWaitForSound`, `GetSoundDuration` on a decoding sound | deliberate | The wait still counts from `StartSound`; the duration call decodes the sound right away. |
| `CreateSoundFromLabel` | deliberate | The file loads at the sound's first play. |
| `CreateSoundFromLabel("AmbientSoundTestWind", ...)` | bugfix | The 1.29 wind sound row is now found; this call was not run. |
| `SetSoundPosition` | partial | Moves a playing 3D sound at once and detaches it; label and MIDI sounds ignore it. |
| `SetSoundDistances` | partial | The minimum applies to playing 3D sounds; the maximum is unused; label and MIDI sounds ignore it. |
| `SetSoundDistanceCutoff` | partial | Applies to playing 3D sounds; label and MIDI sounds ignore it. |
| Stop-when-out-of-range sound beyond its cutoff | unverified | A playing one is silenced, not stopped; one started out of range is not played. |
| `AttachSoundToUnit` | unverified | A playing 3D sound follows the unit; 2D, label and MIDI sounds ignore the call. |
| `StartSoundEx` | deliberate | Same as `StartSound`; the fade-in is ignored. |
| `SetSoundChannel`, `SetSoundConeAngles`, `SetSoundConeOrientation`, `SetSoundVelocity`, `SetSoundParamsFromLabel`, `SetSoundDuration`, `SetSoundPitch` | stub | Do nothing. |
| `NewSoundEnvironment` | stub | Only writes a log message; the sound environment does not change. |
| `SetCameraOrientController` | stub | Does nothing; WC3 shows no visible effect either (measured). |
| 3D script sounds with a reference distance | deliberate | They now fade with distance, like unit sounds. |
| Sounds never killed | bugfix | Released when the map closes. |
| 3D sound distance | unverified | Measured from the camera target. |

Details:

- `AttachSoundToUnit`: follows corpses, and hidden or loaded units; a removed unit, or a corpse that has decayed away, leaves the sound at its last position.
- `AttachSoundToUnit`: a null unit detaches, and so does a later `SetSoundPosition`.
