---
title: Selection, input, items and shops
nav_order: 6
parent: Differences from Warcraft III
---

# Selection, input, items and shops
{: .no_toc }

## Selection and input

Selection works for the local player only. Mouse and key events are not synced: orders issued from them would desync a multiplayer game.

| Native | Status | What differs |
|---|---|---|
| `SelectUnit`, `ClearSelection`, `GroupEnumUnitsSelected`, `IsUnitSelected` | works | No 12-unit cap; `GroupEnumUnitsSelected` sees changes only on a later turn, as in Reforged. |
| Selection events (`EVENT_PLAYER_UNIT_SELECTED`, `DESELECTED` and the unit forms) | bugfix | Fire on every path, once per frame; `RemoveUnit` fires no deselect, as in Reforged. |
| `SyncSelections` | stub | Does nothing (single client). |
| `EnableSelect`, `EnablePreSelect`, `EnableDragSelect`, `BlzEnableSelections` | stored-only | Selection keeps working normally. |
| `BlzIsSelectionEnabled`, `BlzIsSelectionCircleEnabled` | stored-only | Return the stored values. |
| `BlzIsUnitSelectable` | bugfix | False for Locust units. |
| Clicking an item or destructable | bugfix | Empties the unit selection. |
| Mouse events and `BlzGetTriggerPlayerMouse*` | partial | Local player only; move fires at most once per tick. |
| Portrait click with a unit-target command armed | works | Targets the selected unit. |
| `BlzTriggerRegisterPlayerKeyEvent` and key getters | partial | One fire per press and release, no repeat, no Windows key. |
| F1 to F3 | unverified | Select the nth hero; a second press centres the camera without a pan. |
| F4 to F7 | deliberate | Also select heroes 4 to 7 (stock WC3 has F1 to F3). |
| Input events during replay playback | deliberate | Your chat, selection, frame, key, mouse and dialog input is ignored; recorded input plays. |

## Items and shops

Shop purchases by script or UI work; the stock rules are unverified. Sell and pawn events fire; `EVENT_UNIT_USE_ITEM` fires on item use.

