# Delta Spec: `frontend-web-app`

> **Change ID:** `003-fix-character-sheet-thp-speed-and-roll-modals`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Character Sheet THP Controls, Metric Speed Formatting, Check Roll Modals & Encumbrance UI
- **Inline THP Controls (`app/characters/[id]/page.tsx`)**: The **Pontos de Vida** card provides a numeric input (`input-temp-hp`) and button (`btn-apply-temp-hp`) to set `hitPointsTemp` via `PUT /api/characters/{id}` with direct overwrite semantics and client-side non-negative integer validation alongside `Dano` and `Cura`.
- **Canonical Speed Display (`formatSpeed`)**: Movement speed stored in integer feet is rendered uniformly as `Xm (Y pés)` (e.g., `9m (30 pés)`, `7,5m (25 pés)`) across the Character Sheet (using `effectiveSpeed ?? speed`), Creation Wizard, Lineages Encyclopedia, Lineage Detail Modal, and Homebrew Lineage form preview.
- **Interactive Check Roll Modals (`DiceRollerModal` `CHECK` Mode)**: Clicking any Ability Score card, Saving Throw row, or Skill row on the Character Sheet opens `DiceRollerModal` in `CHECK` mode with Normal / Advantage / Disadvantage rolling and full modifier/proficiency breakdown (including class `skillProficiencies`).
- **Inventory Weight Tracker & Cross-Tab Encumbrance Warning**: `InventoryTab` displays a **Peso & Carga** progress bar (`carriedWeightKg / carryingCapacityKg` in `kg`, explicitly noting equipped items are excluded) and per-item/stack weights. When `encumbranceStatus !== 'NORMAL'`, a persistent warning banner renders across **all** Character Sheet tabs detailing the status, speed penalty, and (for `SRD_2014` `HEAVILY_ENCUMBERED`) ability/attack/save disadvantage.
- **Weapon Hand-Slot Picker, `TWO_HANDED` Dual-Slot Occupancy & Stack Partial Discard (`InventoryTab`)**:
  - Clicking **Equipar** on any non-`TWO_HANDED` weapon opens a hand-slot decision modal (`Mão Direita` / `Mão Esquerda`).
  - `TWO_HANDED` weapons equip directly in `RIGHT_HAND` and visually occupy both `RIGHT_HAND` and `LEFT_HAND` in the 12-slot Equipment Grid with a single `CharacterItem`.
  - Clicking delete on an item with `quantity > 1` opens a partial-discard modal (`1..quantity`) dispatching `PATCH` (partial) or `DELETE` (full stack).
