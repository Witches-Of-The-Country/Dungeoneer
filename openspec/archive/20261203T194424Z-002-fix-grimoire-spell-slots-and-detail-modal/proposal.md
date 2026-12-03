# Bugfix Proposal: Character Sheet Grimoire Spell Slots, Class Gating & Spell Detail Modal

> **Change ID:** `002-fix-grimoire-spell-slots-and-detail-modal`
> **Execution Order:** `002`
> **Type:** Bugfix & Legacy Adaptation
> **Priority:** High
> **Status:** draft
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Wires class-driven spell slot calculation and hydration across the full character lifecycle (creation, level-up, rest recovery, and sheet read), adds house-rule spell slot configuration and reset-to-default controls, gates Standard vs. Warlock Pact Magic slot sections strictly by character casting progression (or manual override), and makes known/prepared spell cards in the Character Sheet Grimoire clickable to open the full `SpellDetailModal`.

## Motivation

Players and DMs using the Character Sheet `Magias` tab cannot inspect spell details, see accurate class-derived spell slots, or configure house-rule slot counts, while non-Warlock characters erroneously see Pact Magic boxes. Resolving the bugs below restores end-to-end spell slot lifecycle management and Grimoire usability.

## Grouped Bugs & Symptoms

- **Bug 1 (Gerenciador de Magias #1):** Clicking a known/prepared spell card in the Character Sheet `Magias` tab does nothing — only inline `Preparar` / `Conjurar` / remove buttons exist, with no detail modal.
- **Bug 2 (Gerenciador de Magias #2):** Spell Slots are not initialized from the character's class/level and cannot be configured/edited for house rules.
- **Bug 3 (Gerenciador de Magias #3):** `"Magia de Pacto (Descanso Curto)"` appears unconditionally even for characters with zero Warlock levels, and non-casters see empty slot boxes unrelated to their class.

## Root Cause Analysis (Causa Raiz)

1. **Spell Cards Lack Click Handler & Mechanical Fields (`spells-tab.tsx` / `CharacterSpellDto`):**
   - `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` (lines 207–270) renders spell rows with no `onClick` handler and never mounts `SpellDetailModal`.
   - `CharacterSpellDto.java` (lines 5–26) and `GrimoireService.toDto` (lines 209–232) omit `mechanicalProperties`, `statusEffects`, `ruleset`, and `source`, preventing `SpellDetailModal` from showing full spell mechanics when opened from the Grimoire.
2. **Disconnected `RulesEngine` Slot Calculation & Unhydrated `CharacterSheetResponse`:**
   - `Srd2014RulesEngine` and `Srd2024RulesEngine` already implement `calculateStandardSpellSlots` and `calculatePactMagicSlots`, **but no production service invokes them** (`CreateCharacterService`, `LevelUpService`, `CharacterSheetHydrator` never write or hydrate `character_spell_slots`).
   - `CharacterSheetResult`, `CharacterSheetResponse`, `PlayerCharacterWebMapper`, and `CharacterSheetHydrator` omit `spellSlots` and `combatState`; `app/characters/[id]/page.tsx` (lines 894–904) casts `(character as unknown as { spellSlots?: [] }).spellSlots ?? []`, always receiving `[]`.
   - `GrimoireController` only exposes `PATCH /spell-slots` (no `GET /spell-slots` and no reset-to-class-defaults endpoint), and `SpellsTab` has no UI to edit `slotsMax`, toggle `isManualOverride`, or reset to class defaults.
3. **Unconditional Rendering of Standard & Pact Magic Cards (`spells-tab.tsx`):**
   - `spells-tab.tsx` (lines 80–162) unconditionally renders both `"Espaços de Magia (Padrão)"` and `"Magia de Pacto (Descanso Curto)"` without inspecting the character's classes (`CharacterClassSummaryDto` does not even expose `spellcastingType`, `archetypeId`, or `subclassId`).

## Systemic Ripple Effects & Similar Latent Bugs (Repercussão no Código)

1. **React Query Cache Key Mismatch (`lib/api/grimoire.ts`):** All grimoire mutations (`useAddCharacterSpell`, `usePrepareCharacterSpell`, `useRemoveCharacterSpell`, `useCastCharacterSpell`, `useUpdateSpellSlot`, `useApplyStatusEffect`, `useRemoveStatusEffect`, `useTickStatusEffects`) invalidate `['character', characterId]` (singular), whereas `useCharacter(id)` in `lib/api/characters.ts` (line 521) uses `['characters', id]` (plural). Mutations fail to refresh the character sheet!
2. **Third-Caster Subclasses Broken in Persistence (`SubclassJpaEntity.java`):** `V33` added `spellcasting_type`, `spellcasting_ability`, and `spell_preparation_type` to `subclasses` (backfilling *Eldritch Knight* and *Arcane Trickster* as `THIRD`), but `SubclassJpaEntity` does not map those columns and calls the 9-arg constructor leaving `spellcastingType = null`.
3. **Rest Recovery Missing (`RestService.java`):** Line 107 has a placeholder comment and never resets `slots_used = 0` on `PACT` slots (Short Rest) or `STANDARD` + `PACT` slots (Long Rest), nor restores `character_spells.free_casts_remaining` based on `reset_on`.
4. **Half-Caster Multiclass Rounding Bug (`Srd2024RulesEngine.java`):** Lines 191–193 check `casters.size() == 1` without filtering out `NONE` / `PACT` progressions, causing e.g. Paladin 1 / Fighter 1 or Paladin 1 / Warlock 1 to miscalculate rounding.
5. **`slotsUsed` Clamping Bug (`GrimoireService.updateSpellSlot`):** Lowering `slotsMax` below `slotsUsed` without passing `slotsUsed` leaves `slotsUsed > slotsMax` in DB.
6. **Unhydrated `CombatState`:** `StatusEffectService.computeCombatState` is never called by `CharacterSheetHydrator`, leaving `StatusEffectsBar` and `canAct` unhydrated on sheet load.

## Legacy Code & Data Adaptation Strategy (Adequação de Legado)

### Legacy Impact Matrix
| Legacy Artifact / Table | Discrepancy Identified | Adaptation / Migration Action |
|-------------------------|------------------------|-------------------------------|
| `player_character.character_spell_slots` | Existing characters created before this fix have 0 rows, or may have stale `PACT` / `slots_max = 0` / `slots_used > slots_max` rows | Flyway migration **`V36__backfill_character_spell_slots.sql`** to clean invalid non-override rows (`slots_max = 0`, `PACT` on non-Warlocks), clamp `slots_used <= slots_max`, and backfill initial class slots + runtime idempotent `SpellSlotSyncService` |
| `player_character.subclasses` | `SubclassJpaEntity` ignores `spellcasting_type`, `spellcasting_ability`, `spell_preparation_type` | Map V33 columns in `SubclassJpaEntity` & `SubclassDto` so existing third-caster characters resolve `THIRD` |
| House-rule manual overrides (`is_manual_override = true`) | Level-up or sync could overwrite DM/player custom slot counts | `SpellSlotSyncService` strictly preserves rows with `is_manual_override = true` (only clamping `slots_used <= slots_max`) unless the user explicitly clicks "Restaurar Padrão da Classe" |

## Scope

### In Scope
- Implement idempotent `SpellSlotSyncService` calculating Standard (`FULL`, `HALF`, `THIRD`) and Warlock `PACT` slots via `RulesEngine`, preserving `is_manual_override = true`, and cleaning obsolete non-override rows.
- Wire `SpellSlotSyncService` into `CreateCharacterService`, `LevelUpService`, `CharacterQueryService` (lazy sync fallback for legacy characters), and a new `POST /api/characters/{id}/spell-slots/reset` endpoint (+ `GET /api/characters/{id}/spell-slots`).
- Map `spellcasting_type`, `spellcasting_ability`, `spell_preparation_type` in `SubclassJpaEntity` and `SubclassDto`.
- Fix `Srd2024RulesEngine.calculateStandardSpellSlots` filtering of `NONE`/`PACT` progressions.
- Fix `GrimoireService.updateSpellSlot` to clamp `slotsUsed <= slotsMax` and set `isManualOverride = true` when `slotsMax` is manually altered.
- Hydrate `spellSlots`, `combatState`, and enriched `CharacterClassSummaryDto` (`archetypeId`, `subclassId`, `spellcastingType`, `spellcastingAbility`, `spellPreparationType`) in `CharacterSheetHydrator`, `CharacterSheetResult`, `CharacterSheetResponse`, and `PlayerCharacterWebMapper`.
- Enrich `CharacterSpellDto` with `ruleset`, `source`, `mechanicalProperties`, and `statusEffects`.
- Auto-apply `SELF` status effects (`targetType = 'SELF'`) in `GrimoireService.castSpell` upon casting a spell.
- Implement Short/Long Rest slot & `free_casts_remaining` recovery in `RestService`.
- Create Flyway migration `V36__backfill_character_spell_slots.sql`.
- Frontend:
  - Fix React Query invalidation key `['character', characterId]` → `['characters', characterId]` in `lib/api/grimoire.ts`.
  - Make `SpellsTab` spell cards clickable to open `SpellDetailModal` (with `e.stopPropagation()` on action buttons).
  - Gate Standard vs. Pact Magic slot cards strictly by the character's casting classes (or existing `isManualOverride` slots) — never show `"Magia de Pacto (Descanso Curto)"` for non-Warlocks without manual override.
  - Add `"Configurar Espaços"` UI allowing players/DMs to edit `slotsMax` (levels 1–9, Standard or Pact) for house rules and reset back to class defaults.
  - Trigger `DiceRollerModal` automatically after casting any spell that has an attack roll (`attackType`), saving throw (`saveAbility`), `damageRolls`, `healingRolls`, or `tempHpRolls` (with cantrip tier scaling and upcast slot scaling).
  - Refactor `DiceRollerModal` to render independent, conditional sections for **Salvaguarda** (DC, ability, save effect, d20 roll), **Ataque**, **Dano**, **Cura**, and **PV Temporários (THP)** — displaying only the sections present on the spell/action.
  - Auto-apply rolled `healingRolls` (clamped to `hitPointsMax`) and `tempHpRolls` (`hitPointsTemp = rolled`, replacing any previous THP) to the character sheet via `useUpdateCharacter`.

### Out of Scope
- Homebrew spell builder controls & SRD spell mechanics backfill (handled in `001-fix-homebrew-spell-creation-and-legacy-mechanics`).
- Character Sheet THP button, Speed formatting, and Ability/Skill/Save roll modals (handled in `003-fix-character-sheet-thp-speed-and-roll-modals`).

## Proposed Solution

### Technical Approach
1. **Backend Sync & Hydration:**
   - Create `SpellSlotSyncService` (application service) resolving each `ClassProgression`'s effective `SpellcastingType` (`subclass.spellcastingType != null ? subclass.spellcastingType : archetype.spellcastingType`).
   - Compute expected Standard slots (`FULL`/`HALF`/`THIRD` only) and Pact slots (`PACT` total level) via `RulesEngine.forRuleset(character.getRuleset())`.
   - Upsert non-overridden rows, delete non-overridden rows with `expected == 0`, preserve `is_manual_override == true` rows.
   - Hydrate `spellSlots` and `combatState` (via `StatusEffectService.computeCombatState`) in `CharacterSheetHydrator`.
   - Complete `RestService.takeRest` to restore `PACT` slots + `SHORT_REST` free casts on Short Rest, and all slots + `SHORT_REST`/`LONG_REST` free casts on Long Rest.
2. **Flyway Migration (`V36`):**
   - Clean invalid non-overridden `character_spell_slots` rows and clamp `slots_used <= slots_max`.
3. **Frontend Grimoire UX:**
   - Update `lib/api/characters.ts` and `lib/api/grimoire.ts` with typed `spellSlots`, `combatState`, `CharacterClassSummary.spellcastingType`, `useResetSpellSlots`, and fixed `['characters', characterId]` invalidations.
   - Update `SpellsTab`:
     - Compute `hasStandardCasting` and `hasPactCasting` from `classes` + existing manual overrides.
     - Render Standard card only when `hasStandardCasting || standardSlots.length > 0`; render Pact Magic card only when `hasPactCasting || pactSlots.length > 0`.
     - Add inline/modal `"Configurar Espaços"` editor (edit `slotsMax` per circle + add custom house-rule circle + `"Restaurar Padrão da Classe"` button).
     - Attach `onClick={() => setSelectedSpell(spell)}` on each spell card and render `SpellDetailModal`.
4. **Post-Cast Roll Modal & Automatic Self-Effects (Phase 5):**
   - `GrimoireService.castSpell` queries `spell_status_effects` with `target_type = 'SELF'`, inserts non-duplicate `character_status_effects` entries with `sourceSpellId`, `sourceName`, and `remainingRounds`, and clears concentration if `breaksConcentration` is true.
   - `CastSpellModal` emits `onCastSuccess(spell, castLevel)` after slot consumption; `SpellsTab` opens `DiceRollerModal` whenever the spell has `attackType != 'NONE'`, `saveAbility`, `damageRolls`, `healingRolls`, or `tempHpRolls` (applying cantrip tier and upcast scaling).
   - `DiceRollerModal` renders independent conditional sections (**Ataque**, **Salvaguarda**, **Dano**, **Cura**, **PV Temporários**) only when present; self-targeted spells (`rangeArea` matching `Self`/`Pessoal`) auto-apply rolled healing (`min(max, current + rolled)`) and THP (`hitPointsTemp = rolled`), while non-self healing/THP spells offer a one-click apply button.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/src/main/resources/db/migration/V36__backfill_character_spell_slots.sql` | Create | Clean stale/invalid `character_spell_slots` rows and clamp `slots_used <= slots_max` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SubclassJpaEntity.java` | Modify | Map `spellcasting_type`, `spellcasting_ability`, `spell_preparation_type` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/SubclassDto.java` | Modify | Expose subclass spellcasting fields |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Srd2024RulesEngine.java` | Modify | Filter `NONE`/`PACT` before checking single half-caster rounding |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/SpellSlotSyncService.java` | Create | Idempotent class-based Standard & Pact slot synchronization |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterClassSummaryDto.java` | Modify | Include `archetypeId`, `subclassId`, `spellcastingType`, `spellcastingAbility`, `spellPreparationType` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterSheetResult.java` | Modify | Add `spellSlots` and `combatState` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/dto/CharacterSheetResponse.java` | Modify | Expose `spellSlots` and `combatState` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/mapper/PlayerCharacterWebMapper.java` | Modify | Map `spellSlots` and `combatState` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterSheetHydrator.java` | Modify | Hydrate `spellSlots`, `combatState`, and effective casting metadata |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterQueryService.java` | Modify | Lazy sync for legacy characters & enriched `CharacterClassSummaryDto` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CreateCharacterService.java` | Modify | Initialize spell slots on creation |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/LevelUpService.java` | Modify | Sync spell slots on level-up / multiclass / subclass unlock |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/RestService.java` | Modify | Restore Pact/Standard slots and `free_casts_remaining` on Short/Long Rest |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/GrimoireService.java` | Modify | Clamp `slotsUsed`, add `getSpellSlots` & `resetSpellSlots`, enrich `CharacterSpellDto` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/in/ManageGrimoireUseCase.java` | Modify | Add `getSpellSlots` and `resetSpellSlots` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/controller/GrimoireController.java` | Modify | Add `GET /spell-slots` and `POST /spell-slots/reset` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterSpellDto.java` | Modify | Add `ruleset`, `source`, `mechanicalProperties`, `statusEffects` |
| `dungeoneer-frontend/lib/api/grimoire.ts` | Modify | Fix `['characters', characterId]` cache invalidation, add `useResetSpellSlots`, enrich `CharacterSpell` |
| `dungeoneer-frontend/lib/api/characters.ts` | Modify | Add `spellSlots`, `combatState`, and class `spellcastingType` to `CharacterResponse` |
| `dungeoneer-frontend/app/characters/[id]/page.tsx` | Modify | Pass typed `spellSlots`, `combatState`, `classes`, `level`, `abilityScores`, `proficiencyBonus`, and HP/THP props to `SpellsTab` & `StatusEffectsBar` |
| `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` | Modify | Clickable spell cards opening `SpellDetailModal`, class-gated Standard/Pact visibility, editable slot config & reset UI, post-cast `DiceRollerModal` orchestration with scaling and HP/THP auto-apply |
| `dungeoneer-frontend/components/character-sheet/cast-spell-modal.tsx` | Modify | Emit `onCastSuccess(spell, castLevel)` callback after slot consumption |
| `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` | Modify | Separate conditional sections for Salvaguarda, Ataque, Dano, Cura, and PV Temporários, plus auto-apply HP/THP support |
| `dungeoneer-frontend/components/encyclopedia/spell-detail-modal.tsx` | Modify | Accept `CharacterSpell` / `Spell` shape cleanly |

### Data Model & API Changes
- **GET `/api/characters/{id}`**: Now returns populated `spellSlots` (`CharacterSpellSlotDto[]`), `combatState` (`CombatStateDto`), and class `spellcastingType` metadata.
- **GET `/api/characters/{id}/spell-slots`**: Returns synced spell slots for the character.
- **POST `/api/characters/{id}/spell-slots/reset`**: Clears `is_manual_override` and recalculates all slots from class progressions.
- **Flyway `V36`**: Cleans/clamps legacy `character_spell_slots` records.

## Acceptance Criteria

- [ ] **Given** a Wizard level 3 (no Warlock levels) opening the `Magias` tab **When** the sheet loads **Then** Standard Spell Slots show 4×1st and 2×2nd circle slots, and `"Magia de Pacto (Descanso Curto)"` is **not** rendered.
- [ ] **Given** a pure Warlock level 3 opening the `Magias` tab **When** the sheet loads **Then** only `"Magia de Pacto (Descanso Curto)"` (2×2nd circle) is rendered and Standard Spell Slots are hidden.
- [ ] **Given** a multiclass Sorcerer 3 / Warlock 2 **When** opening `Magias` **Then** both Standard Spell Slots and Pact Magic Slots are rendered accurately; **When** taking a Short Rest **Then** only Pact slots (and `SHORT_REST` innate casts) recover; **When** taking a Long Rest **Then** both recover.
- [ ] **Given** a Fighter (level 3) picking *Eldritch Knight* (`THIRD`) **When** leveling up **Then** 2×1st circle Standard Spell Slots are automatically created.
- [ ] **Given** a player editing a spell slot's `slotsMax` via `"Configurar Espaços"` (house rule) **When** saving **Then** the updated max persists (`isManualOverride = true`), refreshes the character sheet immediately, survives subsequent level-ups, and can be reverted via `"Restaurar Padrão da Classe"`.
- [ ] **Given** a character with known/prepared spells **When** the user clicks on a spell card (outside `Preparar`/`Conjurar`/`Remover` buttons) **Then** `SpellDetailModal` opens displaying full spell description, components, damage/healing mechanics, and status effects.
- [ ] **Given** a legacy caster character created before this fix with 0 rows in `character_spell_slots` **When** their sheet is fetched **Then** their class-appropriate slots are initialized seamlessly without discrepancy.
- [ ] **Given** a spell with attack, saving throw, damage, healing, or temp HP mechanics **When** the player confirms casting in `CastSpellModal` **Then** the slot is consumed, `DiceRollerModal` opens automatically with scaled dice and only the applicable sections (Salvaguarda, Ataque, Dano, Cura, PV Temporários) rendered.
- [ ] **Given** a spell with `SELF` status effects, `healingRolls`, or `tempHpRolls` **When** cast and rolled **Then** `SELF` status effects are automatically applied on cast, healing increases `hitPointsCurrent` up to `hitPointsMax`, and THP replaces `hitPointsTemp` with `rolled`.

## Defensive Security & Validation Considerations

### Input Validation
- Enforce `@Min(0) @Max(20)` on `slotsMax`, `@Min(0)` on `slotsUsed`, `@Min(1) @Max(9)` on `spellLevel`, and allowlisted `slotType` (`STANDARD` | `PACT`) on `UpdateSpellSlotRequest`.
- Clamp `slotsUsed = Math.min(slotsUsed, slotsMax)` server-side on every slot mutation or sync.

### Secret Isolation
- No credentials, tokens, or secrets involved.

### Authorization & Authentication Impact
- `GET /spell-slots`, `PATCH /spell-slots`, and `POST /spell-slots/reset` enforce character ownership (`userId`) identically to existing `GrimoireController` endpoints (`403`/`404` for non-owners).

### Other Security Risks
- Prevents IDOR by validating character ownership before reading, mutating, or resetting spell slots.

## Testing Strategy & Shift-Left Plan

### Regression & Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TR-01 | Create Wizard 1 / Warlock 1 / Fighter 1 + level up to 3 (including *Eldritch Knight* `THIRD`) | Integration (Testcontainers) | Correct `STANDARD` / `PACT` slots persisted; zero `PACT` rows on non-Warlocks |
| TR-02 | `Srd2024RulesEngine` Paladin 1 / Fighter 1 & Paladin 1 / Warlock 1 multiclass rounding | Unit (JUnit 5) | Accurate effective caster level independent of `NONE`/`PACT` entries |
| TR-03 | `RestService` Short Rest vs Long Rest on Sorcerer/Warlock multiclass + innate spells | Unit & Integration | Short Rest restores Pact + `SHORT_REST` free casts; Long Rest restores all |
| TR-04 | `PATCH /spell-slots` manual override + `LevelUpService` preservation + `POST /spell-slots/reset` | Integration (MockMvc + Testcontainers) | Override persists across level-up and reverts on reset |
| TR-05 | `SpellsTab` click on spell card opens `SpellDetailModal`; Pact card hidden for Wizard; slot editor updates & resets | Frontend Unit (Vitest + RTL) | Modal opens, Pact section absent for non-Warlock, cache key `['characters', id]` invalidated |
| TR-06 | `GrimoireService.castSpell` with `SELF` vs `TARGET` `spell_status_effects` | Unit / Integration (JUnit 5) | `SELF` status effects auto-applied without duplicates; `TARGET` effects not applied to caster |
| TR-07 | Post-cast `DiceRollerModal` conditional sections & self HP/THP auto-apply | Frontend Unit (Vitest + RTL) | Only applicable sections render; cantrip/upcast scaling applied; self-healing/THP auto-applied |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Legacy character with 0 `character_spell_slots` rows fetched via `GET /api/characters/{id}` | Integration (Testcontainers) | Lazily synced & returned with expected class slots |
| TE-02 | Lowering `slotsMax` below current `slotsUsed` without passing `slotsUsed` | Unit (JUnit 5) | `slotsUsed` clamped to new `slotsMax` |
| TE-03 | Casting a `SELF` status spell twice or an ally-targeted healing spell | Unit (JUnit 5) & Vitest | Duplicate `SELF` status prevented; ally-targeted healing does not auto-heal caster |

### Test Commands
- **Backend tests:** `mvn -f player-character-service/backend/pom.xml clean test`
- **Frontend tests:** `npm --prefix dungeoneer-frontend test`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| `@Transactional(readOnly = true)` on `CharacterQueryService.getCharacter` blocks lazy slot persistence | High | High | Either remove `readOnly = true` when lazy-inserting missing rows or compute/persist cleanly via dedicated writable transaction |
| Manual house-rule slots overwritten on level-up | Med | High | Gate `SpellSlotSyncService` updates strictly on `!slot.isManualOverride()` |

## Specification Changes & Delta Stubs

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Automatic class/multiclass/third-caster slot sync, `GET/POST /spell-slots/reset`, `RestService` slot/free-cast recovery, and `CharacterSheetResponse` hydration of `spellSlots` & `combatState`.

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Document Flyway migration `V36__backfill_character_spell_slots.sql` and `SubclassJpaEntity` V33 column mapping.

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Clickable spell cards opening `SpellDetailModal`, class-gated Standard vs. Pact Magic slot visibility, editable house-rule slot configuration UI, and `['characters', id]` cache invalidation.
