# Bugfix & Feature Proposal: Character Sheet THP Controls, Metric Speed Formatting, Interactive Check Roll Modals & Inventory Weight Management

> **Change ID:** `003-fix-character-sheet-thp-speed-and-roll-modals`
> **Execution Order:** `003`
> **Type:** Bugfix, Feature & Legacy Adaptation
> **Priority:** Medium
> **Status:** draft
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Adds inline Temporary Hit Points (THP) controls to the Character Sheet Hit Points card (direct overwrite semantics), introduces a centralized `formatSpeed` helper displaying movement speed in meters with feet in parentheses (`9m (30 pés)`) across the Character Sheet, Creation Wizard, and Lineages Encyclopedia (fixing latent `30 m` and hardcoded `(9m)` bugs), makes Ability Score cards, Saving Throw rows, and Skill rows clickable to open a d20 check roll modal with Normal / Advantage / Disadvantage support, and adds **ruleset-aware Inventory Weight & Encumbrance Management** (`kg` standard, effective Strength, equipped items excluded from carried weight, speed penalties when encumbered, and a persistent encumbrance warning across all Character Sheet tabs).

## Motivation & Grouped Bugs

- **Bug 1 (Misc Ficha #1):** No button/input exists to set Temporary Hit Points (THP) inside the **Pontos de Vida** card on the Character Sheet.
- **Bug 2 (Misc Ficha #2):** Movement speed (`Deslocamento`) displays only in feet (`30 pés`), whereas it should display in meters with feet in parentheses (e.g., `9m (30 pés)`).
- **Bug 3 (Misc Ficha #3):** Clicking on Ability Score cards, Skill rows, or Saving Throw rows does nothing instead of opening a corresponding roll modal.
- **Feature 4 (Inventory Weight & Encumbrance):** `InventoryTab` has no weight tracker, carrying capacity calculation, or encumbrance status. Players need weight management calculated from the character's **effective Strength** according to the selected **ruleset** (`SRD_2014` Variant Encumbrance vs `SRD_2024` standard Carrying Capacity), excluding **equipped items**, with movement speed penalties and a global encumbrance warning visible across all Character Sheet tabs.

## Root Cause Analysis (Causa Raiz)

1. **Read-Only THP Badge (`app/characters/[id]/page.tsx`):**
   - Lines 469–471 render `PV Temp: {character.hitPointsTemp}` as a static `<span>`. Controls only offer `-1 PV`, `+1 PV`, `Dano`, and `Cura`, even though `PUT/PATCH /api/characters/{id}` (`UpdateCharacterRequest` with `@Min(0) hitPointsTemp`) and `handleAdjustHp` damage absorption already support `hitPointsTemp`.
2. **Raw Feet Display Without Centralized Conversion (`app/characters/[id]/page.tsx`):**
   - Line 616 renders `{character.speed} pés` directly without converting feet to meters (`1 pé = 0,3 m`, standard D&D 5e PT-BR table: `30 pés → 9m`, `25 pés → 7,5m`, `35 pés → 10,5m`).
3. **Non-Interactive Ability/Skill/Save Elements & Combat-Only `DiceRollerModal`:**
   - Ability cards (`sheet-ability-card-${key}`, L723–753), Saving Throw rows (L686–705), and Skill rows (`skill-row-${skill.id}`, L789–815) have no `onClick` handlers.
   - `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` currently only supports attack/damage/healing rolls from `ActionsTab` and lacks a generic d20 Check mode (`Normal` / `Vantagem (2d20kh1)` / `Desvantagem (2d20kl1)` + modifier breakdown).
4. **Missing Weight Parsing, RulesEngine Capacity & Encumbrance Hydration:**
   - `Item.weight` is stored as a freeform PT-BR string (`"0,2 kg"`, `"2,5 kg"`, `"7 kg"`, `"—"`, or `"3 lb"` in legacy tests), with no numeric parser or unit normalization.
   - `RulesEngine` (`Srd2014RulesEngine` / `Srd2024RulesEngine`) has no carrying capacity or encumbrance methods, and `CharacterSheetHydrator` does not compute carried weight, carrying capacity, encumbrance status, or encumbered speed penalty.
   - `InventoryTab` (`inventory-tab.tsx`) does not display item weights or a weight/encumbrance progress bar, and `app/characters/[id]/page.tsx` has no cross-tab encumbrance banner.

## Systemic Ripple Effects & Similar Latent Bugs (Repercussão no Código)

1. **Encyclopedia Lineages Unit Bug (`app/encyclopedia/lineages/page.tsx`, L147):** Renders `${lineage.speed} m` on a value stored in feet (`30`), displaying **`30 m`** instead of **`9m (30 pés)`**.
2. **Hardcoded `(9m)` in Lineage Detail Modal (`components/encyclopedia/lineage-detail-modal.tsx`, L71 & L83):** Hardcodes `(9m)` regardless of whether `lineage.speed` is `25`, `30`, `35`, or `40` feet.
3. **Character Creation Wizard (`app/characters/new/page.tsx`, L1193 & L1206):** Displays `{lin.speed} pés` without meters.
4. **Ambiguous Homebrew Lineage Speed Input (`components/homebrew/create-homebrew-dialog.tsx`, L2545):** Labeled `"Deslocamento (metros/pés)"` while backend validates in feet (`@Min(5)`), risking DMs typing `9` instead of `30`.
5. **Class Skill Proficiency Visual Omission (`app/characters/[id]/page.tsx`, L256–260):** `proficientSkillsLower` only reads `character.background?.skillProficiencies` and omits `character.skillProficiencies` (class-selected skills), which would misreport proficiency in both the Skills tab dot and the new Skill roll modal breakdown.

## Legacy Code & Data Adaptation Strategy (Adequação de Legado)

### Legacy Impact Matrix
| Legacy Artifact / Table | Discrepancy Identified | Adaptation / Migration Action |
|-------------------------|------------------------|-------------------------------|
| `characters.hit_points_temp` | Column already exists (`INT NOT NULL DEFAULT 0`) and is supported by `PUT/PATCH /api/characters/{id}` | No DB migration needed; wire inline THP UI directly to `useUpdateCharacter` with direct overwrite semantics |
| `characters.speed` & `lineages.speed` | Stored canonically in integer feet (`25`, `30`, `35`, ...) | Preserve canonical feet storage in DB/API; centralize display via `formatSpeed(speedInFeet)` (`9m (30 pés)`, `7,5m (25 pés)`, `10,5m (35 pés)`) across Sheet, Wizard, and Encyclopedia |
| `CreateHomebrewDialog` lineage speed | Ambiguous unit label `"Deslocamento (metros/pés)"` | Clarify label to `"Deslocamento (pés)"` with live metric preview (`formatSpeed(speed)`) |
| `items.weight` (`VARCHAR(30)`) | Stored as freeform PT-BR/EN strings (`"0,2 kg"`, `"2,5 kg"`, `"—"`, `"3 lb"`) | Preserve existing DB column (no migration required); add pure-domain weight parser normalizing `kg` (default) and `lb` (`1 lb = 0.5 kg`) while ignoring `"—"` / empty / invalid strings as `0.0 kg` |
| `CharacterSheetResult` & `CharacterSheetResponse` | Existing callers/tests construct records without weight fields | Add new weight/encumbrance fields (`carriedWeightKg`, `carryingCapacityKg`, `encumberedThresholdKg`, `heavilyEncumberedThresholdKg`, `encumbranceStatus`, `effectiveSpeed`) while keeping backwards-compatible overloaded constructors |

## Scope

### In Scope
1. **Inline THP Controls (`app/characters/[id]/page.tsx`):**
   - Add numeric input (`input-temp-hp`) and apply button (`btn-apply-temp-hp`, `"Definir PV Temp"`) to the **Pontos de Vida** card.
   - Uses **direct overwrite semantics** (`hitPointsTemp = Math.max(0, Math.floor(val))`, allowing reducing or clearing to `0`) via `useUpdateCharacter`.
   - Preserve existing `Dano` and `Cura` inputs/labels/test-ids.
2. **Centralized Metric Speed Formatting (`lib/utils.ts` + UI):**
   - Create `formatSpeed(speedInFeet?: number | null): string` in `dungeoneer-frontend/lib/utils.ts` and apply uniformly to:
     - `app/characters/[id]/page.tsx` (Combat Stats card, displaying effective speed when encumbered)
     - `app/characters/new/page.tsx` (Step 2 lineage cards + selected badge)
     - `app/encyclopedia/lineages/page.tsx` (fixing `${lineage.speed} m`)
     - `components/encyclopedia/lineage-detail-modal.tsx` (fixing hardcoded `(9m)`)
     - `components/homebrew/create-homebrew-dialog.tsx` (clarifying `pés` unit + live metric preview)
3. **Interactive Check Roll Modals (`dice-roller-modal.tsx` + `app/characters/[id]/page.tsx`):**
   - Extend `DiceRollerModal` with backwards-compatible `CHECK` mode supporting Ability Checks, Skill Checks, and Saving Throws with `Normal` / `Vantagem` / `Desvantagem` toggle, modifier breakdown, and Natural 20 / Natural 1 highlights.
   - Wire keyboard-accessible click triggers on Ability Score cards, Saving Throw rows, and Skill rows, and fix `proficientSkillsLower` to include `character.skillProficiencies`.
4. **Ruleset-Aware Inventory Weight & Encumbrance Management (Backend + Frontend):**
   - **Unit & Weight Parsing (Pure Domain):** Parse `Item.weight` into `kg` (`"1,5 kg"` → `1.5`, `"10 lb"` → `5.0`, `"—"`/`""` → `0.0`). Total carried weight sums `itemWeightKg * item.quantity` **only for unequipped items (`!item.isEquipped()`)**. Equipped items do **not** count toward the weight limit. Coins (`CurrencyPouch`) do **not** count.
   - **Effective Strength & Size Multiplier:** Use hydrated effective Strength (including `WondrousMechanics` bonuses/overrides such as *Gauntlets of Ogre Power* or *Belt of Giant Strength*) and `Lineage.size` multipliers (`TINY` × `0.5`, `SMALL`/`MEDIUM` × `1.0`, `LARGE` × `2.0`, `HUGE` × `4.0`, `GARGANTUAN` × `8.0`).
   - **Ruleset-Specific Rules (`RulesEngine`):**
     - `Srd2014RulesEngine` (also fallback for `HOMEBREW`): Variant Encumbrance in `kg`:
       - `NORMAL`: `carriedWeightKg <= 2.5 * effectiveStr * sizeMult` (0 speed penalty)
       - `ENCUMBERED` (*Sobrecarregado*): `> 2.5 * effectiveStr * sizeMult` and `<= 5.0 * effectiveStr * sizeMult` (`-10 pés` / `-3m` speed penalty)
       - `HEAVILY_ENCUMBERED` (*Muito Sobrecarregado*): `> 5.0 * effectiveStr * sizeMult` and `<= 7.5 * effectiveStr * sizeMult` (`-20 pés` / `-6m` speed penalty; UI notes disadvantage on STR/DEX/CON ability checks, attacks, and saves)
       - `OVER_CAPACITY` (*Capacidade Excedida*): `> 7.5 * effectiveStr * sizeMult` (effective speed reduced to `Math.min(baseSpeed, 5)` pés / `1,5m`)
     - `Srd2024RulesEngine`: Standard Carrying Capacity only (`7.5 * effectiveStr * sizeMult` kg):
       - `NORMAL`: `carriedWeightKg <= 7.5 * effectiveStr * sizeMult` (0 speed penalty)
       - `OVER_CAPACITY` (*Capacidade Excedida*): `> 7.5 * effectiveStr * sizeMult` (effective speed reduced to `Math.min(baseSpeed, 5)` pés / `1,5m`)
   - **Soft Limit (Visual Warning, No Blocking):** Players can still add, equip, or unequip items when encumbered or over capacity.
   - **Persistent Cross-Tab Encumbrance Warning & Speed Penalty:**
     - Display a persistent warning banner/badge across **all** Character Sheet tabs whenever `encumbranceStatus !== 'NORMAL'`, detailing the active status, carried vs max weight, and speed penalty (plus 2014 Heavy Encumbrance disadvantage note).
     - Apply `effectiveSpeed` (from `CharacterSheetResponse`) in the Combat Stats card with `formatSpeed(effectiveSpeed)` and an indicator when speed is penalized by encumbrance.
     - In `InventoryTab`, render a **Peso & Carga** summary card/bar (showing `carriedWeightKg / carryingCapacityKg`, ruleset thresholds, equipped-items-excluded note) and display per-item/stack weight on inventory cards.
5. **Weapon Hand-Slot Picker Modal, `TWO_HANDED` Dual-Slot Display & Stack Partial Discard (`InventoryTab`):**
   - **Hand-Slot Decision Modal:** Clicking **Equipar** on any non-`TWO_HANDED` weapon (weapons that can be equipped in the off-hand) opens a decision modal allowing the player to choose **Mão Direita (`RIGHT_HAND`)** or **Mão Esquerda (`LEFT_HAND`)**, showing whether each hand is currently free or occupied.
   - **`TWO_HANDED` Dual-Slot Occupancy:** Weapons with `WeaponProperty.TWO_HANDED` equip directly into `RIGHT_HAND` (bypassing the hand-picker modal, fixing `inferDefaultSlot` when `RIGHT_HAND` is occupied) and visually occupy **both** `RIGHT_HAND` and `LEFT_HAND` in the 12-slot Equipment Grid with a single `CharacterItem` (displaying the weapon in `LEFT_HAND` with a `"Duas Mãos"` indicator and `"Tirar"` button, and counting both occupied hand slots in the `X / 12 ocupados` counter).
   - **Stack Partial Discard Modal:** Clicking the delete/trash button on an inventory item with `quantity > 1` opens a **Descartar Item** modal allowing the player to choose how many units (`1` to `quantity`) to discard (or `"Descartar Tudo"`), calling `PATCH` to decrement quantity when `discardQty < quantity` or `DELETE` when `discardQty === quantity`. Items with `quantity === 1` continue to remove directly.

### Out of Scope
- Backend persistence of ad-hoc check roll history (dice rolling remains client-side per `frontend-web-app.md`).
- Coin weight (`CurrencyPouch`) calculation.
- Container-specific weight negation (e.g., *Bag of Holding* interior capacity).
- Grimoire spell detail modal and spell slots (`002-fix-grimoire-spell-slots-and-detail-modal`).
- Homebrew spell builder and legacy spell mechanics (`001-fix-homebrew-spell-creation-and-legacy-mechanics`).

## Proposed Solution

### Technical Approach
1. **Backend Domain (`domain/model/` — Zero Framework Imports):**
   - Add `EncumbranceStatus` enum (`NORMAL`, `ENCUMBERED`, `HEAVILY_ENCUMBERED`, `OVER_CAPACITY`) and `EncumbranceProfile` value object (`carriedWeightKg`, `carryingCapacityKg`, `encumberedThresholdKg`, `heavilyEncumberedThresholdKg`, `status`, `speedPenaltyFeet`).
   - Add pure weight parsing helper (`ItemWeightParser.parseToKg(String rawWeight)`) supporting comma/dot decimals, `kg`, and `lb` (`× 0.5`).
   - Add `calculateEncumbrance(int effectiveStrength, String creatureSize, double carriedWeightKg)` to `RulesEngine`, implemented distinctly in `Srd2014RulesEngine` (Variant Encumbrance) and `Srd2024RulesEngine` (Max Capacity).
2. **Backend Hydration & DTOs (`application/` & `adapter/in/web/`):**
   - In `CharacterSheetHydrator.toSheetResult(...)`, after computing `effectiveScores`, sum unequipped item weights (`!ci.isEquipped()`), resolve `Lineage.size` (defaulting `"MEDIUM"`), call `RulesEngine.forRuleset(character.getRuleset()).calculateEncumbrance(...)`, and compute `effectiveSpeed = status == OVER_CAPACITY ? Math.min(baseSpeed, 5) : Math.max(0, baseSpeed - speedPenaltyFeet)`.
   - Expose `carriedWeightKg`, `carryingCapacityKg`, `encumberedThresholdKg`, `heavilyEncumberedThresholdKg`, `encumbranceStatus`, and `effectiveSpeed` on `CharacterSheetResult` and `CharacterSheetResponse` (preserving overloaded constructors), plus `weightKg` on `CharacterItemDto` / `CharacterItemResponse` (if separate) or `CharacterItemDto`.
3. **Frontend Types, Weight UI & Cross-Tab Warning:**
   - Update `CharacterResponse` and `CharacterItem` in `dungeoneer-frontend/lib/api/characters.ts`.
   - Render persistent encumbrance alert banner in `dungeoneer-frontend/app/characters/[id]/page.tsx` above the tabs whenever `encumbranceStatus !== 'NORMAL'`, and use `effectiveSpeed ?? speed` in the Combat Stats card with `formatSpeed`.
   - Add **Carga / Peso** progress bar and per-item weight badges in `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx`, explicitly noting that equipped items do not count toward carried weight.
4. **THP Controls, `formatSpeed`, and `DiceRollerModal` `CHECK` Mode:**
   - Wire `tempHpAmount` state and `handleApplyTempHp` in `app/characters/[id]/page.tsx` (`hitPointsTemp: Math.max(0, Math.floor(parsed))`).
   - Add `formatSpeed` in `dungeoneer-frontend/lib/utils.ts` and apply across Sheet, Wizard, Encyclopedia, and Homebrew dialog.
   - Extend `DiceRollerModal` with `mode?: 'COMBAT' | 'CHECK'` (default `'COMBAT'`) and wire keyboard-accessible click triggers on Ability cards, Saving Throw rows, and Skill rows.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/EncumbranceStatus.java` | Create | Pure domain enum: `NORMAL`, `ENCUMBERED`, `HEAVILY_ENCUMBERED`, `OVER_CAPACITY` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/EncumbranceProfile.java` | Create | Pure domain record/VO holding thresholds, carried weight, status, and speed penalty |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/ItemWeightParser.java` | Create | Pure domain parser normalizing `kg` / `lb` / `"—"` strings to `double` kg |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/RulesEngine.java` | Modify | Add `calculateEncumbrance(int effectiveStrength, String size, double carriedWeightKg)` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Srd2014RulesEngine.java` | Modify | Implement 2014 Variant Encumbrance thresholds & speed penalties |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Srd2024RulesEngine.java` | Modify | Implement 2024 standard Carrying Capacity threshold & over-capacity penalty |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterSheetHydrator.java` | Modify | Compute unequipped carried weight, encumbrance profile, and `effectiveSpeed` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterSheetResult.java` | Modify | Add encumbrance & `effectiveSpeed` fields with backwards-compatible constructors |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/dto/CharacterSheetResponse.java` | Modify | Mirror encumbrance & `effectiveSpeed` fields |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/mapper/PlayerCharacterWebMapper.java` | Modify | Map encumbrance & `effectiveSpeed` fields |
| `dungeoneer-frontend/lib/utils.ts` | Modify | Add `formatSpeed(speedInFeet)` helper |
| `dungeoneer-frontend/lib/api/characters.ts` | Modify | Add encumbrance & `effectiveSpeed` fields to `CharacterResponse` |
| `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` | Modify | Add `CHECK` mode with Normal/Advantage/Disadvantage & modifier breakdown |
| `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx` | Modify | Add weight/encumbrance tracker bar (equipped excluded), per-item weight display, hand-slot picker modal for off-hand-eligible weapons, `TWO_HANDED` dual-slot display, and stack partial discard modal |
| `dungeoneer-frontend/__tests__/inventory-tab-slots.test.tsx` | Modify | Update weapon equip test for hand-slot picker modal and add `TWO_HANDED` dual-slot & stack discard tests |
| `dungeoneer-frontend/app/characters/[id]/page.tsx` | Modify | Add THP controls, cross-tab encumbrance banner, `effectiveSpeed` with `formatSpeed`, clickable Abilities/Skills/Saves, fix `proficientSkillsLower` |
| `dungeoneer-frontend/app/characters/new/page.tsx` | Modify | Use `formatSpeed` in Step 2 lineage list and detail badge |
| `dungeoneer-frontend/app/encyclopedia/lineages/page.tsx` | Modify | Replace `${lineage.speed} m` with `formatSpeed(lineage.speed)` |
| `dungeoneer-frontend/components/encyclopedia/lineage-detail-modal.tsx` | Modify | Replace hardcoded `(9m)` with `formatSpeed(lineage.speed)` |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Clarify lineage speed unit as `pés` with live `formatSpeed` preview |
| `player-character-service/backend/src/test/java/...` | Modify/Create | Unit tests for `ItemWeightParser`, `Srd2014RulesEngine`, `Srd2024RulesEngine`, `CharacterSheetHydratorTest`, and `PlayerCharacterControllerTest` |
| `dungeoneer-frontend/__tests__/character-sheet.test.tsx` | Modify | Add Vitest coverage for THP controls, `formatSpeed`, cross-tab encumbrance banner, and Ability/Skill/Save roll modal |
| `dungeoneer-frontend/__tests__/inventory-tab.test.tsx` | Modify | Add Vitest coverage for weight tracker bar, equipped exclusion, and item weight display |

### Data Model & API Changes
- **Database:** None. Reuses existing `items.weight` (`VARCHAR`), `character_items.is_equipped`, and `lineages.size`.
- **REST API (`GET /api/characters/{id}` & `CharacterSheetResponse`):** Adds non-breaking fields: `carriedWeightKg` (`double`), `carryingCapacityKg` (`double`), `encumberedThresholdKg` (`Double`, nullable in `SRD_2024`), `heavilyEncumberedThresholdKg` (`Double`, nullable in `SRD_2024`), `encumbranceStatus` (`String`), and `effectiveSpeed` (`int`).

## Acceptance Criteria

- [ ] **Given** a character sheet with any `hitPointsTemp` (e.g. `0` or `5`) **When** the user enters `8` (or `0`) in the THP control on the **Pontos de Vida** card and clicks the THP button **Then** `PUT /api/characters/{id}` is dispatched with `hitPointsTemp: 8` (direct overwrite) and the HP card updates to display `PV Temp: 8`.
- [ ] **Given** a character with `speed: 30` (or `25` / `35`) **When** viewing the Character Sheet, Creation Wizard, or Lineages Encyclopedia/Modal **Then** speed displays as `9m (30 pés)` (or `7,5m (25 pés)` / `10,5m (35 pés)`), with zero occurrences of `30 m` or hardcoded `(9m)`.
- [ ] **Given** a character sheet **When** the user clicks an Ability Score card (e.g., `Força`), a Saving Throw row (e.g., `Destreza`), or a Skill row (e.g., `Furtividade`) **Then** `DiceRollerModal` opens in `CHECK` mode pre-populated with the clicked check's title, modifier, and proficiency breakdown, allowing Normal / Advantage / Disadvantage d20 rolls.
- [ ] **Given** a legacy character with class-selected `skillProficiencies` **When** viewing the `Perícias` tab and clicking a class-proficient skill **Then** the proficiency indicator and roll modal breakdown reflect the proficiency bonus accurately.
- [ ] **Given** a character with `effectiveStrength: 10` (`MEDIUM` size) and unequipped items totaling `30 kg` plus an equipped armor of `20 kg` **When** hydrating the sheet under `SRD_2014` **Then** `carriedWeightKg` is `30.0` (equipped armor excluded), `carryingCapacityKg` is `75.0`, `encumbranceStatus` is `ENCUMBERED` (`> 25 kg`), `effectiveSpeed` is reduced by `10 pés` (`-3m`), and the encumbrance warning banner is visible across **all** Character Sheet tabs.
- [ ] **Given** the same character under `SRD_2024` carrying `30 kg` unequipped **When** hydrating the sheet **Then** `encumbranceStatus` is `NORMAL` (`<= 75 kg`) and `effectiveSpeed` has zero penalty; if unequipped weight exceeds `75 kg`, `encumbranceStatus` becomes `OVER_CAPACITY` and `effectiveSpeed` drops to `5 pés` (`1,5m`).
- [ ] **Given** an unequipped one-handed weapon in `InventoryTab` **When** the user clicks **Equipar** **Then** a hand-slot decision modal opens with **Mão Direita** and **Mão Esquerda** options, and selecting a hand dispatches `PATCH /api/characters/{id}/items/{itemId}` with that `equippedSlot`.
- [ ] **Given** a `TWO_HANDED` weapon equipped in `RIGHT_HAND` **When** viewing the 12-slot Equipment Grid in `InventoryTab` **Then** both `Mão Direita` and `Mão Esquerda` display the weapon as occupying them (with only 1 `CharacterItem`), and clicking **Equipar** on an unequipped `TWO_HANDED` weapon equips it directly in `RIGHT_HAND` without opening the hand-picker modal.
- [ ] **Given** an inventory item with `quantity: 5` **When** the user clicks the delete/trash button **Then** a partial-discard modal opens allowing the user to discard `1..5` units (updating `quantity` via `PATCH` for `1..4`, or removing via `DELETE` for `5`).

## Defensive Security & Validation Considerations

### Input Validation
- Reject negative or non-integer THP inputs client-side (`Math.max(0, Math.floor(val))`), backed by server-side `@Min(0)` on `UpdateCharacterRequest.hitPointsTemp`.
- Parse `Item.weight` defensively in `ItemWeightParser`: null, blank, `"—"`, negative numbers, or malformed strings safely resolve to `0.0 kg` without throwing `NumberFormatException`.
- Clamp stack discard quantity client-side to `[1, item.quantity]` (integers only), backed by server-side validation on `UpdateCharacterItemRequest`.

### Secret Isolation
- No credentials, tokens, or secrets involved.

### Authorization & Authentication Impact
- MVP currently has no active authentication (`SecurityConfig` permits all); THP and inventory updates use existing `PUT /api/characters/{id}` and `/api/characters/{id}/items` endpoints with no auth regressions.

### Other Security Risks
- None; check rolls use client-side RNG and encumbrance calculation is read-only server-side hydration.

## Testing Strategy & Shift-Left Plan

### Regression & Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TR-01 | Enter THP value (`8` or `0`) and click THP button in `Pontos de Vida` card | Frontend Unit (Vitest + RTL) | Calls `PUT /api/characters/{id}` with `hitPointsTemp` (direct overwrite) and preserves `Dano`/`Cura` tests |
| TR-02 | `formatSpeed` for `25`, `30`, `35`, `40`, `0`/`null` | Frontend Unit (Vitest) | Returns `7,5m (25 pés)`, `9m (30 pés)`, `10,5m (35 pés)`, `12m (40 pés)`, `9m (30 pés)` |
| TR-03 | Click Ability card, Saving Throw row, and Skill row on Character Sheet | Frontend Unit (Vitest + RTL) | Opens `DiceRollerModal` with matching label, modifier, and executes Normal/Adv/Disadv rolls |
| TR-04 | `Srd2014RulesEngine` vs `Srd2024RulesEngine` encumbrance calculation (including size multipliers & effective STR) | Backend Unit (JUnit 5) | Computes exact `kg` thresholds, `EncumbranceStatus`, and speed penalties per ruleset |
| TR-05 | `CharacterSheetHydrator` excludes equipped items and coins from `carriedWeightKg` and applies `effectiveSpeed` | Backend Unit (JUnit 5) | Equipped armor/weapons do not count toward carried weight; `effectiveSpeed` reflects penalty |
| TR-06 | `InventoryTab` weight bar + cross-tab encumbrance banner on `CharacterSheet` | Frontend Unit (Vitest + RTL) | Displays `carriedWeightKg / carryingCapacityKg`, item weights, and shows encumbrance warning on non-inventory tabs |
| TR-07 | Click `Equipar` on 1H weapon vs `TWO_HANDED` weapon in `InventoryTab` | Frontend Unit (Vitest + RTL) | 1H weapon opens hand-slot modal (`Mão Direita` / `Mão Esquerda`); `TWO_HANDED` equips in `RIGHT_HAND` and occupies both hand slots in grid |
| TR-08 | Click delete on stacked item (`quantity > 1`) in `InventoryTab` | Frontend Unit (Vitest + RTL) | Opens partial-discard modal; partial discard calls `PATCH` (`quantity - n`), full discard calls `DELETE` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Enter negative or empty THP input | Frontend Unit (Vitest + RTL) | Button disabled or ignored; no invalid API call sent |
| TE-02 | Existing `ActionsTab` combat attack/damage roll in `DiceRollerModal` | Frontend Unit (Vitest + RTL) | 100% backwards-compatible; zero regressions |
| TE-03 | `ItemWeightParser` with `"—"`, `""`, `null`, `"-5 kg"`, `"10 lb"`, `"2,5 kg"` | Backend Unit (JUnit 5) | Safely parses `0.0`, `0.0`, `0.0`, `0.0`, `5.0`, `2.5` without exceptions |
| TE-04 | Character with `baseSpeed = 10` and `HEAVILY_ENCUMBERED` (`-20 pés` penalty) | Backend Unit (JUnit 5) | `effectiveSpeed` clamps at `0` (never negative) |
| TE-05 | Enter `0`, negative, or `> item.quantity` in stack discard modal | Frontend Unit (Vitest + RTL) | Confirm button disabled or clamped to `[1, item.quantity]`; no invalid API call sent |

### Test Commands
- **Backend tests:** `mvn -f player-character-service/backend/pom.xml test`
- **Frontend tests:** `npm --prefix dungeoneer-frontend test`
- **Frontend lint:** `npm --prefix dungeoneer-frontend run lint`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Breaking existing `character-sheet.test.tsx` queries on HP card (`Dano`/`Cura`) | Low | Med | Use distinct labels/test-ids (`input-temp-hp`, `btn-apply-temp-hp`) and run full Vitest suite |
| Breaking `ActionsTab` usage of `DiceRollerModal` | Low | High | Default `mode` to `'COMBAT'` so all existing callers behave identically |
| Legacy `CharacterSheetResult` / `CharacterSheetResponse` constructor breaks existing tests | Med | Med | Keep backwards-compatible overloaded constructors delegating defaults |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document inline THP control in HP card, canonical `Xm (Y pés)` speed formatting across Sheet/Wizard/Encyclopedia, clickable Ability/Skill/Save check roll modal triggers, Inventory weight tracker (`kg`, equipped items excluded), and cross-tab encumbrance warning banner.

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Document `ItemWeightParser`, `EncumbranceStatus`, `EncumbranceProfile`, `RulesEngine.calculateEncumbrance` (`SRD_2014` Variant vs `SRD_2024` Max Capacity), equipped-item exclusion, and `CharacterSheetHydrator` `effectiveSpeed` calculation.
