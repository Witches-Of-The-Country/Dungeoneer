# Proposal: Add Grimoire and Status Effects

> **Change ID:** `add-grimoire-and-status-effects`
> **Status:** draft
> **Author:** @jaca
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

This change introduces the complete **Character Grimoire (Spellcasting)** and **Status Effects** foundation across `player-character-service` and `dungeoneer-frontend`. It delivers: (1) a first-class `StatusEffect` catalog entity (`status_effects` with SRD 5e/2024 conditions seed, DM homebrew support, and combat-control flags `skipsTurn`, `blocksActions`, `blocksReactions`, `blocksMovement`, `breaksConcentration`, `modifiers`), active `character_status_effects` with round-based duration and turn-ticking, `concentratingSpellId`, and a computed `combatState` summary on the character sheet response to lay the groundwork for future Initiative & Combat Order tracking; (2) structured optional **Damage** (with leveled upcasting and character-level cantrip scaling), **Healing** (with upcasting and optional spellcasting modifier), and **Status Effects** (`spell_status_effects` relational links) on spells and the Homebrew Spell/Status Effect creation UI (also fixing the `mechanicalProperties` contract mismatch and edit hydration); (3) `spell_classes` associations, `SpellcastingType.THIRD`, SRD class/subclass preparation metadata backfill, and full support for **Prepared** (Cleric/Druid/Paladin), **Spellbook** (Wizard), **Known** (Bard/Sorcerer/Ranger), **Always-Prepared** (Oath/Domain/Circle/Patron), **Pact Magic** (Warlock short-rest slots), and **Innate/Feat/Lineage** casting modes (`character_spells` + `character_spell_slots` + `RulesEngine` + `RestService`); and (4) the interactive **Magias** tab, **Active Status Effects** header bar, **Cast/Upcast** flow with `DiceRollerModal`, and `'SPELL'` actions integration in the **Ações** tab.

## Motivation

- The Character Sheet currently renders a static `"Em breve — Grimório de Magias em Desenvolvimento"` placeholder in the **Magias** tab, with no way for players to manage known, spellbook, prepared, oath/domain, pact, or innate spells, nor track Standard or Pact spell slots across Short/Long Rests.
- Existing `spells` and `CreateHomebrewDialog` lack optional **Healing** and **Status Effects** fields, cantrip level progression, leveled upcast scaling, and class spell list associations (`spell_classes`), while `CreateHomebrewSpellRequest.mechanicalProperties` currently suffers from a `String` vs JSON object serialization mismatch.
- Modeling `StatusEffect` as a first-class entity with explicit combat-control flags (`skipsTurn`, `blocksActions`, `blocksReactions`, `blocksMovement`, `breaksConcentration`), active `character_status_effects` duration tracking, and `combatState` on the character sheet lays clean groundwork for the upcoming Initiative and Combat Turn Order system without requiring breaking migrations later.

## Scope

### In Scope
- **`StatusEffect` Entity & Combat Groundwork (`player-character-service` + `dungeoneer-frontend`)**:
  - `status_effects` table + SRD 5e/2024 standard conditions seed + DM homebrew CRUD (`/api/reference/status-effects`) + `CreateHomebrewDialog` support.
  - `character_status_effects` table (remaining rounds, source spell/note, concentration link) + apply/remove/turn-tick endpoints.
  - `concentratingSpellId` on `PlayerCharacter` (auto-replaced on new concentration cast; auto-broken on disabling status effects or rest).
  - Computed `combatState` (`canAct`, `canMove`, `canReact`, `shouldSkipTurn`, `activeEffects`) in `CharacterSheetResponse` and active status strip on the Character Sheet header.
