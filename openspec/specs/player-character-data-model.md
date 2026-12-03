---
id: "player-character-data-model"
title: "Player Character Data Model & Persistence — Living Specification"
version: "1.14.0"
status: "active"
owners:
  - "@jaca"
scope:
  paths:
    - "player-character-service/backend/src/main/resources/db/migration/**"
    - "player-character-service/backend/src/main/java/**/adapter/out/persistence/**"
resources:
  - "openspec/specs/player-character-domain.md"
---

# Player Character Data Model & Persistence — Living Specification

> This is the authoritative source of truth for the PostgreSQL `player_character` schema, Entity-Relationship model, table constraints, and Flyway migration conventions.
> Update this file only after merging a completed change from `openspec/changes/`.

---

## Context & Objectives

The `player-character-service` persists all character state and SRD/Homebrew reference data in the isolated `player_character` schema on PostgreSQL 15. Schema evolution is managed exclusively through numbered SQL Flyway migrations (`V1__...sql`, `V2__...sql`).

---

## Functional Requirements

- **[RF-01] Core Character Tables**: Persist character sheets (`characters`), 1-to-1 ability scores (`ability_scores`), multiclass progressions (`class_progressions`), known/prepared spells (`character_spells`), inventory (`character_items`), granted feats (`character_feats`), and active conditions (`character_conditions`).
- **[RF-02] Reference & Homebrew Data Tables**: Persist classes (`archetypes`), specializations (`subclasses`), spells (`spells`, `spell_classes`), feats (`feats`), lineages (`lineages`, `lineage_feats`), backgrounds (`backgrounds`), and equipment (`items`) with `ruleset` (`SRD_2014`, `SRD_2024`) and `source` (`SRD`, `HOMEBREW`) discriminators.

---

## Non-Functional Requirements

- **[RNF-01] Primary Keys & Timestamps**: All entity primary keys use `UUID` (`DEFAULT gen_random_uuid()`), and audit timestamps use `TIMESTAMPTZ` (UTC).
- **[RNF-02] Database Integrity Constraints**: Domain invariants (level ranges `1-20`, ability score ranges `1-30`, spell levels `0-9`, valid `ruleset` values, and unique `character_id + archetype_id` progressions) must be enforced at the database level via `CHECK`, `UNIQUE`, and `FOREIGN KEY` constraints.

---

## Entity-Relationship Diagram (`player_character` Schema)

