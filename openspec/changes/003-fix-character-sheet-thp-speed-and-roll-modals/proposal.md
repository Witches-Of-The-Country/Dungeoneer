# Bugfix Proposal: Character Sheet THP Controls, Metric Speed Formatting & Interactive Check Roll Modals

> **Change ID:** `003-fix-character-sheet-thp-speed-and-roll-modals`
> **Execution Order:** `003`
> **Type:** Bugfix & Legacy Adaptation
> **Priority:** Medium
> **Status:** draft
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Adds inline Temporary Hit Points (THP) controls to the Character Sheet Hit Points card, introduces a centralized `formatSpeed` helper displaying movement speed in meters with feet in parentheses (`9m (30 pés)`) across the Character Sheet, Creation Wizard, and Lineages Encyclopedia (fixing latent `30 m` and hardcoded `(9m)` bugs), and makes Ability Score cards, Saving Throw rows, and Skill rows clickable to open a d20 check roll modal with Normal / Advantage / Disadvantage support.

## Grouped Bugs & Symptoms

- **Bug 1 (Misc Ficha #1):** No button/input exists to add/set Temporary Hit Points (THP) inside the **Pontos de Vida** card on the Character Sheet.
- **Bug 2 (Misc Ficha #2):** Movement speed (`Deslocamento`) displays only in feet (`30 pés`), whereas it should display in meters with feet in parentheses (e.g., `9m (30 pés)`).
- **Bug 3 (Misc Ficha #3):** Clicking on Ability Score cards, Skill rows, or Saving Throw rows does nothing instead of opening a corresponding roll modal.

## Root Cause Analysis (Causa Raiz)

1. **Read-Only THP Badge (`app/characters/[id]/page.tsx`):**
   - Lines 469–471 render `PV Temp: {character.hitPointsTemp}` as a static `<span>`. Controls only offer `-1 PV`, `+1 PV`, `Dano`, and `Cura`, even though `PUT/PATCH /api/characters/{id}` (`UpdateCharacterRequest` with `@Min(0) hitPointsTemp`) and `handleAdjustHp` damage absorption already support `hitPointsTemp`.
2. **Raw Feet Display Without Centralized Conversion (`app/characters/[id]/page.tsx`):**
   - Line 616 renders `{character.speed} pés` directly without converting feet to meters (`1 pé = 0,3 m`, standard D&D 5e PT-BR table: `30 pés → 9m`, `25 pés → 7,5m`, `35 pés → 10,5m`).
3. **Non-Interactive Ability/Skill/Save Elements & Combat-Only `DiceRollerModal`:**
   - Ability cards (`sheet-ability-card-${key}`, L723–753), Saving Throw rows (L686–705), and Skill rows (`skill-row-${skill.id}`, L789–815) have no `onClick` handlers.
   - `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` currently only supports attack/damage/healing rolls from `ActionsTab` and lacks a generic d20 Check mode (`Normal` / `Vantagem (2d20kh1)` / `Desvantagem (2d20kl1)` + modifier breakdown).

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
| `characters.hit_points_temp` | Column already exists (`INT NOT NULL DEFAULT 0`) and is supported by `PUT/PATCH /api/characters/{id}` | No DB migration needed; wire inline THP UI directly to `useUpdateCharacter` |
| `characters.speed` & `lineages.speed` | Stored canonically in integer feet (`25`, `30`, `35`, ...) | Preserve canonical feet storage in DB/API; centralize display via `formatSpeed(speedInFeet)` (`9m (30 pés)`, `7,5m (25 pés)`, `10,5m (35 pés)`) across Sheet, Wizard, and Encyclopedia |
| `CreateHomebrewDialog` lineage speed | Ambiguous unit label `"Deslocamento (metros/pés)"` | Clarify label to `"Deslocamento (pés)"` with live metric preview (`formatSpeed(speed)`) |

## Scope

### In Scope
- Add inline **PV Temporários (THP)** numeric input + button (`+ PV Temp` / `Definir PV Temp`, respecting D&D 5e non-stacking or explicit update semantics clearly labeled in UI, plus quick clear/adjust) to the **Pontos de Vida** card in `app/characters/[id]/page.tsx`.
- Create shared `formatSpeed(speedInFeet?: number | null): string` helper in `dungeoneer-frontend/lib/utils.ts` and apply it uniformly to:
  - `app/characters/[id]/page.tsx` (Combat Stats card)
  - `app/characters/new/page.tsx` (Step 2 lineage cards + selected badge)
  - `app/encyclopedia/lineages/page.tsx` (fixing `${lineage.speed} m`)
  - `components/encyclopedia/lineage-detail-modal.tsx` (fixing hardcoded `(9m)`)
  - `components/homebrew/create-homebrew-dialog.tsx` (live metric preview next to feet input)
- Extend `DiceRollerModal` (`components/character-sheet/dice-roller-modal.tsx`) with a backwards-compatible `CHECK` mode supporting Ability Checks, Skill Checks, and Saving Throws with `Normal` / `Vantagem` / `Desvantagem` toggle, modifier breakdown, and Natural 20 / Natural 1 highlights.
- Wire clickable triggers (keyboard-accessible) on Ability Score cards, Saving Throw rows, and Skill rows in `app/characters/[id]/page.tsx`, and fix `proficientSkillsLower` to include `character.skillProficiencies`.

### Out of Scope
- Backend persistence of ad-hoc check roll history (dice rolling remains client-side per `frontend-web-app.md`).
- Grimoire spell detail modal and spell slots (handled in `002-fix-grimoire-spell-slots-and-detail-modal`).
- Homebrew spell builder and legacy spell mechanics (handled in `001-fix-homebrew-spell-creation-and-legacy-mechanics`).

## Proposed Solution

### Technical Approach
1. **THP Controls (`app/characters/[id]/page.tsx`):**
   - Add `tempHpAmount` state and `handleApplyTempHp` handler calling `updateCharacterMutation.mutate({ id, data: { hitPointsTemp: nextTemp } })` (non-negative integer validation; follows D&D 5e rule or explicit set/gain with clear feedback toast).
   - Keep existing `Dano` and `Cura` inputs/labels/test-ids intact so existing unit tests remain green.
2. **Speed Formatting (`lib/utils.ts`):**
   - `formatSpeed(speedInFeet?: number | null)`: defaults invalid/null values to `30`, calculates `meters = Math.round(feet * 0.3 * 10) / 10`, formats integers without decimals (`9m (30 pés)`) and half-meters with comma (`7,5m (25 pés)`).
3. **Interactive Check Roll Modal (`dice-roller-modal.tsx` & `app/characters/[id]/page.tsx`):**
   - Add optional `mode?: 'COMBAT' | 'CHECK'`, `checkTypeLabel?: string` (`"Teste de Atributo"`, `"Teste de Perícia"`, `"Teste de Resistência"`), `checkModifier?: number`, `checkBreakdown?: string` props to `DiceRollerModal` without altering existing `ActionsTab` combat props.
   - In `CHECK` mode, render `Normal` / `Vantagem (2d20↑)` / `Desvantagem (2d20↓)` selector, `Rolar d20` button, individual die breakdown (highlighting kept vs discarded die on Adv/Disadv and Nat 20 / Nat 1), and total result.
   - Make Ability cards, Saving Throw rows, and Skill rows interactive (`cursor-pointer`, hover highlight, accessible `role="button"` / `tabIndex={0}` / `Enter`+`Space` support) opening `DiceRollerModal` in `CHECK` mode with the exact modifier and breakdown.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/lib/utils.ts` | Modify | Add `formatSpeed(speedInFeet)` helper |
| `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` | Modify | Add `CHECK` mode with Normal/Advantage/Disadvantage & modifier breakdown |
| `dungeoneer-frontend/app/characters/[id]/page.tsx` | Modify | Add THP input/button in HP card; use `formatSpeed`; make Abilities/Skills/Saves clickable; include `character.skillProficiencies` in `proficientSkillsLower` |
| `dungeoneer-frontend/app/characters/new/page.tsx` | Modify | Use `formatSpeed` in Step 2 lineage list and detail badge |
| `dungeoneer-frontend/app/encyclopedia/lineages/page.tsx` | Modify | Replace `${lineage.speed} m` with `formatSpeed(lineage.speed)` |
| `dungeoneer-frontend/components/encyclopedia/lineage-detail-modal.tsx` | Modify | Replace hardcoded `(9m)` with `formatSpeed(lineage.speed)` |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Clarify lineage speed unit as `pés` with live `formatSpeed` preview |
| `dungeoneer-frontend/__tests__/character-sheet.test.tsx` | Modify | Add Vitest coverage for THP controls, `formatSpeed`, and Ability/Skill/Save roll modal |

### Data Model & API Changes
- None. Uses existing `PUT /api/characters/{id}` (`hitPointsTemp`) and integer feet `speed` field.

## Acceptance Criteria

- [ ] **Given** a character sheet with `hitPointsTemp: 0` **When** the user enters `8` in the THP control on the **Pontos de Vida** card and clicks the THP button **Then** `PUT /api/characters/{id}` is dispatched with `hitPointsTemp: 8` and the HP card updates to display `PV Temp: 8`.
- [ ] **Given** a character with `speed: 30` (or `25` / `35`) **When** viewing the Character Sheet, Creation Wizard, or Lineages Encyclopedia/Modal **Then** speed displays as `9m (30 pés)` (or `7,5m (25 pés)` / `10,5m (35 pés)`), with zero occurrences of `30 m` or hardcoded `(9m)`.
- [ ] **Given** a character sheet **When** the user clicks an Ability Score card (e.g., `Força`), a Saving Throw row (e.g., `Destreza`), or a Skill row (e.g., `Furtividade`) **Then** `DiceRollerModal` opens in `CHECK` mode pre-populated with the clicked check's title, modifier, and proficiency breakdown, allowing Normal / Advantage / Disadvantage d20 rolls.
- [ ] **Given** a legacy character with class-selected `skillProficiencies` **When** viewing the `Perícias` tab and clicking a class-proficient skill **Then** the proficiency indicator and roll modal breakdown reflect the proficiency bonus accurately.

## Defensive Security & Validation Considerations

### Input Validation
- Reject negative or non-integer THP inputs client-side (`Math.max(0, Math.floor(val))`), backed by server-side `@Min(0)` on `UpdateCharacterRequest.hitPointsTemp`.

### Secret Isolation
- No credentials, tokens, or secrets involved.

### Authorization & Authentication Impact
- THP updates go through existing authenticated `PUT /api/characters/{id}` with character ownership validation.

### Other Security Risks
- None; check rolls use client-side RNG and do not mutate server state.

## Testing Strategy & Shift-Left Plan

### Regression & Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TR-01 | Enter THP value and click THP button in `Pontos de Vida` card | Frontend Unit (Vitest + RTL) | Calls `PUT /api/characters/{id}` with `hitPointsTemp` and preserves `Dano`/`Cura` tests |
| TR-02 | `formatSpeed` for `25`, `30`, `35`, `40`, `0`/`null` | Frontend Unit (Vitest) | Returns `7,5m (25 pés)`, `9m (30 pés)`, `10,5m (35 pés)`, `12m (40 pés)`, `9m (30 pés)` |
| TR-03 | Click Ability card, Saving Throw row, and Skill row on Character Sheet | Frontend Unit (Vitest + RTL) | Opens `DiceRollerModal` with matching label, modifier, and executes Normal/Adv/Disadv rolls |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Enter negative or empty THP input | Frontend Unit (Vitest + RTL) | Button disabled or ignored; no invalid API call sent |
| TE-02 | Existing `ActionsTab` combat attack/damage roll in `DiceRollerModal` | Frontend Unit (Vitest + RTL) | 100% backwards-compatible; zero regressions |

### Test Commands
- **Frontend tests:** `npm --prefix dungeoneer-frontend test`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Breaking existing `character-sheet.test.tsx` queries on HP card (`Dano`/`Cura`) | Low | Med | Use distinct labels/test-ids (`input-temp-hp`, `btn-apply-temp-hp`) and run full Vitest suite |
| Breaking `ActionsTab` usage of `DiceRollerModal` | Low | High | Default `mode` to `'COMBAT'` so all existing callers behave identically |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document inline THP control in HP card, canonical `Xm (Y pés)` speed formatting across Sheet/Wizard/Encyclopedia, and clickable Ability/Skill/Save check roll modal triggers.