- **Spell Mechanics, Scaling & Relational Links**:
  - Strongly typed `SpellMechanics` in `spells.mechanical_properties` JSONB supporting optional **Damage** (attack/save, leveled **upcast** scaling, character-level **cantrip** progression), optional **Healing** (optional spellcasting mod, leveled **upcast** scaling), and `higherLevelsDescription`.
  - `spell_status_effects` join table (FK to `status_effects`, application trigger, duration rounds, repeat save rules).
  - `spell_classes` join table (FK to `archetypes`) + `GET /api/reference/spells` class filter + SRD 2014/2024 backfill for classes, `spell_classes`, and core spell mechanics.
  - Fix `CreateHomebrewSpellRequest` (`SpellMechanics` object instead of raw `String`), fix `CreateHomebrewDialog` edit hydration, and add optional Damage (with cantrip/upcast), Healing (with upcast), Status Effects, and Associated Classes fields to Homebrew Spell creation/editing.
- **Grimoire, Spellcasting Styles & Spell Slots**:
  - Add `THIRD` to `SpellcastingType`; backfill `spell_preparation_type` and `spellcasting_type` on SRD classes/subclasses.
  - `character_spells` table supporting `sourceType` (`CLASS`, `SUBCLASS_OATH_DOMAIN`, `FEAT`, `LINEAGE`, `ITEM`, `CUSTOM`), `castingMode` (`PREPARED`, `SPELLBOOK`, `KNOWN`, `ALWAYS_PREPARED`, `INNATE`), per-source `spellcastingAbility`, and optional `freeCastsMax`/`freeCastsRemaining`/`resetOn`.
  - `character_spell_slots` table + `RulesEngine` calculations for Standard Slots (Full/Half/Third + Multiclass caster level) and Pact Magic Slots (Warlock, restored on Short & Long Rest), with manual slot adjustment and `RestService` restoration.
  - Preparation/Known count vs computed limit (visual warning when exceeded; no hard backend block to allow table/homebrew/item exceptions).
  - `POST /api/characters/{id}/spells/{characterSpellId}/cast` (upcast slot selection, Pact slot or innate free-cast consumption, ritual/cantrip support, `blocksActions` guard/override, concentration tracking).
- **Character Sheet UI (`dungeoneer-frontend`)**:
  - Full **Magias** tab (per-source Spell Save DC & Attack Bonus, Standard vs Pact Slot tracker, Prepared/Known counters, Concentration indicator, source/level/school filters, Add Spell modal with class filter + full catalog toggle, Prepare/Spellbook toggles, Cast/Upcast modal + `DiceRollerModal` integration).
  - Expose damaging/healing prepared/known/innate spells as `'SPELL'` actions in `ActionsTab`.

### Out of Scope
- Spell selection steps during the **Character Creation Wizard** (`/characters/new`) and **Level-Up Wizard Modal** (`level-up-wizard-modal.tsx`) — deferred to a dedicated follow-up spec.
- Creation of `campaign-service` or the full Combat Encounter / Initiative Tracker UI (only the `StatusEffect`, `character_status_effects`, tick, and `combatState` groundwork is built here).
- Full automated rules enforcement for every SRD spell's non-damage/non-healing utility text (e.g., Wish, Polymorph statblock swapping).

## Proposed Solution

### Approach

In `player-character-service`, following strict Hexagonal Clean Architecture (zero framework imports in `domain/`), we introduce `StatusEffect` as a catalog domain aggregate (`status_effects` table) with explicit combat-control flags (`skipsTurn`, `blocksActions`, `blocksReactions`, `blocksMovement`, `breaksConcentration`, `modifiers`) seeded for SRD 5e/2024 conditions and extensible by DMs via `/api/reference/status-effects`. Characters gain `character_status_effects` (tracking remaining rounds, source note, and source spell) and `concentratingSpellId`, with `CharacterSheetHydrator` computing `combatState` (`canAct`, `canMove`, `canReact`, `shouldSkipTurn`) so future combat/initiative orchestration can consume a single authoritative contract.