```mermaid
erDiagram
    characters ||--|| ability_scores : "has"
    characters ||--o{ class_progressions : "has"
    characters }o--|| lineages : "belongs to"
    characters }o--|| backgrounds : "has"
    characters ||--o{ character_spells : "knows"
    characters ||--o{ character_items : "owns"
    characters ||--o{ character_feats : "has"
    characters ||--o{ character_conditions : "suffers"
    characters ||--o{ character_notes : "has"

    hp_rolls }o--|| archetypes : "references"

    class_progressions }o--|| archetypes : "is a"
    class_progressions }o--o| subclasses : "specializes in"

    archetypes ||--|{ subclasses : "has"
    archetypes }o--o{ spell_classes : "can learn"

    character_spells }o--|| spells : "references"
    spell_classes }o--|| spells : "references"

    character_items }o--|| items : "references"
    character_feats }o--|| feats : "references"

    lineages ||--o{ lineage_feats : "grants"
    lineage_feats }o--|| feats : "references"

    characters {
        uuid id PK
        varchar name
        int level
        int hit_points_current
        int hit_points_max
        int hit_points_temp
        int exhaustion
        int armor_class
        int initiative_bonus
        int speed
        int proficiency_bonus
        varchar ruleset
        varchar ability_score_method
        varchar hp_calculation_method
        boolean has_pending_level_choices
        boolean allow_ability_reroll
        text notes
        varchar[] skill_proficiencies
        uuid lineage_id FK
        uuid background_id FK
        uuid user_id FK "NOT NULL"
        timestamptz created_at
        timestamptz updated_at
    }

    ability_rolls {
        uuid id PK
        uuid user_id "indexed"
        int[] rolled_scores
        jsonb dice_breakdown
        boolean used
        timestamptz created_at
    }

    hp_rolls {
        uuid id PK
        uuid user_id "indexed"
        uuid archetype_id FK
        int target_level
        int[] rolled_hp_per_level
        boolean used
        timestamptz created_at
    }

    ability_scores {
        uuid id PK
        uuid character_id FK "unique"
        int strength
        int dexterity
        int constitution
        int intelligence
        int wisdom
        int charisma
    }

    class_progressions {
        uuid id PK
        uuid character_id FK
        uuid archetype_id FK
        uuid subclass_id FK "nullable"
        int class_level
        int hit_dice_spent
    }

    archetypes {
        uuid id PK
        varchar name "unique"
        varchar hit_dice
        varchar primary_ability
        varchar[] saving_throw_proficiencies
        varchar[] armor_proficiencies
        varchar[] weapon_proficiencies
        varchar spellcasting_type
        varchar spellcasting_ability "nullable"
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    subclasses {
        uuid id PK
        varchar name
        text description
        uuid archetype_id FK
        int subclass_level
        varchar spellcasting_type "nullable"
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    spells {
        uuid id PK
        varchar name
        int level
        varchar school
        varchar casting_time
        varchar range
        varchar duration
        varchar[] components
        text material_description "nullable"
        text description
        text higher_levels "nullable"
        boolean is_ritual
        boolean is_concentration
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    spell_classes {
        uuid spell_id FK
        uuid archetype_id FK
    }

    feats {
        uuid id PK
        varchar name
        text description
        text prerequisite "nullable"
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    lineages {
        uuid id PK
        varchar name
        text description
        int speed
        varchar size
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    lineage_feats {
        uuid lineage_id FK
        uuid feat_id FK
    }

    backgrounds {
        uuid id PK
        varchar name
        text description
        varchar[] skill_proficiencies
        varchar[] tool_proficiencies
        varchar[] languages
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    items {
        uuid id PK
        varchar name
        text description
        decimal weight
        varchar item_type
        varchar rarity
        boolean requires_attunement
        varchar ruleset
        varchar source
        uuid owner_id "nullable"
    }

    character_spells {
        uuid character_id FK
        uuid spell_id FK
        boolean is_prepared
    }

    character_items {
        uuid id PK
        uuid character_id FK
        uuid item_id FK
        int quantity
        boolean is_equipped
        boolean is_attuned
        varchar equipped_slot
    }

    character_feats {
        uuid character_id FK
        uuid feat_id FK
        varchar source
    }

    character_conditions {
        uuid character_id FK
        varchar condition_name
        boolean is_active
    }

    character_notes {
        uuid id PK
        uuid character_id FK
        varchar title
        text body
        timestamptz created_at
        timestamptz updated_at
    }
```

---

## Table Specifications

### Core Tables

