# Delta Spec: `player-character-domain`

> **Change ID:** `add-grimoire-and-status-effects`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

### 1. `StatusEffect` Catalog & `CombatState` Groundwork
- Introduce `StatusEffect` domain aggregate (`id`, `ruleset`, `slug`, `nameEn`, `name`, `description`, `skipsTurn`, `blocksActions`, `blocksReactions`, `blocksMovement`, `breaksConcentration`, `modifiers` map/VO, `source`, `ownerId`).
- Introduce `CharacterStatusEffect` on `PlayerCharacter` (`id`, `statusEffectId`, `sourceSpellId`, `sourceName`, `remainingRounds`, `appliedAt`).
- Introduce `concentratingSpellId` on `PlayerCharacter` and computed `CombatState` (`canAct`, `canMove`, `canReact`, `shouldSkipTurn`, `concentratingSpellId`, `activeStatusEffects`) on `CharacterSheetResult`.
- Applying a `StatusEffect` with `breaksConcentration = true` automatically clears `concentratingSpellId`. Turn-ticking decrements `remainingRounds` and removes expired effects (`<= 0`).

### 2. Typed `SpellMechanics` & Relational Links
- Replace raw `String` `mechanicalProperties` on `Spell` and `CreateHomebrewSpellRequest` with strongly typed `SpellMechanics`:
  - `attackType` (`NONE` | `MELEE_SPELL` | `RANGED_SPELL`) and `saveAbility` / `saveEffect` (`HALF` | `NONE`).
  - Optional `damageRolls` (dice, damageType, conditional flag, cantrip character-level tier scaling at levels 5/11/17, and leveled `upcastPerLevel` scaling).
  - Optional `healingRolls` (dice, flat bonus, `addSpellcastingModifier`, and leveled `upcastPerLevel` scaling).
  - `higherLevelsDescription`.
- Link spells to `StatusEffect` via `spell_status_effects` (`triggerType`, `saveAbility`, `durationRounds`, `repeatSaveEndOfTurn`) and to `Archetype` via `spell_classes`.

### 3. Grimoire, Spellcasting Modes & Spell Slots (`RF-03`)
- Extend `SpellcastingType` with `THIRD` (supporting subclasses such as Eldritch Knight / Arcane Trickster via `Subclass` optional casting metadata).
- Model `CharacterSpell` with:
  - `sourceType`: `CLASS`, `SUBCLASS_OATH_DOMAIN`, `FEAT`, `LINEAGE`, `ITEM`, `CUSTOM`.
  - `castingMode`: `PREPARED`, `SPELLBOOK`, `KNOWN`, `ALWAYS_PREPARED`, `INNATE`.
  - Per-source `spellcastingAbility` and optional `freeCastsMax`, `freeCastsRemaining`, `resetOn` (`SHORT_REST` | `LONG_REST`).
- Model `CharacterSpellSlot` (`slotType`: `STANDARD` | `PACT`, `spellLevel`, `slotsMax`, `slotsUsed`, `isManualOverride`).
- Implement `RulesEngine` (`Srd2014RulesEngine` / `Srd2024RulesEngine`) calculations for single-class/multiclass Standard Slots, Warlock Pact Magic Slots, Spell Save DC, Spell Attack Bonus, and Prepared/Known spell limits (returning warning metadata without hard-blocking over-limit preparation).
- Integrate `RestService`: Short Rest restores Pact Magic slots and `SHORT_REST` innate casts; Long Rest restores all slots and `LONG_REST` innate casts.
- Add `SpellSlotExhaustedException` (409) and `ActionBlockedByStatusEffectException` (409).

### 4. New & Updated REST Endpoints
- `GET/POST/PUT /api/reference/status-effects`
- `GET /api/reference/spells` (with `archetypeId`/`classId` filter) & `POST/PUT /api/reference/spells` (typed `SpellMechanics`, `associatedClassIds`, `statusEffects`)
- `GET/POST /api/characters/{id}/spells`, `PATCH/DELETE /api/characters/{id}/spells/{entryId}`, `POST /api/characters/{id}/spells/{entryId}/cast`
- `PATCH /api/characters/{id}/spell-slots`
- `POST /api/characters/{id}/status-effects`, `DELETE /api/characters/{id}/status-effects/{entryId}`, `POST /api/characters/{id}/status-effects/tick`
- Extend `CharacterSheetResponse` with `spellcasting`, `spells`, `spellSlots`, `statusEffects`, `concentratingSpellId`, `combatState`, and `'SPELL'` actions.