For spells, we replace the untyped `String` `mechanicalProperties` contract in `CreateHomebrewSpellRequest` with a strongly typed `SpellMechanics` value object (damage rolls, save/attack metadata, leveled upcast scaling, character-level cantrip progression, and healing rolls with optional spellcasting modifier) stored in `spells.mechanical_properties` JSONB, paired with relational `spell_status_effects` and `spell_classes` join tables for referential integrity and fast class/status filtering. `SpellcastingType` gains `THIRD`, SRD classes/subclasses are backfilled with accurate `spell_preparation_type` and `spell_classes` links, and `RulesEngine` (`Srd2014RulesEngine` / `Srd2024RulesEngine`) implements `SpellcastingStrategy` slot progression (single-class, multiclass standard pool, and separate Warlock Pact Magic pool) plus prepared/known limits.

On the character sheet aggregate, `character_spells` unifies `PREPARED`, `SPELLBOOK`, `KNOWN`, `ALWAYS_PREPARED` (Oath/Domain/Circle/Patron), and `INNATE` (Feat/Lineage/Item with `freeCastsMax`/`Remaining`/`resetOn`) under a single `sourceType`-attributed model, while `character_spell_slots` tracks remaining vs max Standard and Pact slots and integrates directly with `RestService` (Short Rest restores Pact Slots and short-rest innate casts; Long Rest restores all slots, long-rest innate casts, and clears temporary concentration/rest-clearing effects).

In `dungeoneer-frontend`, we replace the **Magias** placeholder on `/characters/[id]` with the full Grimoire UI (slot pips, source-aware DC/attack stats, prepared/known counters, add-spell modal with class vs full-catalog toggle, cast/upcast dialog wired to `DiceRollerModal`), add an Active Status Effects strip in the sheet header, surface damaging/healing spells in `ActionsTab`, and upgrade `CreateHomebrewDialog` to support Status Effects, Healing, Damage scaling (cantrip + upcast), and Class associations.