| Native | Status | What differs |
|---|---|---|
| Destructable and item natives with a nil handle (`RemoveDestructable`, `KillDestructable`, `GetDestructableX`, `GetItemX`, `SetItemPosition`, `UnitRemoveItem` and similar) | bugfix | Setters do nothing and getters return 0, as in Warcraft III; a second `RemoveDestructable` is a no-op. |
| `ShowDestructable` | gap | `false` hides and blocks targeting; pathing and height (also `GetLocationZ`) stay, though documented Warcraft III drops height. |
| `RemoveDestructable` in that destructable's death trigger | bugfix | Removes it once without an error. |
| `QueueDestructableAnimation`, `SetDestructableAnimationSpeed` | unverified | Queued animation plays after the current one ends; speed persists across animation changes. Not checked visually. |
| `SetDestructableMaxLife` | unverified | Current life stays unless above the new maximum, then it is clamped; a maximum of 0 or less never kills. |
| `GetDestructableName`, `IsDestructableInvulnerable` | works | Name is the raw type name, no TRIGSTR lookup; invulnerable reads the `SetDestructableInvulnerable` flag. |
| `BlzSetItemName`, `BlzSetItemDescription`, `BlzSetItemTooltip`, `BlzSetItemExtendedTooltip`, `BlzSetItemIconPath`, `BlzGetItemTooltip`, `BlzGetItemExtendedTooltip` | works | Per-item overrides; a script icon also replaces the disabled icon. |
| `UnitDropItemPoint` | unverified | Returns true and drops on a later tick; false for a unit that cannot move when the point is out of drop range. |
| `UnitAddItem`, `UnitHasItem` | bugfix | `UnitAddItem` returns a boolean. |
| `UnitAddItemById`, `UnitAddItemToSlotById` on a dead unit | bugfix | Return nil and create no item, as measured; `UnitAddItem` returns false (inferred). |
| `UnitAddItemToSlotById` with a negative or huge slot | bugfix | No longer raises an error; negative counts as the first slot, a large number wraps around. |
| `UnitUseItem`, `UnitUseItemTarget` | deliberate | False when the order is refused (a potion at full life); Reforged returns true. |
| `UnitUseItemPoint` | deliberate | True when the order is accepted; WC3 always returns false. |
| `IssueNeutralImmediateOrderById` | partial | Buys items and units; no rally point or tavern revive yet. |
| `EVENT_PLAYER_UNIT_SELL`, `EVENT_PLAYER_UNIT_SELL_ITEM`, `EVENT_UNIT_SELL`, `EVENT_UNIT_SELL_ITEM` | bugfix | Fire synchronously during the purchase, on the shop and its owner; order against the pickup event is unmeasured. |
| `EVENT_PLAYER_UNIT_PAWN_ITEM`, `EVENT_UNIT_PAWN_ITEM`, `GetSellingUnit`, `GetBuyingUnit`, `GetSoldItem` | works | Fire before the drop event, inline within pawn range; seller is the hero, buyer the shop; a nested pawn of the same item is ignored. |
| Pawn payment | deliberate | Gold arrives in the same tick; Reforged pays about 0.2 s after the events on a walk-then-pawn. |
| `EVENT_UNIT_USE_ITEM`, `EVENT_PLAYER_UNIT_USE_ITEM` | bugfix | Fire on use (player event, then unit event), before the used-up drop; cast item spells fire once per landed effect. |
| Potion used by order `heal` | bugfix | Spends one charge and fires one USE. |
| `GetItemCharges` right after `UnitUseItem` | unverified | Shows the old count in the same thread; it updates later in the same tick. |
| `GetSpellAbilityId` in `EVENT_UNIT_USE_ITEM` | unverified | Returns 0. |
| Item spell cast by order string (`IssueTargetOrder(hero, "charm", u)`) | unverified | Now spends a charge at the landed effect; a cast without an effect keeps the charge. |
| `EVENT_UNIT_USE_ITEM` for powerups | unverified | Fires after the pickup events. |
| `UnitUseItemTarget` with a target far out of range | unverified | Returns false instead of walking in; WC3 behavior not confirmed. |
| `EVENT_UNIT_DROP_ITEM`, `EVENT_PLAYER_UNIT_DROP_ITEM` | unverified | Fire once per drop, before the item leaves; `UnitHasItem` is still true inside. Player event fires before the unit event, as in Reforged. |
| Drop events: what counts as a drop | bugfix | Ground drop, give, pawn or sell, drop natives, `RemoveItem`, used-up charges (charges 0) and death drops fire; slot swaps stay silent. |
| `RemoveItem` on an already removed item | bugfix | Does nothing. |
| `GetItemTypeId` after `RemoveItem` | bugfix | Returns 0 after the drop event, as in Reforged; an item a handler moved elsewhere is taken out again silently. |
| Drop event from inside its own handler | deliberate | A nested drop of the same item fires nothing; Reforged recurses. A death drop after the handler kills the dropper is silent. |
| Give item | unverified | Fires the drop event, then the receiver's pickup event. |
| `UnitRemoveItemFromSlot`, `UnitDropItemSlot`, `UnitDropItemTarget` | works | Implemented (were missing); `UnitDropItemSlot` swaps slots without an event. |
| `UnitDropItemTarget` onto a shop | works | Pawns inline within pawn range when the order would succeed, otherwise walks; a blocked nested pawn still returns true. |
| Drop natives on an undroppable item | gap | Return true. |
| Handler that kills the giver during a give | gap | The give still completes. |
| `IssueNeutralPointOrder`, `IssueNeutralPointOrderById`, `IssueNeutralTargetOrder`, `IssueNeutralTargetOrderById` | unverified | `neutralinteract` sets the shop selection for the ordering player only. |
| `IssueNeutralImmediateOrder` (string form) | gap | Not implemented on purpose. |
| `SetAllItemTypeSlots`, `SetAllUnitTypeSlots` | stub | Do nothing; there is no marketplace. |

### Item fields and item abilities

Field values belong to one item, not its type. Model, scale and tint writes change the ground item; priority and random choice writes have no effect.