#### `characters`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | PK, DEFAULT gen_random_uuid() | |
| `name` | `VARCHAR(100)` | NOT NULL | |
| `level` | `INT` | NOT NULL, DEFAULT 1, CHECK (1-20) | Total character level |
| `hit_points_current` | `INT` | NOT NULL | |
| `hit_points_max` | `INT` | NOT NULL | |
| `hit_points_temp` | `INT` | NOT NULL, DEFAULT 0 | |
| `exhaustion` | `INT` | NOT NULL, DEFAULT 0, CHECK (exhaustion >= 0 AND exhaustion <= 6) | D&D exhaustion level (0-6) |
| `armor_class` | `INT` | NOT NULL, DEFAULT 10 | |
| `initiative_bonus` | `INT` | NOT NULL, DEFAULT 0 | |
| `speed` | `INT` | NOT NULL, DEFAULT 30 | In feet |
| `proficiency_bonus` | `INT` | NOT NULL, DEFAULT 2 | |
| `ruleset` | `VARCHAR(10)` | NOT NULL, CHECK IN ('SRD_2014', 'SRD_2024') | |
| `ability_score_method` | `VARCHAR(20)` | NOT NULL | STANDARD_ARRAY, POINT_BUY, ROLLED |
| `hp_calculation_method` | `VARCHAR(15)` | NOT NULL, DEFAULT 'MAX' | MAX, AVERAGE, ROLLED |
| `has_pending_level_choices` | `BOOLEAN` | NOT NULL, DEFAULT FALSE | Flag set when created at level > 1, deferred until interactive level-up wizards |
| `allow_ability_reroll` | `BOOLEAN` | NOT NULL, DEFAULT FALSE | Governs ability score reroll permissions when character is bound to a campaign |
| `notes` | `TEXT` | NOT NULL, DEFAULT '' | Player notes and campaign annotations |
| `skill_proficiencies` | `VARCHAR[]` | NOT NULL, DEFAULT '{}' | Combined class and background skill proficiencies |
| `lineage_id` | `UUID` | FK → lineages.id, NOT NULL | |
| `background_id` | `UUID` | FK → backgrounds.id, NOT NULL | |
| `user_id` | `UUID` | NOT NULL | Logical reference to auth-service users.id (enforced for tenant isolation) |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | |

**Indexes**:
- `CREATE INDEX IF NOT EXISTS idx_characters_user_id ON player_character.characters(user_id);`

#### `ability_scores`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `character_id` | `UUID` | FK → characters.id, UNIQUE, NOT NULL |
| `strength` | `INT` | NOT NULL, CHECK (1-30) |
| `dexterity` | `INT` | NOT NULL, CHECK (1-30) |
| `constitution` | `INT` | NOT NULL, CHECK (1-30) |
| `intelligence` | `INT` | NOT NULL, CHECK (1-30) |
| `wisdom` | `INT` | NOT NULL, CHECK (1-30) |
| `charisma` | `INT` | NOT NULL, CHECK (1-30) |

#### `class_progressions`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `character_id` | `UUID` | FK → characters.id, NOT NULL |
| `archetype_id` | `UUID` | FK → archetypes.id, NOT NULL |
| `subclass_id` | `UUID` | FK → subclasses.id, NULLABLE |
| `class_level` | `INT` | NOT NULL, CHECK (1-20) |
| `hit_dice_spent` | `INT` | NOT NULL, DEFAULT 0, CHECK (hit_dice_spent >= 0) |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() |
| UNIQUE | | (`character_id`, `archetype_id`) |

**Indexes**:
- `CREATE INDEX IF NOT EXISTS idx_class_progressions_character_id ON player_character.class_progressions(character_id);`

#### `ability_rolls`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK, DEFAULT gen_random_uuid() | |
| `user_id` | `UUID` | NOT NULL | Authenticated user ID |
| `rolled_scores` | `INT[]` | NOT NULL | 6 rolled ability scores (4d6 drop lowest) |
| `dice_breakdown` | `JSONB` | NOT NULL, DEFAULT '[]' | Detailed 4d6 roll history and dropped dice per score |
| `used` | `BOOLEAN` | NOT NULL, DEFAULT FALSE | Whether roll token has been consumed by character creation |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Audit timestamp |

**Indexes**:
- `CREATE UNIQUE INDEX IF NOT EXISTS idx_unused_ability_roll ON player_character.ability_rolls(user_id) WHERE used = FALSE;` (Single-chance guarantee preventing reroll farming)

#### `hp_rolls`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK, DEFAULT gen_random_uuid() | |
| `user_id` | `UUID` | NOT NULL | Authenticated user ID |
| `archetype_id` | `UUID` | FK → archetypes.id, NOT NULL | Class archetype associated with the Hit Die |
| `target_level` | `INT` | NOT NULL, CHECK (target_level >= 2 AND target_level <= 20) | Character level rolled for |
| `rolled_hp_per_level` | `INT[]` | NOT NULL | Array of rolled hit point increases (levels 2..N) |
| `used` | `BOOLEAN` | NOT NULL, DEFAULT FALSE | Whether roll token has been consumed |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Audit timestamp |

