# Tasks: `002-fix-grimoire-spell-slots-and-detail-modal`

> **Proposal:** `openspec/changes/002-fix-grimoire-spell-slots-and-detail-modal/proposal.md`
> **Execution Order:** `002` (High)
> **Status:** ready-for-manual-test

---

## Phase 1 — Legacy Data & Schema Migration
- [x] **1.1** Create Flyway migration `player-character-service/backend/src/main/resources/db/migration/V36__backfill_character_spell_slots.sql` to remove stale non-override rows (`slots_max = 0` or `PACT` on non-Warlock characters) and clamp `slots_used <= slots_max`.

## Phase 2 — Backend Domain, Sync & Lifecycle Integration
- [x] **2.1** Map `spellcasting_type`, `spellcasting_ability`, and `spell_preparation_type` in `SubclassJpaEntity.java` and `SubclassDto.java`.
- [x] **2.2** Fix `Srd2024RulesEngine.calculateStandardSpellSlots` to filter out `NONE` / `PACT` progressions before evaluating single half-caster rounding.
- [x] **2.3** Implement `SpellSlotSyncService` to calculate and idempotently synchronize `STANDARD` and `PACT` slots from character `ClassProgression` + `Archetype` + `Subclass`, preserving `is_manual_override = true` rows.
- [x] **2.4** Wire `SpellSlotSyncService` into `CreateCharacterService`, `LevelUpService`, and `CharacterQueryService` (lazy initialization for legacy characters).
- [x] **2.5** Hydrate `spellSlots`, `combatState` (via `StatusEffectService.computeCombatState`), and enriched `CharacterClassSummaryDto` (`archetypeId`, `subclassId`, `spellcastingType`, `spellcastingAbility`, `spellPreparationType`) in `CharacterSheetHydrator`, `CharacterSheetResult`, `CharacterSheetResponse`, and `PlayerCharacterWebMapper`.
- [x] **2.6** Update `GrimoireService` & `GrimoireController` (`ManageGrimoireUseCase`): clamp `slotsUsed <= slotsMax` on `PATCH /spell-slots`, mark manual `slotsMax` changes as `isManualOverride = true`, add `GET /api/characters/{id}/spell-slots` and `POST /api/characters/{id}/spell-slots/reset`, and enrich `CharacterSpellDto` with `ruleset`, `source`, `mechanicalProperties`, and `statusEffects`.
- [x] **2.7** Implement Short Rest (`PACT` slots + `SHORT_REST` free casts) and Long Rest (`STANDARD` + `PACT` slots + `SHORT_REST`/`LONG_REST` free casts) recovery in `RestService.java`.

## Phase 3 — Frontend Grimoire & Cache Fixes
- [x] **3.1** Fix React Query invalidation key `['character', characterId]` → `['characters', characterId]` across all mutations in `dungeoneer-frontend/lib/api/grimoire.ts`, add `useResetSpellSlots`, and extend `CharacterSpell` / `CharacterResponse` types in `lib/api/grimoire.ts` and `lib/api/characters.ts`.
- [x] **3.2** Update `dungeoneer-frontend/app/characters/[id]/page.tsx` to pass typed `spellSlots`, `combatState`, and `classes` metadata into `SpellsTab` and `StatusEffectsBar`.
- [x] **3.3** Update `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` (and `spell-detail-modal.tsx` as needed):
  - Make spell cards clickable to open `SpellDetailModal` (using `e.stopPropagation()` on `Preparar`, `Conjurar`, and `Remover` buttons).
  - Conditionally render `"Espaços de Magia (Padrão)"` and `"Magia de Pacto (Descanso Curto)"` strictly according to the character's casting classes or active manual overrides.
  - Add `"Configurar Espaços"` UI for editing `slotsMax` (1º–9º círculo, Padrão/Pacto) and `"Restaurar Padrão da Classe"`.

## Phase 4 — Shift-Left Automated Tests
- [x] **4.1** Backend Unit Tests: `Srd2024RulesEngine` half-caster multiclass rounding, `SpellSlotSyncService` (single/multiclass/third-caster/override preservation), `GrimoireService.updateSpellSlot` clamping, and `RestService` Short/Long Rest slot & free-cast recovery.
- [x] **4.2** Backend Integration & Security Tests (Testcontainers + MockMvc): character creation/level-up slot sync, legacy character lazy sync on `GET /api/characters/{id}`, `GET/PATCH/POST /spell-slots/reset`, `UpdateSpellSlotRequest` Jakarta Validation rejections (`400` on out-of-range `slotsMax`/`spellLevel` or invalid `slotType`), ownership/IDOR checks (`403`/`404` for non-owners on `GET /spell-slots`, `PATCH /spell-slots`, `POST /spell-slots/reset`), and `SubclassJpaEntity` third-caster mapping.
- [x] **4.3** Frontend Unit Tests (`__tests__/spells-tab.test.tsx`): spell card click opens `SpellDetailModal`, Pact Magic hidden for non-Warlocks, editable slot configuration & reset, and `['characters', id]` invalidation.
- [x] **4.4** Verify full suites and JaCoCo coverage gate pass (`mvn -f player-character-service/backend/pom.xml clean verify` and `npm --prefix dungeoneer-frontend test`).

## Phase 5 — Spellcasting Roll Modal & Automatic Self-Effects (Extended Scope)
- [x] **5.1** Backend (`GrimoireService.castSpell`): Automatically apply `spell_status_effects` with `target_type = 'SELF'` to `character_status_effects` upon casting (avoiding duplicates and respecting `durationRounds` / `breaksConcentration`).
- [x] **5.2** Frontend (`dice-roller-modal.tsx`): Refactor into independent, conditional sections for **Salvaguarda** (DC, ability, save effect, d20 roll), **Ataque**, **Dano**, **Cura**, and **PV Temporários (THP)**, rendering only sections present on the spell/action and supporting auto-apply for healing and THP.
- [x] **5.3** Frontend (`page.tsx`, `cast-spell-modal.tsx`, `spells-tab.tsx`): Pass character combat/HP/ability props to `SpellsTab`, trigger `DiceRollerModal` after casting spells with rollable mechanics (with cantrip tier & upcast scaling), and auto-apply rolled healing (`min(max, current + roll)`) and THP (`max(currentTHP, roll)`).
- [x] **5.4** Shift-Left Automated Tests: Backend unit/integration test for `SELF` status effect auto-application in `GrimoireService.castSpell`, and Frontend Vitest tests for `DiceRollerModal` (separate conditional sections) and `SpellsTab` post-cast roll modal + auto-apply HP/THP.

## Phase 6 — Review & Archival Gate
- [x] **6.1** Verify all acceptance criteria in `proposal.md` and delta specs in `specs/`.
- [x] **6.2** Archive change via `sdd-spec-archive` once complete.
