# Tasks: Fix Inventory Stacking and Misc Items

> **Change ID:** `fix-inventory-stacking-and-misc-items`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] **Backend — Unequip Re-Stacking (`InventoryService.java`)**: Merge unequipped `CharacterItem` into existing unequipped stack of the same `itemId` on explicit unequip and on slot-conflict auto-unequip, deleting the redundant row.
- [x] **Backend — `MISC` Category & Slot Validation (`Item.java`, `InventoryService.java`, `SpringDataItemRepository.java`)**: Add `defaultSlot` (`EquipmentSlot`) and `isEquippable()` on `Item`; reject equipping `MISC` items in `InventoryService`; honor `defaultSlot` in `resolveSlotForItem`; support `MISC` filter in `findItemsWithCursor`.
- [x] **Backend — Homebrew `defaultSlot` & `MISC` (`CreateHomebrewItemRequest.java`, `HomebrewService.java`, `ItemDto.java`, `CharacterItemDto.java`, `ItemJpaEntity.java`, `CharacterSheetHydrator.java`)**: Accept, validate, persist, and return `defaultSlot` for `WEAPON`, `ARMOR`, and `EQUIPMENT` items; enforce `defaultSlot == null` for `MISC`.
- [x] **Database — Flyway Migration (`V39` & `V40`)**: `V39__add_misc_category_and_item_default_slot.sql` adds `default_slot` and migrates legacy kits/tools/foci to `MISC`; `V40__fix_srd_item_categories_and_default_slots.sql` restores wearable clothing (`Túnica`, `Vestes`, `Roupas`, `Fantasia`) to `EQUIPMENT`/`CHEST`, normalizes `MAGIC` weapons/armors to `WEAPON`/`ARMOR`, moves `Munição` and `Montaria e Veículo` to `MISC`, and backfills `default_slot` on wearable `WONDROUS`/`EQUIPMENT` items.
- [x] **Frontend — `MISC` Category & `defaultSlot` (`inventory-tab.tsx`, `item-catalog-modal.tsx`, `app/encyclopedia/items/page.tsx`, `lib/api/*.ts`)**: Add `MISC` labels/filters, hide Equip button for `MISC`, and prefer `item.defaultSlot` when equipping.
- [x] **Frontend — Homebrew Form Slot Dropdown (`create-homebrew-dialog.tsx`)**: Add `MISC` option to category select and render `EquipmentSlot` dropdown for `WEAPON`, `ARMOR`, and `EQUIPMENT` categories (create & edit modes).

## Test Tasks

- [x] **Backend Unit Tests (`InventoryServiceTest.java`)**: Add tests for unequip re-stacking, auto-unequip re-stacking, `MISC` equip rejection, and `defaultSlot` resolution.
- [x] **Backend Unit & API Tests (`HomebrewServiceTest.java`, `ReferenceDataControllerTest.java`)**: Add tests for creating/updating homebrew items with `defaultSlot` and `MISC` validation failure when slot is provided.
- [x] **Backend Migration Test**: Verify Flyway `V39` executes cleanly against PostgreSQL Testcontainers and reclassifies legacy items.
- [x] **Frontend Unit Tests (`inventory-tab.test.tsx`)**: Verify `MISC` items group under `Diversos / Utilitários` and do not show Equip action.
- [ ] **Frontend Unit Tests (`CreateHomebrewDialog`)**: Add dedicated unit test for `homebrew-item-slot-select` and `MISC` in `CreateHomebrewDialog`.

## Documentation Tasks

- [x] Verify delta specs in `openspec/changes/fix-inventory-stacking-and-misc-items/specs/` match final implementation.

## Review Gate

- [x] All implementation tasks complete
- [ ] All tests passing
- [x] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