**Indexes**:
- `CREATE UNIQUE INDEX IF NOT EXISTS idx_unused_hp_roll ON player_character.hp_rolls(user_id, archetype_id, target_level) WHERE used = FALSE;` (Single-chance guarantee per user, class, and target level)

#### `character_spells`

| Column | Type | Constraints |
|--------|------|-------------|
| `character_id` | `UUID` | FK → characters.id |
| `spell_id` | `UUID` | FK → spells.id |
| `is_prepared` | `BOOLEAN` | NOT NULL, DEFAULT false |
| PK | | (`character_id`, `spell_id`) |

#### `character_items`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `character_id` | `UUID` | FK → characters.id, NOT NULL |
| `item_id` | `UUID` | FK → items.id, NOT NULL |
| `quantity` | `INT` | NOT NULL, DEFAULT 1 |
| `is_equipped` | `BOOLEAN` | NOT NULL, DEFAULT false |
| `is_attuned` | `BOOLEAN` | NOT NULL, DEFAULT false |

#### `character_feats`

| Column | Type | Constraints |
|--------|------|-------------|
| `character_id` | `UUID` | FK → characters.id |
| `feat_id` | `UUID` | FK → feats.id |
| `source` | `VARCHAR(20)` | NOT NULL (CLASS, LINEAGE, BACKGROUND, ITEM, LEVEL_UP) |
| PK | | (`character_id`, `feat_id`) |

#### `character_conditions`

| Column | Type | Constraints |
|--------|------|-------------|
| `character_id` | `UUID` | FK → characters.id |
| `condition_name` | `VARCHAR(50)` | NOT NULL |
| `is_active` | `BOOLEAN` | NOT NULL, DEFAULT true |
| PK | | (`character_id`, `condition_name`) |

#### `character_notes`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK, DEFAULT gen_random_uuid() | |
| `character_id` | `UUID` | FK → characters.id ON DELETE CASCADE, NOT NULL | Associated character |
| `title` | `VARCHAR(255)` | NOT NULL | Note heading/title |
| `body` | `TEXT` | NOT NULL | Freeform Markdown note body |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Audit creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Audit update timestamp |

**Indexes**:
- `CREATE INDEX IF NOT EXISTS idx_character_notes_character_id ON player_character.character_notes(character_id);`

---

### Reference Data Tables

#### `archetypes` (Classes)

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(50)` | NOT NULL |
| `hit_dice` | `VARCHAR(3)` | NOT NULL (D6, D8, D10, D12) |
| `primary_ability` | `VARCHAR(15)` | NOT NULL |
| `saving_throw_proficiencies` | `VARCHAR[]` | NOT NULL |
| `armor_proficiencies` | `VARCHAR[]` | |
| `weapon_proficiencies` | `VARCHAR[]` | |
| `spellcasting_type` | `VARCHAR(15)` | FULL, HALF, THIRD, PACT, NONE |
| `spellcasting_ability` | `VARCHAR(15)` | NULLABLE |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE (for homebrew) |
| UNIQUE | | (`name`, `ruleset`, `source`) |

#### `subclasses`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(100)` | NOT NULL |
| `description` | `TEXT` | |
| `archetype_id` | `UUID` | FK → archetypes.id, NOT NULL |
| `subclass_level` | `INT` | NOT NULL (level when subclass is chosen) |
| `spellcasting_type` | `VARCHAR(15)` | NULLABLE (overrides archetype if set) |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE |

#### `spells`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(100)` | NOT NULL |
| `level` | `INT` | NOT NULL, CHECK (0-9) |
| `school` | `VARCHAR(20)` | NOT NULL |
| `casting_time` | `VARCHAR(50)` | NOT NULL |
| `range` | `VARCHAR(50)` | NOT NULL |
| `duration` | `VARCHAR(50)` | NOT NULL |
| `components` | `VARCHAR[]` | NOT NULL (V, S, M) |
| `material_description` | `TEXT` | NULLABLE |
| `description` | `TEXT` | NOT NULL |
| `higher_levels` | `TEXT` | NULLABLE |
| `is_ritual` | `BOOLEAN` | NOT NULL, DEFAULT false |
| `is_concentration` | `BOOLEAN` | NOT NULL, DEFAULT false |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE |

