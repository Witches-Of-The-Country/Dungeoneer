# Proposal: Fix Inventory Unequip Re-Stacking, Add MISC Category, and Homebrew Slot Selection

> **Change ID:** `fix-inventory-stacking-and-misc-items`
> **Status:** draft
> **Author:** @jaca
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Resolve four inventory and item catalog debts in `player-character-service` and `dungeoneer-frontend` before implementing the Tavern features: (1) automatically merge unequipped `CharacterItem` rows back into an existing unequipped stack of the same `itemId` when unequipping or auto-unequipping on slot conflict; (2) introduce a non-equippable `MISC` item category for adventuring gear, kits, tools, and arcane/holy foci that do not occupy a body equipment slot; (3) add Flyway migration `V38` to reclassify legacy SRD/homebrew `EQUIPMENT` items into `MISC` and unequip any invalidly equipped `MISC` items; and (4) add an `EquipmentSlot` dropdown to the homebrew item form (`WEAPON`, `ARMOR`, `EQUIPMENT`) plus flexible `MISC` support in both the UI and `POST/PUT /api/reference/items`.

## Motivation

During character sheet testing (`user_artifacts/debito-fix-inventario.txt`), the following UX and domain bugs were identified:
1. Equipping an item from a stack of 2 correctly splits 1 unit into an equipped entry, but unequipping it leaves 2 separate stacks of 1 permanently instead of merging back into 1 stack of 2.
2. Items without a physical body slot (e.g., *Kit de Aventureiro*, *Foco Arcano*, *Kit de Curandeiro*) are currently categorized as `EQUIPMENT` and default to `EquipmentSlot.CHEST` when equipped.
3. Legacy seeded items from `V24__normalize_srd_item_categories_and_seed_catalog.sql` and `V30__add_equipment_slots_and_custom_actions.sql` need to be migrated to the new `MISC` category and cleaned up in `character_items`.
4. The homebrew item creation/editing form (`CreateHomebrewDialog`) lacks a slot selector for equippable categories (`WEAPON`, `ARMOR`, `EQUIPMENT`) and lacks the non-equippable `MISC` category.

## Scope

### In Scope
- **`player-character-service` Domain & Application**:
  - `InventoryService.updateItem`: merge unequipped `CharacterItem` into an existing unequipped stack with the same `itemId` (both on explicit unequip and on slot-conflict auto-unequip), deleting the redundant row.
  - `InventoryService.resolveSlotForItem` & `validateSlotCompatibility`: reject equipping `MISC` items (and non-equippable categories) with a domain validation error; honor item-configured default/preferred `EquipmentSlot` when present.
  - `Item`, `CreateHomebrewItemRequest`, `ItemDto`, `CharacterItemDto`, `ItemJpaEntity`, `HomebrewService`: support `MISC` category and optional `defaultSlot` / `preferredSlot` (`EquipmentSlot`) metadata on equippable items (`WEAPON`, `ARMOR`, `EQUIPMENT`).
  - `SpringDataItemRepository`: support `MISC` category filtering in `findItemsWithCursor` without colliding with `EQUIPMENT` filters.
- **Database Migration (`Flyway`)**:
  - `V38__add_misc_category_and_item_default_slot.sql`: reclassify legacy kits, tools, pouches, foci, holy symbols, and non-worn adventuring gear from `EQUIPMENT` to `MISC`, add `default_slot` column (nullable `VARCHAR(32)`) or structured metadata on `items`, and unequip (`is_equipped = FALSE, equipped_slot = NULL`) any `character_items` referencing `MISC` items (merging resulting duplicate unequipped stacks if needed).
- **`dungeoneer-frontend`**:
  - `InventoryTab`: add `MISC` to `ITEM_CATEGORY_LABELS` / `ITEM_CATEGORY_ORDER`, hide the Equip action for `MISC` items, and use `item.defaultSlot` before `inferDefaultSlot`.
  - `ItemCatalogModal` & `/encyclopedia/items`: add `MISC` filter category/chip.
  - `CreateHomebrewDialog` & `lib/api/homebrew.ts`: add `MISC` option to `homebrew-item-category-select`, add `EquipmentSlot` dropdown when `itemCategory` is `WEAPON`, `ARMOR`, or `EQUIPMENT`, and hydrate/submit the selected slot.

