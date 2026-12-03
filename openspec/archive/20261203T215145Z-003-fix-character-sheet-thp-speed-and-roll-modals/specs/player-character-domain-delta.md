# Delta Spec: `player-character-domain`

> **Change ID:** `003-fix-character-sheet-thp-speed-and-roll-modals`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

### Ruleset-Aware Inventory Weight & Encumbrance Calculation
- **Pure-Domain Weight Parsing (`ItemWeightParser`)**: Normalizes freeform `Item.weight` strings (`"1,5 kg"`, `"10 lb"`, `"—"`) to `double` kilograms (`1 lb = 0.5 kg`); invalid, negative, or blank strings resolve safely to `0.0 kg`.
- **Equipped Items & Coins Excluded**: Only unequipped inventory entries (`!item.isEquipped()`) contribute `weightKg * quantity` to `carriedWeightKg`. Coins (`CurrencyPouch`) do not count toward carried weight.
- **RulesEngine Strategy (`calculateEncumbrance`)**:
  - Uses **effective Strength** (after `WondrousMechanics` bonuses/overrides) and `Lineage.size` multipliers (`TINY ×0.5`, `SMALL/MEDIUM ×1.0`, `LARGE ×2.0`, `HUGE ×4.0`, `GARGANTUAN ×8.0`).
  - `Srd2014RulesEngine` (and `HOMEBREW` fallback) applies Variant Encumbrance in `kg`: `2.5 × STR × size` (`ENCUMBERED`, `-10 pés`), `5.0 × STR × size` (`HEAVILY_ENCUMBERED`, `-20 pés`), `7.5 × STR × size` (`OVER_CAPACITY`, speed capped at `5 pés`).
  - `Srd2024RulesEngine` applies standard Carrying Capacity (`7.5 × STR × size` kg; `OVER_CAPACITY` caps speed at `5 pés`).
- **Hydration & API**: `CharacterSheetHydrator` computes `EncumbranceProfile` and `effectiveSpeed` (`>= 0`) and exposes them on `CharacterSheetResult` / `CharacterSheetResponse` without breaking existing constructors.