#### `spell_classes`

| Column | Type | Constraints |
|--------|------|-------------|
| `spell_id` | `UUID` | FK → spells.id |
| `archetype_id` | `UUID` | FK → archetypes.id |
| PK | | (`spell_id`, `archetype_id`) |

#### `feats`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(100)` | NOT NULL |
| `description` | `TEXT` | NOT NULL |
| `prerequisite` | `TEXT` | NULLABLE |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE |
| `mechanical_effects` | `JSONB` | NULLABLE — Structured capabilities, ability bonuses, `spellChoice`, `abilityBonusChoice`, and charge configuration (`maxChargesType`, `chargeAbility`, `fixedMaxCharges`, `shortRestRecoveryType`, `shortRestRecoveryFixed`, `longRestRecoveryType`, `longRestRecoveryFixed`) |

#### `lineages`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(50)` | NOT NULL |
| `description` | `TEXT` | |
| `speed` | `INT` | NOT NULL, DEFAULT 30 |
| `size` | `VARCHAR(10)` | NOT NULL |
| `ability_bonuses` | `JSONB` | NOT NULL, DEFAULT '{}' (SRD_2014 fixed ASI; empty in SRD_2024) |
| `traits_summary` | `TEXT[]` | NULLABLE (racial/lineage traits) |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE |
| UNIQUE | | (`name`, `ruleset`, `source`) |

#### `lineage_feats`

| Column | Type | Constraints |
|--------|------|-------------|
| `lineage_id` | `UUID` | FK → lineages.id |
| `feat_id` | `UUID` | FK → feats.id |
| PK | | (`lineage_id`, `feat_id`) |

#### `backgrounds`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(50)` | NOT NULL |
| `description` | `TEXT` | |
| `skill_proficiencies` | `VARCHAR[]` | NOT NULL |
| `tool_proficiencies` | `VARCHAR[]` | |
| `languages` | `VARCHAR[]` | |
| `allowed_ability_bonuses` | `VARCHAR[]` | NOT NULL, DEFAULT '{}' (SRD_2024 3 allowed ASI abilities) |
| `origin_feat_name` | `VARCHAR(100)` | NULLABLE (SRD_2024 Origin Feat name) |
| `origin_feat_description` | `TEXT` | NULLABLE (SRD_2024 Origin Feat description) |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE |
| UNIQUE | | (`name`, `ruleset`, `source`) |

#### `items`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | `UUID` | PK |
| `name` | `VARCHAR(100)` | NOT NULL |
| `name_en` | `VARCHAR(100)` | NULLABLE |
| `slug` | `VARCHAR(120)` | NOT NULL |
| `description` | `TEXT` | |
| `cost` | `VARCHAR(20)` | NULLABLE |
| `weight` | `VARCHAR(20)` | NOT NULL, DEFAULT '—' |
| `item_category` | `VARCHAR(30)` | NOT NULL (WEAPON, ARMOR, POTION, WONDROUS, RING, SCROLL, WAND, ROD, STAFF, EQUIPMENT) |
| `item_type` | `VARCHAR(50)` | NOT NULL (Poção, Item Maravilhoso, Arma, etc.) |
| `rarity` | `VARCHAR(20)` | COMMON, UNCOMMON, RARE, VERY_RARE, LEGENDARY, ARTIFACT |
| `attunement` | `BOOLEAN` | NOT NULL, DEFAULT false |
| `mechanical_properties` | `JSONB` | NULLABLE |
| `ruleset` | `VARCHAR(10)` | NOT NULL |
| `source` | `VARCHAR(10)` | NOT NULL, DEFAULT 'SRD' |
| `owner_id` | `UUID` | NULLABLE |
| UNIQUE | | (`ruleset`, `slug`) |

