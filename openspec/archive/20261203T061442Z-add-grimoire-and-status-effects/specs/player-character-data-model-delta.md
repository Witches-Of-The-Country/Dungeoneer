# Delta Spec: `player-character-data-model`

> **Change ID:** `add-grimoire-and-status-effects`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates

### Flyway Migration (`V33__add_grimoire_and_status_effects.sql`)
- **`status_effects`**: `id UUID PK`, `ruleset VARCHAR`, `slug VARCHAR`, `name_en VARCHAR`, `name VARCHAR`, `description TEXT`, `skips_turn BOOLEAN`, `blocks_actions BOOLEAN`, `blocks_reactions BOOLEAN`, `blocks_movement BOOLEAN`, `breaks_concentration BOOLEAN`, `modifiers JSONB`, `source VARCHAR`, `owner_id UUID`. Seeded with standard SRD 5e/2024 conditions.
- **`spell_status_effects`**: `id UUID PK`, `spell_id UUID FK -> spells(id) ON DELETE CASCADE`, `status_effect_id UUID FK -> status_effects(id)`, `trigger_type VARCHAR`, `save_ability VARCHAR`, `duration_rounds INT`, `repeat_save_end_of_turn BOOLEAN`.
- **`spell_classes`**: `spell_id UUID FK -> spells(id) ON DELETE CASCADE`, `archetype_id UUID FK -> archetypes(id) ON DELETE CASCADE` (composite PK), seeded with SRD 2014/2024 class spell lists.
- **`character_spells`**: `id UUID PK`, `character_id UUID FK -> characters(id) ON DELETE CASCADE`, `spell_id UUID FK -> spells(id)`, `source_type VARCHAR`, `source_id UUID`, `casting_mode VARCHAR`, `spellcasting_ability VARCHAR`, `is_prepared BOOLEAN`, `free_casts_max INT`, `free_casts_remaining INT`, `reset_on VARCHAR`, `notes TEXT`.
- **`character_spell_slots`**: `id UUID PK`, `character_id UUID FK -> characters(id) ON DELETE CASCADE`, `slot_type VARCHAR`, `spell_level INT`, `slots_max INT`, `slots_used INT`, `is_manual_override BOOLEAN`.
- **`character_status_effects`**: `id UUID PK`, `character_id UUID FK -> characters(id) ON DELETE CASCADE`, `status_effect_id UUID FK -> status_effects(id)`, `source_spell_id UUID FK -> spells(id)`, `source_name VARCHAR`, `remaining_rounds INT`, `applied_at TIMESTAMPTZ`.
- **`characters`**: Add nullable `concentrating_spell_id UUID FK -> spells(id)`.
- **`subclasses`**: Add nullable `spellcasting_type VARCHAR`, `spellcasting_ability VARCHAR`, `spell_preparation_type VARCHAR` for third-caster subclasses.
- **Data Backfill**: Populate `archetypes.spell_preparation_type` / `spellcasting_type`, third-caster subclasses, `spell_classes`, and core SRD spell `mechanical_properties` JSONB + `spell_status_effects`.
