# Tasks: `001-fix-homebrew-spell-creation-and-legacy-mechanics`

> **Proposal:** `openspec/changes/001-fix-homebrew-spell-creation-and-legacy-mechanics/proposal.md`
> **Execution Order:** `001` (Critical)
> **Status:** completed

---

## Phase 1 — Legacy Data & Schema Migration
- [x] **1.1** Create Flyway migration `player-character-service/backend/src/main/resources/db/migration/V34__backfill_legacy_spell_mechanics_and_status_effects.sql` matching both `-2014`/`-2024` and unsuffixed slugs (`LOWER(name_en)` fallback) to backfill `mechanical_properties` (damage/healing rolls, cantrip/upcast scaling, 2014 vs 2024 values) and `spell_status_effects` (`ON CONFLICT DO NOTHING`), plus normalize any legacy numeric `diceType` JSON entries.

## Phase 2 — Backend Domain, Application & Persistence
- [x] **2.1** Update `Spell.java` and `SpellMechanics.java` (zero framework imports) so `Spell` stores typed `SpellMechanics` instead of hardcoding `SpellMechanics.empty()`.
- [x] **2.2** Add `serializeMechanics` / `deserializeMechanics` with defensive legacy fallbacks (`null`, `"{}"`, unknown properties, numeric `diceType` → `"D8"`) in `SpellJpaEntity.java`.
- [x] **2.3** Replace `String mechanicalProperties` with typed `@Valid` mechanics DTO + `List<@Valid SpellStatusEffectRequest> statusEffects` in `CreateHomebrewSpellRequest.java`; update `SpellDto.java` to expose typed `SpellMechanics` and `List<SpellStatusEffectDto> statusEffects`.
- [x] **2.4** Add batch lookup `findBySpellIdIn` and `deleteBySpellId` to `SpringDataSpellStatusEffectRepository.java`, expose via `ReferenceDataRepository` / `ReferenceDataPersistenceAdapter`, persist validated `spell_status_effects` in `HomebrewService.createSpell` / `updateSpell`, and batch-hydrate them in `ReferenceDataService.getSpells`.
- [x] **2.5** Update `StatusEffectReferenceController` / `SpringDataStatusEffectRepository` so spell creation pickers can query both SRD and caller-owned `HOMEBREW` status effects cleanly.

## Phase 3 — Frontend Homebrew Builder & Encyclopedia
- [x] **3.1** Align TypeScript contracts in `dungeoneer-frontend/lib/api/homebrew.ts` and `dungeoneer-frontend/lib/api/encyclopedia.ts` with typed `SpellMechanics` and `statusEffects`.
- [x] **3.2** Upgrade `CreateHomebrewDialog.tsx` (spells tab): fix `diceType` enum format (`"D4"`..`"D12"`), add Cantrip progression toggle (`level === 0`), Upcast per-level & `higherLevelsDescription` inputs (`level >= 1`), optional Healing/Attack/Save controls, Status Effects selector (`useStatusEffects`), and full edit hydration.
- [x] **3.3** Update `dungeoneer-frontend/app/encyclopedia/spells/page.tsx` and `dungeoneer-frontend/components/encyclopedia/spell-detail-modal.tsx` to display damage/healing dice, scaling rules, and linked status effect badges (with defensive JSON fallback).

## Phase 4 — Shift-Left Automated Tests
- [x] **4.1** Backend Unit Tests: `SpellJpaEntity` legacy `deserializeMechanics` fallback tests and `HomebrewServiceTest` updates for typed `SpellMechanics` + `statusEffects` validation.
- [x] **4.2** Backend Integration Tests (Testcontainers + MockMvc): `POST/PUT /api/reference/spells` with damage + upcast + status effects, invalid `statusEffectId` rejection, and `GET /api/reference/spells` verifying `V34` backfilled SRD 2014/2024 spells.
- [x] **4.3** Frontend Unit Tests (Vitest + RTL): `CreateHomebrewDialog` cantrip vs leveled scaling controls, status effect attachment, edit hydration, and `SpellDetailModal` / Encyclopedia card rendering.
- [x] **4.4** Verify full suites pass (`mvn -f player-character-service/backend/pom.xml clean test` and `npm --prefix dungeoneer-frontend test`).

## Phase 5 — Review & Archival Gate
- [x] **5.1** Verify all acceptance criteria in `proposal.md` and delta specs in `specs/`.
- [x] **5.2** Archive change via `sdd-spec-archive` once complete.