| Native | Status | What differs |
|---|---|---|
| `BlzGetItemBooleanField`, `BlzGetItemIntegerField`, `BlzGetItemRealField`, `BlzGetItemStringField` and the `BlzSetItem...Field` forms | unverified | Per item; values survive drop, give, slot swap, death drop and revive. |
| Refused item field writes | unverified | Unknown or wrong field, negative max HP, NaN and infinity. |
| `ITEM_IF_MAX_HIT_POINTS` set to 0 | bugfix | Accepted; life reads 0 but the item stays and can be picked up, as measured. |
| `ITEM_IF_ARMOR_TYPE` outside 0 to 5 | bugfix | Stored and reads back as written, as measured. |
| `ITEM_IF_TINTING_COLOR_RED` outside 0 to 255 | bugfix | Keeps the low byte: -1 reads 255, 256 reads 0, as measured. |
| Green, blue and alpha item tint outside 0 to 255 | unverified | Keep the low byte, like red. |
| `ITEM_IF_PRIORITY`, `ITEM_BF_INCLUDE_AS_RANDOM_CHOICE` | stored-only | Stored and read back only; nothing is picked differently. |
| `ITEM_SF_MODEL_USED`, `ITEM_RF_SCALING_VALUE`, `ITEM_IF_TINTING_COLOR_RED`, `GREEN`, `BLUE`, `ALPHA` | bugfix | Change the ground item; portrait, inventory icon, shadow and selection circle keep the type's look. |
| `ITEM_RF_SCALING_VALUE`, item tint values | unverified | A written scale or tint channel, alpha included, replaces the type's; scale draws within 0 to 1000, reads back unchanged. |
| `ITEM_SF_MODEL_USED`: new model | unverified | Keeps position, facing, scale, tint, visibility and death progress. |
| `ITEM_SF_MODEL_USED`: empty or unloadable path | unverified | Keeps the drawn model and logs once; the getter returns the written path. |
| `ITEM_SF_MODEL_USED`: same path, other case or slashes | partial | Loads a second copy of the model and restarts the animation. |
| Timing of item model, scale and tint writes | partial | Drawn one frame later; a just-created item can show the type model for one frame. |
| Item tint under HD shaders, item scale on sphere hit shapes | gap | Both are ignored (from reading the code, not tested). |
| `BlzGetItemIntegerField` (armor type, tint), `BlzSetItemBooleanField` (perishable, powerup, random choice) | bugfix | Now answered and accepted; before they returned 0 or false. |
| `GetItemLevel`, `IsItemPawnable`, `IsItemPowerup` | bugfix | Read the individual item; `IsItemPawnable` ignored `SetItemPawnable` before. |
| `BlzItemAddAbility` | works | True on a ground item, as measured; false for duplicates and for unknown or uncreatable abilities. |
| `BlzItemAddAbility` on a ground item: next holder | unverified | The item keeps the ability; the next holder gets it, with written level field values. |
| `BlzItemAddAbility` on a held item | bugfix | Written field values now survive drop and re-pickup; `BlzGetItemAbility` returns it on the ground. |
| Field writes on a held item's built-in (not script-added) ability | unverified | Reset when the item is dropped. |
| `BlzGetItemAbility`, `BlzGetItemAbilityByIndex` on a ground item | deliberate | Return a script-added ability, else nil; Reforged returned nil, as measured. |
| `BlzGetItemAbility`, `BlzGetItemAbilityByIndex` | unverified | Nil for a removed holder; abilities created at pickup get a new handle each time. |
| Level field writes on item abilities | deliberate | Act at once on carried items; life and mana bonus writes change the carrier. |
| `BlzItemRemoveAbility` | works | Removes the ability from the item. |
| Field and item ability natives on a removed item | unverified | Getters return defaults; setters, adding and removing return false. |
| `SetWidgetLife` on an item with 0 or less | unverified | Fires death events, drops a carried item and removes its collision; handlers run after the drop. |
| `SetWidgetLife`, `ITEM_IF_HIT_POINTS` on a removed item | unverified | Changes nothing. |
| Unit morph while holding items | bugfix | Item abilities and bonuses stay; before, they were lost or subtracted twice. |
| Temporary buff damage bonuses (Avatar and similar) on a morph | gap | Still lost. |

Details:

- `ITEM_IF_ARMOR_TYPE` uses the `ConvertArmorType` numbers 0 to 5; other numbers are only stored.
- Each refused field is logged once.
