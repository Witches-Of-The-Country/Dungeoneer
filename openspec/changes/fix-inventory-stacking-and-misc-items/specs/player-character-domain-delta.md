# Delta Spec: `player-character-domain`

> **Change ID:** `fix-inventory-stacking-and-misc-items`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

### Inventory Unequip Re-Stacking (`UC5` / `InventoryService`)
- When a `CharacterItem` transitions from `equipped = true` to `equipped = false` (via explicit unequip or slot-conflict auto-unequip), `InventoryService` MUST check for an existing unequipped `CharacterItem` with the same `itemId` on that character.
- If found, the existing unequipped stack's `quantity` is incremented by the unequipped item's `quantity`, and the redundant `CharacterItem` row is deleted.

### Non-Equippable `MISC` Category & Item `defaultSlot`
- `Item` supports `itemCategory = 'MISC'` for non-equippable utility/adventuring items (e.g., kits, tools, arcane/holy foci, pouches).
- Attempting to equip (`equipped = true`) a `MISC` item MUST be rejected with a validation error (RFC 7807 `ProblemDetail` 400/422) rather than falling back to `EquipmentSlot.CHEST`.
- `Item`, `CreateHomebrewItemRequest`, `ItemDto`, and `CharacterItemDto` expose an optional `defaultSlot` (`EquipmentSlot`) for `WEAPON`, `ARMOR`, and `EQUIPMENT` items. `MISC` items MUST NOT have a `defaultSlot`.
- `InventoryService.resolveSlotForItem` checks `item.getDefaultSlot()` before falling back to type/name inference.
