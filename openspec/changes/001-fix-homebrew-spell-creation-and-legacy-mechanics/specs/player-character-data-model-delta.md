# Delta Spec: `player-character-data-model`

> **Change ID:** `001-fix-homebrew-spell-creation-and-legacy-mechanics`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates

### Flyway Migration (`V34__backfill_legacy_spell_mechanics_and_status_effects.sql`)
- Backfills `player_character.spells.mechanical_properties` JSONB for all seeded SRD 2014 and SRD 2024 spells matching both ruleset-suffixed (`*-2014`, `*-2024`), unsuffixed slugs, and `LOWER(name_en)` (respecting 2014 vs 2024 dice differences such as *Cure Wounds* and *Healing Word*).
- Backfills `player_character.spell_status_effects` for seeded condition-applying SRD spells with idempotent `ON CONFLICT (spell_id, status_effect_id) DO NOTHING`.
- Normalizes any legacy `spells.mechanical_properties` entries containing numeric `diceType` values into canonical string dice identifiers (`"D4"`..`"D12"`).
