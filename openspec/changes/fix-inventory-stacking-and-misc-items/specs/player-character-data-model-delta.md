# Delta Spec: `player-character-data-model`

> **Change ID:** `fix-inventory-stacking-and-misc-items`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates

### `player_character.items` Schema Updates
- Add nullable column `default_slot VARCHAR(32)` with `CHECK` constraint allowing the 12 `EquipmentSlot` values (`CHEST`, `GLOVES`, `BOOTS`, `HELMET`, `PANTS`, `LEFT_HAND`, `RIGHT_HAND`, `CLOAK`, `RING_1`, `RING_2`, `NECKLACE`, `TRINKET`) or `NULL`.
- `item_category` officially includes `'MISC'` alongside `'WEAPON'`, `'ARMOR'`, `'EQUIPMENT'`, `'CONSUMABLE'`, and `'MAGIC'`.

### Flyway Migration `V39__add_misc_category_and_item_default_slot.sql`
- Adds `default_slot` column to `player_character.items`.
- Migrates legacy non-wearable SRD/homebrew `EQUIPMENT` items (kits, tools, arcane/holy foci, component pouches, backpacks, torches, ropes, rations, etc.) to `item_category = 'MISC'`.
- Sets `is_equipped = FALSE, equipped_slot = NULL` on any `player_character.character_items` rows referencing `MISC` items.