### Impacted Files
<!-- Populated by sdd-code-explorer subagent. -->
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/src/main/resources/db/migration/V33__add_grimoire_and_status_effects.sql` | Create | Create `status_effects`, `character_status_effects`, `spell_status_effects`, `spell_classes`, `character_spells`, `character_spell_slots`, `characters.concentrating_spell_id`; seed SRD conditions; backfill `archetypes`/`subclasses` spellcasting metadata & `spell_classes` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/SpellcastingType.java` | Modify | Add `THIRD` enum constant (`NONE`, `HALF`, `THIRD`, `FULL`, `PACT`) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/SpellPreparationType.java` | Modify | Ensure preparation modes align with `PREPARED`, `KNOWN`, `NONE`, `SPELLBOOK` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Subclass.java` | Modify | Add optional `spellcastingType`, `spellcastingAbility`, `spellPreparationType` for third-caster subclasses |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/SpellMechanics.java` | Create | Typed spell mechanics VO (optional Damage + cantrip/upcast scaling, optional Healing + mod/upcast scaling, save/attack metadata) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Spell.java` | Modify | Replace raw `String mechanicalProperties` with typed `SpellMechanics` plus associated class/status-effect links |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/StatusEffect.java` | Create | First-class domain entity (`skipsTurn`, `blocksActions`, `blocksReactions`, `blocksMovement`, `breaksConcentration`, `modifiers`, `ruleset`, `source`, `ownerId`) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/CharacterStatusEffect.java` | Create | Active status effect on a character (`remainingRounds`, source spell/note, turn-tick logic) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/CharacterSpell.java` | Create | Grimoire entry (`sourceType`, `castingMode`, `spellcastingAbility`, `isPrepared`, `freeCastsMax`/`Remaining`/`resetOn`) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/CharacterSpellSlot.java` | Create | Standard and Pact Magic slot state (`slotLevel`, `slotsMax`, `slotsUsed`, `isPactMagic`, `isManualOverride`) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/CombatState.java` | Create | Computed combat-readiness summary (`canAct`, `canMove`, `canReact`, `shouldSkipTurn`, `concentratingSpellId`, `activeStatusEffects`) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/PlayerCharacter.java` | Modify | Add `concentratingSpellId`, `spells`, `spellSlots`, `statusEffects`, and domain helpers |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/RulesEngine.java` | Modify | Spell slot calculation (Full/Half/Third/Multiclass + Pact Magic), spell save DC, spell attack bonus, prepared/known limits, cantrip/upcast dice scaling |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Srd2014RulesEngine.java` | Modify | Implement 2014 spell slot tables, multiclass caster level math, Pact Magic, and limits |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Srd2024RulesEngine.java` | Modify | Implement 2024 spell slot tables, multiclass caster level math, Pact Magic, and prepared limits |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/exception/SpellSlotExhaustedException.java` | Create | Domain exception for exhausted spell slots / free casts (mapped to HTTP 409) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/exception/ActionBlockedByStatusEffectException.java` | Create | Domain exception when casting is blocked by an active `blocksActions` status effect (mapped to HTTP 409) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CreateHomebrewSpellRequest.java` | Modify | Replace `String mechanicalProperties` with typed `HomebrewSpellMechanicsRequest`, plus `associatedClassIds` and `statusEffects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/HomebrewSpellMechanicsRequest.java` | Create | Validated DTO for spell damage, healing, cantrip/upcast scaling, and save/attack metadata |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/SpellDto.java` | Modify | Expose structured `SpellMechanics`, `associatedClassIds`, and `statusEffects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/SubclassDto.java` | Modify | Expose optional subclass `spellcastingType`, `spellcastingAbility`, `spellPreparationType` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/StatusEffectDto.java` | Create | Catalog `StatusEffect` DTO |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CreateHomebrewStatusEffectRequest.java` | Create | Validated request DTO for `POST`/`PUT /api/reference/status-effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterSpellDto.java` | Create | Hydrated character grimoire spell DTO |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterSpellSlotDto.java` | Create | Character spell slot DTO (Standard & Pact Magic) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterStatusEffectDto.java` | Create | Active character status effect DTO |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CombatStateDto.java` | Create | Computed `combatState` DTO |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterSheetResult.java` | Modify | Add `spellcasting` summary, `spells`, `spellSlots`, `statusEffects`, `concentratingSpellId`, `combatState` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CharacterActionDto.java` | Modify | Include spell metadata for `'SPELL'` actions |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/in/GetReferenceDataUseCase.java` | Modify | Add class filter to `getSpells(...)` and add `getStatusEffects(...)` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/in/CreateHomebrewUseCase.java` | Modify | Add `createStatusEffect` and `updateStatusEffect` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/in/ManageGrimoireUseCase.java` | Create | Inbound port for learning, preparing, removing, casting/upcasting spells, and updating slots/concentration |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/in/ManageStatusEffectsUseCase.java` | Create | Inbound port for applying, removing, and round-ticking character status effects |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/out/ReferenceDataRepository.java` | Modify | Add `StatusEffect`, `spell_classes`, and `spell_status_effects` repository operations |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/out/PlayerCharacterRepositoryPort.java` | Modify | Add `CharacterSpell`, `CharacterSpellSlot`, and `CharacterStatusEffect` persistence methods |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/ReferenceDataService.java` | Modify | Support class filter in `getSpells(...)` and cursor search in `getStatusEffects(...)` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/HomebrewService.java` | Modify | Persist typed `SpellMechanics`, `spell_classes`, `spell_status_effects`; implement `createStatusEffect`/`updateStatusEffect` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/GrimoireService.java` | Create | Implement grimoire management, slot calculation/consumption, upcasting, innate casts, and concentration |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/StatusEffectService.java` | Create | Implement apply/remove/tick status effects and `breaksConcentration` logic |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/RestService.java` | Modify | Restore Pact Magic slots & `SHORT_REST` innate casts on Short Rest; restore all slots & `LONG_REST` casts on Long Rest |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterSheetHydrator.java` | Modify | Hydrate spellcasting stats, grimoire spells, slots, `combatState`, and `'SPELL'` actions |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CreateCharacterService.java` | Modify | Initialize `character_spell_slots` for starting casters |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/LevelUpService.java` | Modify | Sync `character_spell_slots` on level-up or third-caster subclass selection |
| `player-character-service/backend/src/main/java/com/dungeoneer/core/web/GlobalExceptionHandler.java` | Modify | Map `SpellSlotExhaustedException` and `ActionBlockedByStatusEffectException` to RFC 7807 `ProblemDetail` (409) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/dto/CharacterSheetResponse.java` | Modify | Expose `spellcasting`, `spells`, `spellSlots`, `statusEffects`, `concentratingSpellId`, `combatState` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/mapper/PlayerCharacterWebMapper.java` | Modify | Map new grimoire and combat-state fields to web responses |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/controller/ReferenceDataController.java` | Modify | Add `archetypeId`/`classId` filter on `GET /api/reference/spells` and `GET/POST/PUT /api/reference/status-effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/controller/PlayerCharacterController.java` | Modify | Expose `/spells/**`, `/spell-slots/**`, `/status-effects/**` character endpoints (or delegate to focused controllers) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpellJpaEntity.java` | Modify | Map typed `SpellMechanics` JSONB |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataSpellRepository.java` | Modify | Join `spell_classes` filter in `findSpellsWithCursor` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SubclassJpaEntity.java` | Modify | Map optional subclass spellcasting columns |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PlayerCharacterJpaEntity.java` | Modify | Map `concentrating_spell_id` and relations |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/StatusEffectJpaEntity.java` | Create | JPA entity for `status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataStatusEffectRepository.java` | Create | Spring Data repository for `status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpellClassJpaEntity.java` | Create | JPA entity for `spell_classes` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataSpellClassRepository.java` | Create | Spring Data repository for `spell_classes` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpellStatusEffectJpaEntity.java` | Create | JPA entity for `spell_status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataSpellStatusEffectRepository.java` | Create | Spring Data repository for `spell_status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/CharacterSpellJpaEntity.java` | Create | JPA entity for `character_spells` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataCharacterSpellRepository.java` | Create | Spring Data repository for `character_spells` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/CharacterSpellSlotJpaEntity.java` | Create | JPA entity for `character_spell_slots` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataCharacterSpellSlotRepository.java` | Create | Spring Data repository for `character_spell_slots` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/CharacterStatusEffectJpaEntity.java` | Create | JPA entity for `character_status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataCharacterStatusEffectRepository.java` | Create | Spring Data repository for `character_status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/ReferenceDataPersistenceAdapter.java` | Modify | Wire `StatusEffect`, `SpellClass`, and `SpellStatusEffect` persistence |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PlayerCharacterPersistenceAdapter.java` | Modify | Wire `CharacterSpell`, `CharacterSpellSlot`, and `CharacterStatusEffect` persistence |
| `dungeoneer-frontend/lib/api/encyclopedia.ts` | Modify | Add `SpellMechanics`, `StatusEffect`, `associatedClasses`, `classId` filter, and status-effects queries |
| `dungeoneer-frontend/lib/api/homebrew.ts` | Modify | Typed `SpellMechanics` payload, `associatedClassIds`, `statusEffects`, and Status Effect homebrew mutations |
| `dungeoneer-frontend/lib/api/characters.ts` | Modify | Grimoire, spell-slot, concentration, and status-effect types and TanStack Query mutations |
| `dungeoneer-frontend/lib/srd-translations.ts` | Modify | PT-BR translations for SRD conditions/status effects and casting modes |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Fix spell edit hydration; add Healing, Status Effects, Damage cantrip/upcast scaling, Associated Classes, `THIRD` caster option, and Status Effect creation tab |
| `dungeoneer-frontend/components/encyclopedia/spell-detail-modal.tsx` | Modify | Display typed `SpellMechanics` (damage/healing/scaling), status effects, and associated classes |
| `dungeoneer-frontend/app/encyclopedia/spells/page.tsx` | Modify | Add class filter control |
| `dungeoneer-frontend/app/encyclopedia/layout.tsx` | Modify | Add `Efeitos de Status` encyclopedia navigation tab |
| `dungeoneer-frontend/components/encyclopedia-menu.tsx` | Modify | Add `Efeitos de Status` card to Encyclopedia menu |
| `dungeoneer-frontend/app/encyclopedia/status-effects/page.tsx` | Create | Encyclopedia listing & DM homebrew UI for `StatusEffect` |
| `dungeoneer-frontend/app/characters/[id]/page.tsx` | Modify | Replace `"Magias"` placeholder with `SpellsTab`; render `StatusEffectsBar` in sheet header |
| `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` | Create | Full Grimoire tab UI (per-source DC/Attack, Standard & Pact slots, prep/known counters, filters, Add Spell modal, Cast/Upcast trigger) |
| `dungeoneer-frontend/components/character-sheet/cast-spell-modal.tsx` | Create | Cast/Upcast modal with slot/innate selection, scaled dice preview, and `DiceRollerModal` trigger |
| `dungeoneer-frontend/components/character-sheet/status-effects-bar.tsx` | Create | Active Status Effects header bar with duration, turn-tick, combat-control badges, concentration indicator, and apply/remove controls |
| `dungeoneer-frontend/components/character-sheet/actions-tab.tsx` | Modify | Surface `'SPELL'` category actions with Cast/Upcast and `blocksActions` awareness |
| `dungeoneer-frontend/components/character-sheet/dice-roller-modal.tsx` | Modify | Support spell upcast/cantrip scaled damage & healing rolls and save DC display |
| `dungeoneer-frontend/components/character-sheet/rest-modal.tsx` | Modify | Show Pact Magic slot & short-rest innate cast recovery on Short Rest, and all slots on Long Rest |

### Data Model Changes (if applicable)
- New Flyway migrations in `player-character-service`:
  - `status_effects` (UUID PK, `ruleset`, `slug`, `name_en`, `name`, `description`, `skips_turn`, `blocks_actions`, `blocks_reactions`, `blocks_movement`, `breaks_concentration`, `modifiers` JSONB, `source`, `owner_id`) + SRD conditions seed.
  - `spell_status_effects` (`spell_id` FK, `status_effect_id` FK, `trigger_type`, `save_ability`, `duration_rounds`, `repeat_save_end_of_turn`).
  - `spell_classes` (`spell_id` FK, `archetype_id` FK) + SRD 2014/2024 spell-class mappings & `archetypes.spell_preparation_type` / `spellcasting_type` updates.
  - `character_spells` (`id`, `character_id`, `spell_id`, `source_type`, `source_id`, `casting_mode`, `spellcasting_ability`, `is_prepared`, `free_casts_max`, `free_casts_remaining`, `reset_on`, `notes`).
  - `character_spell_slots` (`id`, `character_id`, `slot_type` [`STANDARD` | `PACT`], `spell_level`, `max_slots`, `used_slots`, `is_manual_override`).
  - `character_status_effects` (`id`, `character_id`, `status_effect_id`, `source_spell_id`, `source_name`, `remaining_rounds`, `applied_at`).
  - `characters.concentrating_spell_id` (nullable UUID FK -> `spells.id`).
- API contracts:
  - `/api/reference/status-effects` (`GET`, `POST`, `PUT /{id}`)
  - `GET /api/reference/spells` (`archetypeId` / `classSlug` query filter) + `POST/PUT` typed `SpellMechanics` + `statusEffects` + `classIds`
  - `/api/characters/{id}/spells` (`GET`, `POST`, `PATCH /{spellEntryId}`, `DELETE /{spellEntryId}`, `POST /{spellEntryId}/cast`)
  - `/api/characters/{id}/spell-slots` (`PATCH` manual use/restore/override)
  - `/api/characters/{id}/status-effects` (`POST`, `DELETE /{effectEntryId}`, `POST /tick`)
  - `CharacterSheetResponse` extended with `spellcasting` (per-source stats, standard & pact slots, spells, concentrating spell) and `combatState` (`canAct`, `canMove`, `canReact`, `shouldSkipTurn`, `activeStatusEffects`).

## Acceptance Criteria

- [ ] **Given** a character with a Prepared class (e.g., Cleric), Spellbook class (Wizard), Known class (Bard), Pact Magic class (Warlock), Oath/Domain subclass, or Innate feat (Magic Initiate) **When** viewing and managing their Grimoire **Then** spells are categorized by `sourceType` and `castingMode`, prepared/known counters reflect class rules with non-blocking warnings when exceeded, and `ALWAYS_PREPARED` / `INNATE` spells do not consume class preparation slots.
- [ ] **Given** a spell with optional Damage (including cantrip tier scaling or leveled upcast scaling), optional Healing (with upcast scaling and optional modifier), and optional Status Effects **When** created or edited via Homebrew or loaded from SRD **Then** `SpellMechanics` and `spell_status_effects` persist cleanly and the Spell Detail and Cast/Upcast UI display and roll the scaled dice in `DiceRollerModal`.
- [ ] **Given** a character with Standard Spell Slots, Warlock Pact Slots, or Innate Free Casts **When** they cast a spell (including upcasting) or take a Short/Long Rest **Then** the corresponding slot or free cast is decremented and restored according to D&D 5e/2024 rules (`Short Rest` restores Pact Slots and short-rest innate casts; `Long Rest` restores all slots and long-rest casts).
- [ ] **Given** a character afflicted by an active `StatusEffect` where `blocksActions = true` or `skipsTurn = true` (e.g., `Stunned`, `Paralyzed`, `Unconscious`) **When** inspecting `combatState` or attempting to cast an action spell **Then** `combatState` reports `canAct = false` / `shouldSkipTurn = true`, active concentration is broken if `breaksConcentration = true`, and casting is blocked (unless explicitly overridden by DM/user) while turn-ticking decrements and expires timed effects.

## Defensive Security & Validation Considerations

### Input Validation
- All new and updated backend DTOs (`CreateHomebrewSpellRequest`, `SpellMechanicsRequest`, `CreateHomebrewStatusEffectRequest`, `AddCharacterSpellRequest`, `UpdateCharacterSpellRequest`, `CastSpellRequest`, `UpdateSpellSlotsRequest`, `ApplyStatusEffectRequest`) MUST validate fields with Jakarta Validation (`@NotNull`, `@NotBlank`, `@Min`, `@Max`, `@Size`, `@Valid` on nested objects).
- Spell levels constrained to `0..9`; slot levels constrained to `1..9`; `remainingRounds` >= `0` (or null for indefinite); `diceCount`/`diceType` validated against allowed RPG dice enums/ranges.

### Secret Isolation
- No credentials, API keys, or secrets hardcoded; PostgreSQL and gateway settings continue using existing environment variables.

### Authorization & Authentication Impact
- Reference endpoints (`POST/PUT /api/reference/status-effects`, `POST/PUT /api/reference/spells`) enforce existing DM/owner checks in `ReferenceDataController` / `HomebrewService` (non-DMs cannot create or overwrite another user's or SRD records).
- Character endpoints (`/api/characters/{id}/spells/**`, `/spell-slots`, `/status-effects`) enforce existing character ownership verification (`ownerId` / `SecurityContext`) matching `CharacterController`.

### Other Security Risks
- JSONB payloads (`SpellMechanics`, `StatusEffect.modifiers`) are deserialized strictly into typed Java DTOs/domain value objects (never raw executable scripts or arbitrary polymorphic `@class` Jackson deserialization), preventing deserialization gadget attacks and malformed data injection.
- Dynamic JPQL/SQL filters (e.g., `archetypeId` on `/api/reference/spells`) use parameterized queries only.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `RulesEngine` calculates single-class, multiclass standard slots, and Warlock Pact slots across levels 1–20 | Unit | Exact SRD 2014 & 2024 slot counts and Pact slot level returned |
| TP-02 | Cantrip scaling (levels 1, 5, 11, 17) & leveled upcast damage/healing dice computation | Unit | Correct scaled dice formula computed |
| TP-03 | Add, prepare/unprepare Wizard spellbook vs Oath `ALWAYS_PREPARED` vs `INNATE` feat spell & cast with slot consumption | Integration | `character_spells` and `character_spell_slots` updated in PostgreSQL |
| TP-04 | Short Rest vs Long Rest slot & innate cast recovery | Integration | Short Rest restores Pact + `SHORT_REST` innate casts only; Long Rest restores all |
| TP-05 | Apply `StatusEffect` (`blocksActions`, `breaksConcentration`, `remainingRounds`) + turn tick expiration | Integration | Concentration cleared, `combatState` updated, effect removed when rounds reach 0 |
| TP-06 | Homebrew Spell & Status Effect creation/edit roundtrip (`POST`/`PUT /api/reference/spells` & `/status-effects`) | Integration (MockMvc) | `SpellMechanics` JSONB and `spell_status_effects` persisted and returned accurately |
| TP-07 | Frontend `MagiasTab`, `ActiveStatusEffectsBar`, `CastSpellModal`, and `CreateHomebrewDialog` workflows | Unit (Vitest + RTL) | Slot pips, filters, upcast roll calculation, and form hydration behave correctly |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Casting leveled spell with 0 remaining slots (standard & pact) and no ritual/override | Unit / Integration | Throws `SpellSlotExhaustedException` -> HTTP 409 ProblemDetail |
| TE-02 | Casting spell while afflicted by `StatusEffect` with `blocksActions = true` without override | Unit / Integration | Throws `ActionBlockedByStatusEffectException` -> HTTP 409 ProblemDetail |
| TE-03 | Preparing spells beyond computed class limit | Integration | Succeeds with warning metadata (`isOverPreparedLimit = true`) without hard block |
| TE-04 | Casting a second Concentration spell while already concentrating on another | Integration | Previous `concentratingSpellId` is replaced cleanly |
| TE-05 | Unauthorized user attempting to modify another user's character spells/slots/status effects or SRD reference data | Integration (MockMvc) | HTTP 403 / 404 |

### Test Commands
- **Backend tests:** `mvn clean test` (in `player-character-service`)
- **Backend coverage check:** `mvn clean verify` (JaCoCo >= 80% on `domain` + `application`)
- **Frontend tests:** `npm test` (in `dungeoneer-frontend`)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| SRD 2014/2024 spell-class mapping & mechanics backfill volume (~300+ spells) | High | Med | Seed `spell_classes` and core damage/healing/status spells via deterministic JSON/SQL migration scripts derived from existing `spells_srd_*.json` |
| Multiclass + Pact Magic slot edge cases (2014 vs 2024 ruleset differences) | Med | Med | Encapsulate slot progression in `Srd2014RulesEngine` and `Srd2024RulesEngine` with thorough table-driven unit tests |
| Breaking existing Homebrew Spell clients due to `mechanicalProperties` `String` -> `SpellMechanics` change | Low | Med | Keep frontend `lib/api/homebrew.ts` and backend `CreateHomebrewSpellRequest` synchronized in the same change and verify with integration tests |

## Specification Changes & Delta Stubs

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Add `StatusEffect` entity & combat flags, `SpellMechanics` (Damage/Healing/Cantrip/Upcast scaling), `SpellStatusEffect`, `SpellcastingType.THIRD`, `SpellPreparationType` + `CharacterSpell` (`sourceType`, `castingMode`, `freeCasts`), `CharacterSpellSlot` (Standard + Pact Magic), `CharacterStatusEffect`, `concentratingSpellId`, `combatState`, and new REST endpoints.

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Add tables `status_effects`, `spell_status_effects`, `spell_classes`, `character_spells`, `character_spell_slots`, `character_status_effects`, and `characters.concentrating_spell_id`.

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Replace `Magias` placeholder with full Grimoire UI, add `ActiveStatusEffectsBar` on Character Sheet, expose `'SPELL'` actions in `ActionsTab`, and expand `CreateHomebrewDialog` for Spell Healing/Status/Scaling/Classes and Status Effect creation.

## References

- [player-character-domain.md](../../../specs/player-character-domain.md)
- [player-character-data-model.md](../../../specs/player-character-data-model.md)
- [frontend-web-app.md](../../../specs/frontend-web-app.md)
- [campaign-domain.md](../../../specs/campaign-domain.md)
