# Delta Spec: `player-character-domain`

> **Change ID:** `002-fix-grimoire-spell-slots-and-detail-modal`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

### Class-Driven Spell Slot Synchronization, Manual Overrides & Rest Recovery
- `SpellSlotSyncService` computes expected `STANDARD` (`FULL`, `HALF`, `THIRD`) and `PACT` (Warlock) spell slots via `RulesEngine` on character creation, level-up, subclass selection (including `THIRD` subclasses), and lazy legacy sheet load, strictly preserving rows marked `is_manual_override = true`.
- `GrimoireController` exposes `GET /api/characters/{id}/spell-slots`, `PATCH /api/characters/{id}/spell-slots` (clamping `slotsUsed <= slotsMax` and marking manual `slotsMax` changes as `isManualOverride = true`), and `POST /api/characters/{id}/spell-slots/reset` to revert to class defaults.
- `CharacterSheetResponse` hydrates `spellSlots`, `combatState`, and per-class `spellcastingType` / `spellcastingAbility` / `spellPreparationType`; `CharacterSpellDto` includes `ruleset`, `source`, `mechanicalProperties`, and `statusEffects`.
- `RestService.takeRest` restores `PACT` slots and `SHORT_REST` innate casts on Short Rest, and all `STANDARD`/`PACT` slots plus `SHORT_REST`/`LONG_REST` innate casts on Long Rest.
- `GrimoireService.castSpell` automatically applies any `spell_status_effects` with `target_type = 'SELF'` to `character_status_effects` upon casting.