### Out of Scope
- Automated performance, RAM, and CPU testing (tracked in `add-automated-perf-resource-tests`).
- Tavern features (`taverns-01` through `taverns-04`).
- Attunement rule changes beyond rejecting equip on `MISC` items.

## Proposed Solution

### Approach
1. **Unequip Re-Stacking (`InventoryService.updateItem`)**:
   Extract a helper method (e.g., `unequipAndMergeStack(CharacterItem target, List<CharacterItem> allItems)`) invoked whenever an item transitions from `equipped == true` to `equipped == false` (both on direct unequip and when an existing item is auto-unequipped due to slot conflict). If another unequipped `CharacterItem` with the same `itemId` exists in the character's inventory, add `target.getQuantity()` to that stack, save it, and delete `target` via `characterRepository.deleteCharacterItem(...)`. Otherwise, mark `target` unequipped with `equippedSlot = null` and save it.
2. **`MISC` Category & Slot Validation**:
   Define `MISC` as a first-class non-equippable category. In `InventoryService.validateSlotCompatibility`, reject attempts to set `equipped = true` on `MISC` items (throwing a `BusinessRuleException` / `IllegalArgumentException` mapped to RFC 7807 `ProblemDetail` 400/422). In `InventoryService.resolveSlotForItem`, check the item's configured `defaultSlot` before falling back to type/name inference.
3. **Homebrew Slot Selection & Item Metadata**:
   Add a nullable `defaultSlot` (`EquipmentSlot`) field to `Item`, `ItemJpaEntity`, `ItemDto`, `CharacterItemDto`, and `CreateHomebrewItemRequest`. Validate with Jakarta Validation / domain rules that `MISC` items cannot specify a `defaultSlot`, while `WEAPON`, `ARMOR`, and `EQUIPMENT` items may specify a valid `EquipmentSlot`. In `CreateHomebrewDialog`, render an `EquipmentSlot` `<select>` whenever `itemCategory` is `WEAPON`, `ARMOR`, or `EQUIPMENT`, and hide it for `MISC` and `CONSUMABLE`.