---

## Flyway Migration History

| Version | Script | Description |
|---------|--------|-------------|
| V1 | `V1__init_player_character_schema.sql` | Initial core character and reference data tables |
| V2 | `V2__seed_srd_2014_reference_data.sql` | Seed SRD 2014 reference data (classes, lineages, backgrounds, spells, feats) |
| V3 | `V3__align_reference_data_schema_and_seed_2024.sql` | Align reference data schemas, add unique constraints, JSONB ASI, and seed SRD 2024 |
| V4 | `V4__add_character_crud_and_roll_tables.sql` | Add character CRUD fields, class progressions, ability rolls, and hp rolls with single-chance indexes |
| V5 | `V5__add_character_notes_table.sql` | Add persistent character notes table with cascade deletion |
| V6 | `V6__add_skill_proficiencies_to_characters.sql` | Add skill_proficiencies VARCHAR[] column to characters |
| V24 | `V24__normalize_srd_item_categories_and_seed_catalog.sql` | Normalize item categories from MAGIC to canonical categories (POTION, WONDROUS, RING, SCROLL, etc.) and seed iconic SRD catalog items |
| V25 | `V25__seed_complete_srd_classes_and_subclasses_progression_feats.sql` | Complete 1-20 class progression features and subclass archetypes for all SRD classes |
| V26 | `V26__seed_complete_srd_general_and_origin_feats.sql` | Complete catalog of SRD 2014 & SRD 2024 General Feats, Origin Feats with `spellChoice`, and prerequisite metadata |
| V27 | `V27__add_exhaustion_and_hit_dice_tracking.sql` | Add `exhaustion` (0-6) to `characters` and `hit_dice_spent` (>=0) to `class_progressions` |
| V28 | `V28__adapt_legacy_feat_charges_and_recovery.sql` | Backfill legacy feat `mechanical_effects` recovery metadata and null `current_charges`/`max_charges` in `character_feats` |
| V29 | `V29__fix_legacy_items_and_feats_mechanics.sql` | Populate ArmorMechanics for 6 missing armors, seed WondrousMechanics on SRD magic items, and normalize feat mechanical_effects JSONB keys |
| V30 | `V30__add_equipment_slots_and_custom_actions.sql` | Add `equipped_slot` (VARCHAR 30) to `character_items`, migrate legacy equipped items to canonical slots with duplicate armor resolution, and create `character_custom_actions` table |
| V31 | `V31__add_trinket_equipment_slot.sql` | Migrate equipped belts, sashes, talismans, charms, and trinkets to TRINKET slot |
| V32 | `V32__align_origin_feats_and_reroll_permissions.sql` | Align origin feats with canonical feat names, enforce feat_type = 'ORIGIN' on SRD 2024 feats, and add allow_ability_reroll to characters |
| V33 | `V33__add_grimoire_and_status_effects.sql` | Add `status_effects`, `spell_status_effects`, `spell_classes`, expanded `character_spells`, `character_spell_slots`, `character_status_effects`, `characters.concentrating_spell_id`, and `subclasses` spellcasting columns (`spellcasting_type`, `spellcasting_ability`, `spell_preparation_type`) |
| V34 | `V34__backfill_legacy_spell_mechanics_and_status_effects.sql` | Normalize legacy numeric `diceType` JSON entries, backfill `spells.mechanical_properties` for seeded SRD 2014 & 2024 spells (matching `*-2014`/`*-2024`, unsuffixed slugs, and `LOWER(name_en)`), and backfill `spell_status_effects` idempotently |
| V35 | `V35__add_spell_status_target_and_thp.sql` | Add `target_type` (`VARCHAR(20) NOT NULL DEFAULT 'TARGET'`) to `player_character.spell_status_effects` for distinguishing `TARGET` vs `SELF` status attachments |
| V36 | `V36__backfill_character_spell_slots.sql` | Remove invalid non-overridden `character_spell_slots` rows (`slots_max = 0` or `PACT` on non-Warlock characters) and clamp `slots_used <= slots_max`; `SubclassJpaEntity` maps V33 spellcasting columns |
| V37 | `V37__backfill_spell_damage_options_and_thp.sql` | Populate `damageTypeOptions` on *Chromatic Orb* and `tempHpRolls` on *False Life* and *Heroism* |

