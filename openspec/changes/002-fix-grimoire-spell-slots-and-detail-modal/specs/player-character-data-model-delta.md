# Delta Spec: `player-character-data-model`

> **Change ID:** `002-fix-grimoire-spell-slots-and-detail-modal`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates

### Flyway Migration (`V36__backfill_character_spell_slots.sql`) & `SubclassJpaEntity` Mapping
- `V36__backfill_character_spell_slots.sql` removes invalid non-overridden `character_spell_slots` rows (`slots_max = 0` or `PACT` rows on non-Warlock characters) and clamps `slots_used <= slots_max`.
- `SubclassJpaEntity` maps the V33 columns `spellcasting_type`, `spellcasting_ability`, and `spell_preparation_type` so third-caster subclasses persist and hydrate their spellcasting progression.