4. **Flyway Migration `V38`**:
   Add `default_slot VARCHAR(32) NULL` (with `CHECK` constraint matching the 12 `EquipmentSlot` values) to `player_character.items`. Update legacy SRD/homebrew items (arcane foci, component pouches, healer's kits, thieves' tools, backpacks, bedrolls, ropes, torches, rations, etc.) from `EQUIPMENT` to `MISC`, and clean up any `character_items` rows referencing `MISC` items that were previously auto-assigned `CHEST` in `V30`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Item.java` | Modify | Add `defaultSlot` (`EquipmentSlot`) and `isEquippable()` helper |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/InventoryService.java` | Modify | Re-stack on unequip/conflict; reject equipping `MISC`; honor `defaultSlot` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/HomebrewService.java` | Modify | Persist/update `defaultSlot` on `createItem`/`updateItem`; enforce `MISC` has null slot |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterSheetHydrator.java` | Modify | Propagate `defaultSlot` in inventory DTO hydration |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CreateHomebrewItemRequest.java` | Modify | Add optional `defaultSlot` field |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/ItemDto.java` | Modify | Expose `defaultSlot` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterItemDto.java` | Modify | Expose `defaultSlot` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/ItemJpaEntity.java` | Modify | Map `default_slot` column |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataItemRepository.java` | Modify | Support `MISC` category filter in `findItemsWithCursor` |
| `player-character-service/backend/src/main/resources/db/migration/V38__add_misc_category_and_item_default_slot.sql` | Create | Add `default_slot`, migrate legacy `EQUIPMENT` kits/foci to `MISC`, unequip `MISC` in `character_items` |
| `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx` | Modify | Add `MISC` label/order, hide Equip button for `MISC`, use `defaultSlot` |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Add `MISC` category and `EquipmentSlot` dropdown for `WEAPON`/`ARMOR`/`EQUIPMENT` |
| `dungeoneer-frontend/components/character-sheet/item-catalog-modal.tsx` | Modify | Add `MISC` filter tab and matching |
| `dungeoneer-frontend/app/encyclopedia/items/page.tsx` | Modify | Add `MISC` filter chip |
| `dungeoneer-frontend/lib/api/homebrew.ts` | Modify | Add `defaultSlot` to `CreateHomebrewItemPayload` |
| `dungeoneer-frontend/lib/api/encyclopedia.ts` | Modify | Add `defaultSlot` to `Item` |
| `dungeoneer-frontend/lib/api/characters.ts` | Modify | Add `defaultSlot` to `CharacterItem` |

### Data Model Changes (if applicable)
- `player_character.items`: add nullable `default_slot VARCHAR(32)` constrained to `EquipmentSlot` enum values (`CHEST`, `GLOVES`, `BOOTS`, `HELMET`, `PANTS`, `LEFT_HAND`, `RIGHT_HAND`, `CLOAK`, `RING_1`, `RING_2`, `NECKLACE`, `TRINKET`).
- `player_character.items`: `item_category` supports `'MISC'` alongside existing categories (`WEAPON`, `ARMOR`, `EQUIPMENT`, `CONSUMABLE`, `MAGIC`).
- `V38` data migration: updates legacy non-wearable `EQUIPMENT` items to `MISC` and clears `is_equipped` / `equipped_slot` on `character_items` pointing to `MISC` items.

## Acceptance Criteria

- [ ] **Given** a character has an unequipped stack of 1 *Longsword* (`itemId = X`) and an equipped *Longsword* (`itemId = X`, `quantity = 1`) **When** the player unequips the equipped *Longsword* via `PATCH /api/characters/{id}/items/{itemId}` **Then** the unequipped stack becomes `quantity = 2` and the redundant row is deleted.
- [ ] **Given** a character has an equipped *Shortbow* in `RIGHT_HAND` and an unequipped *Shortbow* stack (`quantity = 1`) **When** the player equips a *Longsword* into `RIGHT_HAND` (triggering auto-unequip) **Then** the auto-unequipped *Shortbow* merges back into the existing unequipped *Shortbow* stack (`quantity = 2`).
- [ ] **Given** an item with `itemCategory = 'MISC'` (e.g., *Kit de Aventureiro* or *Foco Arcano*) **When** a client sends `PATCH /api/characters/{id}/items/{itemId}` with `equipped = true` **Then** the backend rejects the request with HTTP 400/422 (RFC 7807 `ProblemDetail`) and the UI does not render an Equip button for `MISC` items.
- [ ] **Given** Flyway migration `V38` runs against a database seeded with `V24` and `V30` **When** querying `items` for legacy foci, kits, tools, and non-worn gear **Then** their `item_category` is `'MISC'` and no `character_items` row referencing a `'MISC'` item has `is_equipped = true`.
- [ ] **Given** a user opens `CreateHomebrewDialog` and selects `WEAPON`, `ARMOR`, or `EQUIPMENT` **When** they choose a slot from the `EquipmentSlot` dropdown and submit **Then** `POST /api/reference/items` persists `defaultSlot`, and equipping that item on a character defaults to the selected slot.
- [ ] **Given** a user opens `CreateHomebrewDialog` and selects `MISC` **When** the form updates **Then** the `EquipmentSlot` dropdown is hidden/disabled and `POST /api/reference/items` saves the item with `defaultSlot = null`.

## Defensive Security & Validation Considerations

### Input Validation
- `CreateHomebrewItemRequest`: `itemCategory` and `defaultSlot` validated against allowed values; `defaultSlot` must be null when `itemCategory == "MISC"`.
- `UpdateCharacterItemCommand`: `equipped = true` rejected for `MISC` items in `InventoryService`.

### Secret Isolation
- N/A — this change does not introduce credentials, tokens, or environment secrets.

### Authorization & Authentication Impact
- Existing `X-User-Id` ownership checks in `InventoryService` and `HomebrewService` remain unchanged; users can only modify their own characters and homebrew items.

### Other Security Risks
- `SpringDataItemRepository.findItemsWithCursor` continues using bound parameters (`:category`, `:q`) in native SQL to prevent SQL injection.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Unequip 1 item when an unequipped stack of same `itemId` exists | Unit (`InventoryServiceTest`) | Stacks merge (`quantity` summed) and unequipped row is deleted |
| TP-02 | Auto-unequip conflicting slot item when unequipped stack exists | Unit (`InventoryServiceTest`) | Conflicting item merges into existing unequipped stack |
| TP-03 | Create/update homebrew `WEAPON`/`ARMOR`/`EQUIPMENT` with `defaultSlot` | Unit & MockMvc (`HomebrewServiceTest`, `ReferenceDataControllerTest`) | `defaultSlot` persisted and returned in `ItemDto` |
| TP-04 | Create homebrew `MISC` item | Unit & MockMvc | Saved with `itemCategory = "MISC"` and `defaultSlot = null` |
| TP-05 | Render `InventoryTab` with `MISC` item & `CreateHomebrewDialog` slot dropdown | Frontend Unit (Vitest) | No Equip button on `MISC`; slot dropdown visible for `WEAPON`/`ARMOR`/`EQUIPMENT` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Attempt to equip a `MISC` item via `InventoryService.updateItem` | Unit (`InventoryServiceTest`) | Throws validation/business exception (no chest fallback) |
| TE-02 | Unequip item when NO other unequipped stack exists | Unit (`InventoryServiceTest`) | Row remains with `equipped = false`, `equippedSlot = null` |
| TE-03 | Create homebrew `MISC` item with non-null `defaultSlot` | Unit / MockMvc | Rejected with HTTP 400 `ProblemDetail` |
| TE-04 | Legacy DB migration `V38` | Integration (Testcontainers PostgreSQL) | Legacy kits/foci become `MISC` and equipped instances are unequipped |

### Test Commands
- **Backend:** `mvn -f player-character-service/backend/pom.xml clean test`
- **Frontend:** `npm --prefix dungeoneer-frontend test`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Flyway `V38` numbering conflict with draft `perf-sheet-and-catalog-optimization` | Med | Low | Coordinate migration version (`V38` vs `V39`) before merging the second branch |
| `V38` unequipping `MISC` items leaves duplicate unequipped `character_items` rows for the same `(character_id, item_id)` | Low | Med | Merge duplicate unequipped rows in `V38` SQL or ensure `InventoryService` handles multiple unequipped stacks gracefully |
| Broad `EQUIPMENT` → `MISC` reclassification accidentally catches wearable `EQUIPMENT` (e.g., cloaks, rings, boots) | Med | High | Target explicit item slugs/types (kits, foci, tools, pouches, torches, rations, ropes) rather than all `EQUIPMENT` rows |

## Specification Changes & Delta Stubs

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Document unequip stack-merging invariant, non-equippable `MISC` category rules, and `defaultSlot` on `Item` / homebrew endpoints.

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Document `default_slot` column on `items`, `MISC` category, and `V38` legacy item migration.

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document `MISC` category UI handling in `InventoryTab`, `ItemCatalogModal`, `/encyclopedia/items`, and `EquipmentSlot` dropdown in `CreateHomebrewDialog`.

## References

- [debito-fix-inventario.txt](../../../user_artifacts/debito-fix-inventario.txt)
- [player-character-domain.md](../../specs/player-character-domain.md)
- [player-character-data-model.md](../../specs/player-character-data-model.md)
- [frontend-web-app.md](../../specs/frontend-web-app.md)
