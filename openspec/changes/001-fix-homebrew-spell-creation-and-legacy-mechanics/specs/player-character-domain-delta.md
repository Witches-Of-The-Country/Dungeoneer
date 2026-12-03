# Delta Spec: `player-character-domain`

> **Change ID:** `001-fix-homebrew-spell-creation-and-legacy-mechanics`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

### Typed `SpellMechanics` & `statusEffects` Contract on Spell Reference Endpoints
- `CreateHomebrewSpellRequest` (`POST /api/reference/spells`, `PUT /api/reference/spells/{id}`) accepts `mechanicalProperties` as a strongly typed `@Valid` JSON object (`SpellMechanics`: `attackType`, `saveAbility`, `saveEffect`, `damageRolls` with `diceCount`, `diceType`, `damageType`, `conditional`, `conditionNote`, `cantripScaling`, `upcastDicePerLevel`, `healingRolls`, `higherLevelsDescription`) and optional `statusEffects` (`statusEffectId`, `triggerType`, `saveAbility`, `durationRounds`, `repeatSaveEndOfTurn`).
- `HomebrewService` validates every referenced `statusEffectId` against accessible SRD/owner-owned `status_effects` and persists/replaces `spell_status_effects` atomically.
- `SpellDto` (`GET /api/reference/spells`) returns typed `SpellMechanics mechanicalProperties` and batch-hydrated `List<SpellStatusEffectDto> statusEffects` (no raw JSON `String`).
- `StatusEffectReferenceController` supports querying accessible SRD + caller-owned `HOMEBREW` status effects for homebrew spell pickers.
