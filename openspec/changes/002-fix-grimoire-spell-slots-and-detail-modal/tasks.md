# Tasks: `002-fix-grimoire-spell-slots-and-detail-modal`

> **Proposal:** `openspec/changes/002-fix-grimoire-spell-slots-and-detail-modal/proposal.md`
> **Execution Order:** `002` (High)
> **Status:** pending

---

## Phase 1 — Legacy Data & Schema Migration
- [ ] **1.1** Create Flyway migration `player-character-service/backend/src/main/resources/db/migration/V35__backfill_character_spell_slots.sql` to remove stale non-override rows (`slots_max = 0` or `PACT` on non-Warlock characters) and clamp `slots_used <= slots_max`.

## Phase 2 — Backend Domain, Sync & Lifecycle Integration
- [ ] **2.1** Map `spellcasting_type`, `spellcasting_ability`, and `spell_preparation_type` in `SubclassJpaEntity.java` and `SubclassDto.java`.
- [ ] **2.2** Fix `Srd2024RulesEngine.calculateStandardSpellSlots` to filter out `NONE` / `PACT` progressions before evaluating single half-caster rounding.
- [ ] **2.3** Implement `SpellSlotSyncService` to calculate and idempotently synchronize `STANDARD` and `PACT` slots from character `ClassProgression` + `Archetype` + `Subclass`, preserving `is_manual_override = true` rows.
- [ ] **2.4** Wire `SpellSlotSyncService` into `CreateCharacterService`, `LevelUpService`, and `CharacterQueryService` (lazy initialization for legacy characters).
- [ ] **2.5** Hydrate `spellSlots`, `combatState` (via `StatusEffectService.computeCombatState`), and enriched `CharacterClassSummaryDto` (`archetypeId`, `subclassId`, `spellcastingType`, `spellcastingAbility`, `spellPreparationType`) in `CharacterSheetHydrator`, `CharacterSheetResult`, `CharacterSheetResponse`, and `PlayerCharacterWebMapper`.
- [ ] **2.6** Update `GrimoireService` & `GrimoireController` (`ManageGrimoireUseCase`): clamp `slotsUsed <= slotsMax` on `PATCH /spell-slots`, mark manual `slotsMax` changes as `isManualOverride = true`, add `GET /api/characters/{id}/spell-slots` and `POST /api/characters/{id}/spell-slots/reset`, and enrich `CharacterSpellDto` with `ruleset`, `source`, `mechanicalProperties`, and `statusEffects`.
- [ ] **2.7** Implement Short Rest (`PACT` slots + `SHORT_REST` free casts) and Long Rest (`STANDARD` + `PACT` slots + `SHORT_REST`/`LONG_REST` free casts) recovery in `RestService.java`.

## Phase 3 — Frontend Grimoire & Cache Fixes
- [ ] **3.1** Fix React Query invalidation key `['character', characterId]` → `['characters', characterId]` across all mutations in `dungeoneer-frontend/lib/api/grimoire.ts`, add `useResetSpellSlots`, and extend `CharacterSpell` / `CharacterResponse` types in `lib/api/grimoire.ts` and `lib/api/characters.ts`.
- [ ] **3.2** Update `dungeoneer-frontend/app/characters/[id]/page.tsx` to pass typed `spellSlots`, `combatState`, and `classes` metadata into `SpellsTab` and `StatusEffectsBar`.
- [ ] **3.3** Update `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` (and `spell-detail-modal.tsx` as needed):
  - Make spell cards clickable to open `SpellDetailModal` (using `e.stopPropagation()` on `Preparar`, `Conjurar`, and `Remover` buttons).
  - Conditionally render `"Espaços de Magia (Padrão)"` and `"Magia de Pacto (Descanso Curto)"` strictly according to the character's casting classes or active manual overrides.
  - Add `"Configurar Espaços"` UI for editing `slotsMax` (1º–9º círculo, Padrão/Pacto) and `"Restaurar Padrão da Classe"`.

## Phase 4 — Shift-Left Automated Tests
- [ ] **4.1** Backend Unit Tests: `Srd2024RulesEngine` half-caster multiclass rounding, `SpellSlotSyncService` (single/multiclass/third-caster/override preservation), `GrimoireService.updateSpellSlot` clamping, and `RestService` Short/Long Rest slot & free-cast recovery.
- [ ] **4.2** Backend Integration Tests (Testcontainers + MockMvc): character creation/level-up slot sync, legacy character lazy sync on `GET /api/characters/{id}`, `GET/PATCH/POST /spell-slots/reset`, and `SubclassJpaEntity` third-caster mapping.
- [ ] **4.3** Frontend Unit Tests (`__tests__/spells-tab.test.tsx`): spell card click opens `SpellDetailModal`, Pact Magic hidden for non-Warlocks, editable slot configuration & reset, and `['characters', id]` invalidation.
- [ ] **4.4** Verify full suites pass (`mvn -f player-character-service/backend/pom.xml clean test` and `npm --prefix dungeoneer-frontend test`).

## Phase 5 — Review & Archival Gate
- [ ] **5.1** Verify all acceptance criteria in `proposal.md` and delta specs in `specs/`.
- [ ] **5.2** Archive change via `sdd-spec-archive` once complete.
