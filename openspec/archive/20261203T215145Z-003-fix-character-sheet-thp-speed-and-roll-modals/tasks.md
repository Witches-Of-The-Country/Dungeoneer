# Tasks: `003-fix-character-sheet-thp-speed-and-roll-modals`

> **Proposal:** `openspec/changes/003-fix-character-sheet-thp-speed-and-roll-modals/proposal.md`
> **Execution Order:** `003` (Medium)
> **Status:** pending

---

## Phase 1 — Backend Domain & Hydration (Inventory Weight & Encumbrance)
- [x] **1.1** Create pure-domain `EncumbranceStatus` enum, `EncumbranceProfile` value object, and `ItemWeightParser` (`kg` default, `lb × 0.5`, safe fallback `0.0` for `"—"` / empty / negative / malformed strings) in `domain/model/` (zero framework imports).
- [x] **1.2** Add `calculateEncumbrance(int effectiveStrength, String creatureSize, double carriedWeightKg)` to `RulesEngine` and implement in `Srd2014RulesEngine` (Variant Encumbrance: `2.5×`, `5.0×`, `7.5×` STR × size multiplier with `-10`/`-20`/`cap 5` ft penalties) and `Srd2024RulesEngine` (Max Capacity `7.5×` STR × size multiplier).
- [x] **1.3** Update `CharacterSheetHydrator`, `CharacterSheetResult`, `CharacterSheetResponse`, and `PlayerCharacterWebMapper` to sum only **unequipped** items (`!item.isEquipped()`, excluding coins), compute `EncumbranceProfile` using effective Strength + `Lineage.size`, and expose `effectiveSpeed` (clamped `>= 0`) with backwards-compatible constructors.

## Phase 2 — Frontend Shared Utilities & Speed Formatting Fixes
- [x] **2.1** Add `formatSpeed(speedInFeet?: number | null): string` helper in `dungeoneer-frontend/lib/utils.ts` converting feet to `Xm (Y pés)` (e.g., `9m (30 pés)`, `7,5m (25 pés)`).
- [x] **2.2** Apply `formatSpeed` across `app/characters/[id]/page.tsx` (using `effectiveSpeed ?? speed`), `app/characters/new/page.tsx` (Step 2 lineage cards + badge), `app/encyclopedia/lineages/page.tsx` (fixing `${lineage.speed} m`), `components/encyclopedia/lineage-detail-modal.tsx` (fixing hardcoded `(9m)`), and add live metric preview to `components/homebrew/create-homebrew-dialog.tsx` (clarifying `pés` unit).

## Phase 3 — Frontend THP Controls, Interactive Check Roll Modals & Weight/Encumbrance UI
- [x] **3.1** Add inline Temporary Hit Points (THP) numeric input (`input-temp-hp`) and apply button (`btn-apply-temp-hp`) to the **Pontos de Vida** card in `dungeoneer-frontend/app/characters/[id]/page.tsx` with direct overwrite semantics and client-side non-negative integer validation (`Math.max(0, Math.floor(val))`, rejecting empty/negative inputs per `TE-01`), wired to `useUpdateCharacter`.
- [x] **3.2** Extend `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` with backwards-compatible `CHECK` mode supporting `Normal` / `Vantagem` / `Desvantagem`, modifier breakdown, and Nat 20 / Nat 1 highlights.
- [x] **3.3** Wire keyboard-accessible click triggers on Ability Score cards, Saving Throw rows, and Skill rows in `dungeoneer-frontend/app/characters/[id]/page.tsx` to open `DiceRollerModal` in `CHECK` mode, and include `character.skillProficiencies` in `proficientSkillsLower`.
- [x] **3.4** Update `dungeoneer-frontend/lib/api/characters.ts` types, add the **Peso & Carga** tracker bar and per-item weight display to `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx` (noting equipped items do not count), and render a persistent encumbrance warning banner across **all** tabs in `dungeoneer-frontend/app/characters/[id]/page.tsx` (including speed penalty and 2014 Heavy Encumbrance disadvantage note).
- [x] **3.5** In `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx`, add: (a) a hand-slot decision modal (`Mão Direita` / `Mão Esquerda`) when clicking **Equipar** on non-`TWO_HANDED` weapons, (b) `TWO_HANDED` slot inference fix (`-> RIGHT_HAND`) + dual-slot occupancy (`RIGHT_HAND` & `LEFT_HAND`) in the 12-slot Equipment Grid with 1 `CharacterItem`, and (c) a partial-discard modal (`1..quantity`, clamped client-side per `TE-05`) when clicking delete on stacked items (`quantity > 1`).

## Phase 4 — Shift-Left Automated Tests (Backend & Frontend)
- [x] **4.1** Add JUnit 5 unit tests for `ItemWeightParser` (`TE-03`), `Srd2014RulesEngine` & `Srd2024RulesEngine` encumbrance (`TR-04`), `CharacterSheetHydratorTest` (`TR-05`, `TE-04` equipped exclusion & speed clamping), and verify `PlayerCharacterControllerTest`.
- [x] **4.2** Add Vitest unit tests for `formatSpeed` (`TR-02`) and update `dungeoneer-frontend/__tests__/character-sheet.test.tsx` + `dungeoneer-frontend/__tests__/inventory-tab.test.tsx` covering THP overwrite + `TE-01` negative/empty rejection, `9m (30 pés)` display, Ability/Skill/Save click-to-roll modal, `ActionsTab` non-regression (`TE-02`), Inventory weight bar, and cross-tab encumbrance banner (`TR-06`).
- [x] **4.2b** Update `dungeoneer-frontend/__tests__/inventory-tab-slots.test.tsx` and `dungeoneer-frontend/__tests__/inventory-tab.test.tsx` to cover the weapon hand-slot picker modal (`TR-07`), `TWO_HANDED` dual-slot occupancy (`TR-07`), and stack partial discard modal (`TR-08`, `TE-05`).
- [x] **4.3** Run `mvn -f player-character-service/backend/pom.xml test`, `npm --prefix dungeoneer-frontend test`, and `npm --prefix dungeoneer-frontend run lint` and verify all green.

## Phase 5 — Review & Archival Gate
- [x] **5.1** Verify all acceptance criteria in `proposal.md`, `specs/frontend-web-app-delta.md`, and `specs/player-character-domain-delta.md`.
- [x] **5.2** Archive change via `sdd-spec-archive` once complete.