---

## Out of Scope

- `campaign` database schema (governed by `openspec/specs/campaign-domain.md`).

---

## Revision History

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| 1.14.0 | 2026-12-03 | @jaca | Documented Flyway migrations V36 (spell slot cleanup/clamping) & V37 (Chromatic Orb `damageTypeOptions` & False Life/Heroism `tempHpRolls`) and `SubclassJpaEntity` V33 column mapping (`002-fix-grimoire-spell-slots-and-detail-modal`) |
| 1.13.0 | 2026-12-03 | @jaca | Documented V34 legacy SRD spell mechanics & status effects backfill and V35 `spell_status_effects.target_type` (`001-fix-homebrew-spell-creation-and-legacy-mechanics`) |
| 1.12.0 | 2026-12-03 | @jaca | Documented V28 legacy feat charge/recovery backfill and V33 Grimoire & Status Effects schema (`fix-feat-charges-wizard-reference-endpoints`, `add-grimoire-and-status-effects`) |
| 1.11.0 | 2026-11-05 | @jaca | Documented Flyway migration V32 (align origin feat names, feat_type = 'ORIGIN', and allow_ability_reroll on characters) (`004-fix-character-creation-and-reroll-rules`) |
| 1.10.0 | 2026-11-05 | @jaca | Documented Flyway migration V31 (TRINKET slot legacy data migration for belts and charms) (`007-add-trinket-equipment-slot`) |
| 1.9.0 | 2026-11-05 | @jaca | Documented Flyway migration V30 (equipped_slot on character_items, legacy slot migration & duplicate armor resolution, character_custom_actions table) (`003-fix-equipment-slots-and-combat-sheet`) |
| 1.8.0 | 2026-11-05 | @jaca | Documented Flyway migration V29 (ArmorMechanics fix, WondrousMechanics seeding, feat mechanical_effects normalization, character_feats charge backfill) (`002-fix-legacy-items-and-feats-mechanics`) |
| 1.7.0 | 2026-11-03 | @jaca | Added `exhaustion` tracking to `characters` and `hit_dice_spent` tracking to `class_progressions` (V27 migration) (`add-long-short-rest`) |
| 1.6.0 | 2026-11-03 | @jaca | Documented `feats.mechanical_effects` JSONB structure for feat charge and rest recovery configurations (`add-homebrew-feat-charges`) |
| 1.5.0 | 2026-11-03 | @jaca | Seeded complete SRD 2014 and SRD 2024 General Feats, Origin Feats, structured `spellChoice` metadata, and dynamic prerequisite rules (`009-seed-complete-srd-general-and-origin-feats`) |
| 1.4.0 | 2026-11-02 | @jaca | Normalized item categories to canonical taxonomy, seeded iconic SRD items, and aligned query filtering (`008-srd-item-catalog-seed-and-category-normalization`) |
| 1.3.0 | 2026-10-31 | @jaca | Added character_notes table (V5), skill_proficiencies column (V6), and updated hp_rolls for multiclass support (`refactor-wizard-hp-srd-and-session`) |
| 1.2.0 | 2026-10-30 | @jaca | Added character CRUD metadata, notes, single-chance ability_rolls and hp_rolls, and class_progressions (character-crud-backend) |
| 1.1.0 | 2026-10-30 | @jaca | Aligned schema to player_character, added V2/V3 reference tables with dual ruleset unique constraints, ASI JSONB/arrays, and origin feat metadata (reference-data-backend) |
| 1.0.0 | 2026-10-29 | @jaca | Migrated from `docs/spec/res/data-models.md` and `docs/spec/res/er-diagram.md` |
