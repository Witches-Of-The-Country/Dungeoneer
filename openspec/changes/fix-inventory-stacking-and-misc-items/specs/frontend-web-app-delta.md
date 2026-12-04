# Delta Spec: `frontend-web-app`

> **Change ID:** `fix-inventory-stacking-and-misc-items`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Inventory Tab, Item Catalog, and Encyclopedia (`MISC` Category)
- `InventoryTab` (`inventory-tab.tsx`), `ItemCatalogModal` (`item-catalog-modal.tsx`), and `/encyclopedia/items` (`app/encyclopedia/items/page.tsx`) add `MISC` ("Diversos" / "Utilitários") category support.
- `InventoryTab` MUST NOT render the Equip/Unequip action for `MISC` items and MUST prefer `item.defaultSlot` over `inferDefaultSlot` when equipping items.

### Homebrew Item Form (`CreateHomebrewDialog`)
- `homebrew-item-category-select` includes `MISC` alongside `WEAPON`, `ARMOR`, `CONSUMABLE`, `EQUIPMENT`, and `MAGIC`.
- When `itemCategory` is `WEAPON`, `ARMOR`, or `EQUIPMENT`, `CreateHomebrewDialog` displays an `EquipmentSlot` dropdown so the creator can specify which slot the item occupies when equipped.
- When `itemCategory` is `MISC` (or `CONSUMABLE`), the `EquipmentSlot` dropdown is hidden and `defaultSlot` is omitted/`null` in the payload.
