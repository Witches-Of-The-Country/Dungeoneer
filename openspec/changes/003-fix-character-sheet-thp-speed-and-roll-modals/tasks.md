# Tasks: `003-fix-character-sheet-thp-speed-and-roll-modals`

> **Proposal:** `openspec/changes/003-fix-character-sheet-thp-speed-and-roll-modals/proposal.md`
> **Execution Order:** `003` (Medium)
> **Status:** pending

---

## Phase 1 — Shared Utilities & Speed Formatting Fixes
- [ ] **1.1** Add `formatSpeed(speedInFeet?: number | null): string` helper in `dungeoneer-frontend/lib/utils.ts` converting feet to `Xm (Y pés)` (e.g., `9m (30 pés)`, `7,5m (25 pés)`).
- [ ] **1.2** Apply `formatSpeed` across `app/characters/[id]/page.tsx`, `app/characters/new/page.tsx` (Step 2 lineage cards + badge), `app/encyclopedia/lineages/page.tsx` (fixing `${lineage.speed} m`), `components/encyclopedia/lineage-detail-modal.tsx` (fixing hardcoded `(9m)`), and add live metric preview to `components/homebrew/create-homebrew-dialog.tsx` (clarifying `pés` unit).

## Phase 2 — THP Controls & Interactive Check Roll Modals
- [ ] **2.1** Add inline Temporary Hit Points (THP) numeric input and apply button to the **Pontos de Vida** card in `dungeoneer-frontend/app/characters/[id]/page.tsx` wired to `useUpdateCharacter` (`hitPointsTemp`).
- [ ] **2.2** Extend `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` with backwards-compatible `CHECK` mode supporting `Normal` / `Vantagem` / `Desvantagem`, modifier breakdown, and Nat 20 / Nat 1 highlights.
- [ ] **2.3** Wire keyboard-accessible click triggers on Ability Score cards, Saving Throw rows, and Skill rows in `dungeoneer-frontend/app/characters/[id]/page.tsx` to open `DiceRollerModal` in `CHECK` mode, and include `character.skillProficiencies` in `proficientSkillsLower`.

## Phase 3 — Shift-Left Automated Tests
- [ ] **3.1** Add unit tests for `formatSpeed` covering `25`, `30`, `35`, `40`, and fallback/null values.
- [ ] **3.2** Update `dungeoneer-frontend/__tests__/character-sheet.test.tsx` (and add `DiceRollerModal` check-mode tests) covering THP input/submission, `9m (30 pés)` display, Ability/Skill/Save click-to-roll modal, and non-regression of `ActionsTab` combat mode.
- [ ] **3.3** Run `npm --prefix dungeoneer-frontend test` and `npm --prefix dungeoneer-frontend run lint` and verify green.

## Phase 4 — Review & Archival Gate
- [ ] **4.1** Verify all acceptance criteria in `proposal.md` and `specs/frontend-web-app-delta.md`.
- [ ] **4.2** Archive change via `sdd-spec-archive` once complete.
