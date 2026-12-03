---
id: "player-character-domain"
title: "Player Character Domain & API — Living Specification"
version: "1.14.0"
status: "active"
owners:
  - "@jaca"
scope:
  paths:
    - "player-character-service/**"
resources:
  - "openspec/specs/player-character-data-model.md"
  - "openspec/specs/system-architecture.md"
---

# Player Character Domain & API — Living Specification

> This is the authoritative source of truth for the `player-character-service` domain model, object-oriented design patterns, use cases, SRD seed data scope, and REST API contracts.
> Update this file only after merging a completed change from `openspec/changes/`.

---

## Context & Objectives

The `player-character-service` encapsulates all D&D 5e (2014) and 2024 Revised rules governing player characters, ability scores, class progressions, spellcasting, feats, inventory, and dice resolution. Its core domain layer is pure Java 21 with zero framework dependencies, leveraging GoF and SOLID design patterns to handle complex RPG mechanics cleanly.

### Core Object-Oriented Design Decisions

1. **Composition over Inheritance (`Feat` Strategy)**: Rather than building a rigid class hierarchy for character capabilities, feats and traits are modeled via the `Feat` Strategy interface (`apply(PlayerCharacter pc)`). This enables dynamic injection of capabilities from lineages, classes, backgrounds, and magic items without subclass explosion.
2. **Builder Pattern for Complex Entities (`SpellBuilder`)**: `Spell` entities have many optional attributes (multiple damage dice, conditions, components). `SpellBuilder` standardizes instantiation without telescoping constructors.
3. **Interface Segregation Principle (`SpellcastingStrategy`)**: Spellcasting mechanics are extracted into `SpellcastingStrategy` with dedicated implementations (`FullCaster`, `HalfCaster`, `ThirdCaster`, `PactMagic`, `NonCaster`), keeping martial classes free of unused spellcasting state.
4. **Dependency Inversion Principle (`Target`)**: Spells act upon the `Target` abstraction (`SingleTarget`, `AreaTarget`) rather than concrete map/grid implementations.
5. **Single Responsibility & Value Objects (`Dice`)**: Physical dice are modeled as an immutable `Dice` Value Object (`roll(int quantity)`, `rollCritical(int quantity)`) isolating critical hit and random roll rules.
6. **DRY via `AbilityScores` Abstraction**: Ability scores (`Strength`, `Dexterity`, `Constitution`, `Intelligence`, `Wisdom`, `Charisma`) and modifier calculations (`floor((score - 10) / 2)`) are centralized in `AbilityScores` and composed across PCs and NPCs.
7. **Open/Closed Principle on `Item` Feat Injection**: Equipment and magic items can grant `List<Feat>` to a `PlayerCharacter` when equipped/attuned, extending character capabilities without modifying `PlayerCharacter`.
8. **Cohesive Roll Hierarchy (`DiceRoll` Strategy)**: Mechanical resolutions implement `DiceRoll` (`resolve(AbilityScores stats)`) through specialized classes: `DamageRoll`, `HealRoll`, and `CheckRoll` (unifying attack rolls, ability checks, and saving throws with advantage/disadvantage and proficiency).

---

## Functional Requirements

### Domain Use Cases

```mermaid
flowchart LR
    Player((Jogador))
    DM((Mestre))

    subgraph Dungeoneer [Casos de Uso - Dungeoneer]
        UC1([UC1: Criar/Editar Ficha de Personagem])
        UC2([UC2: Evoluir Personagem / Multiclasse])
        UC3([UC3: Gerenciar Magias e Spell Slots])
        UC4([UC4: Resolver Ações e Rolagens])
        UC5([UC5: Gerenciar Inventário e Itens])
        UC6([UC6: Criar e Gerenciar Campanhas])
        UC7([UC7: Criar e Gerenciar NPCs])
    end

    Player --> UC1
    Player --> UC2
    Player --> UC3
    Player --> UC4
    Player --> UC5

    DM --> UC4
    DM --> UC5
    DM --> UC6
    DM --> UC7
```

- **[RF-01] Create & Manage Character (`UC1`)**: Define base `AbilityScores` (via `STANDARD_ARRAY`, `POINT_BUY` 27-point budget, or server-validated `ROLLED` 4d6-drop-lowest), select `Lineage` and `Background` (applying Dual Ruleset ASI via `RulesEngine`), calculate initial level (1–20) HP (`MAX`, `AVERAGE`, `ROLLED` supporting multiclass dice calculations), select class and background `skillProficiencies`, and initialize single or multiclass `ClassProgression`s. Endpoints enforce strict tenant isolation scoped by `X-User-Id`.
  - *Implementation Status*: Implemented and verified (`POST /api/characters`, `GET /api/characters`, `GET /api/characters/{id}`, `PUT /api/characters/{id}`, `DELETE /api/characters/{id}`, `POST /api/characters/ability-rolls`, `POST /api/characters/hp-rolls`, `POST /api/characters/{id}/notes`, `PUT /api/characters/{id}/notes/{noteId}`, `DELETE /api/characters/{id}/notes/{noteId}`).
- **[RF-02] Level Up & Multiclass (`UC2`)**: Increment levels on an existing `ClassProgression` or add a new `ClassProgression` (validating multiclass ability score prerequisites), select a `Subclass` at the archetype's subclass threshold level, and recalculate proficiency bonus, HP, and `SpellcastingStrategy` slots.
- **[RF-03] Spell Management & Search (`UC3`)**: Query available spells filtered by class, level, school, and name; learn/prepare spells on a character; and track daily spell slot consumption and recovery.
- **[RF-04] Action & Dice Roll Resolution (`UC4`)**: Instantiate and resolve `CheckRoll` (attacks, skill checks, saving throws with advantage/disadvantage/proficiency), `DamageRoll`, and `HealRoll` based on the actor's `AbilityScores`.
- **[RF-05] Inventory & Item Management (`UC5`)**: Add/remove items, track carrying weight, enforce the 3-slot attunement limit, and dynamically apply/remove item-granted `Feat`s.
- **[RF-06] SRD Reference Data Seeding**: Pre-populate SRD reference data via Flyway migrations tagged with `source = 'SRD'` and `ruleset = 'SRD_2014'` or `'SRD_2024'`:

| Category | Count | Source Scope |
|----------|-------|--------------|
| Classes (`archetypes`) | 13 | All SRD base classes |
| Subclasses (`subclasses`) | 13 (1 per class) | SRD only (e.g., Champion, Life Domain) |
| Lineages (`lineages`) | 9 | Human, Elf, Dwarf, Halfling, Gnome, Half-Elf, Half-Orc, Tiefling, Dragonborn |
| Backgrounds (`backgrounds`) | 6 | Acolyte, Criminal, Folk Hero, Noble, Sage, Soldier |
| Spells (`spells`) | ~300 | SRD 5.1 / 5.2 spell list |
| Feats (`feats`) | ~40 | SRD feats |

- **[RF-07] Homebrew Content Extensions**: Allow DMs/users to create custom classes, spells, and feats tagged with `source = 'HOMEBREW'` and scoped by `owner_id`.

---

## Core Domain Class Diagram

```mermaid
classDiagram
    class PlayerCharacter {
        -String name
        -int level
        -int hitPoints
        -AbilityScores abilityScores
        -Set~ClassProgression~ progressions
        -List~Item~ inventory
        -Background background
        -Lineage lineage
        -List~Condition~ conditions
        -List~Feat~ activeFeats
    }

    class AbilityScores {
        <<interface>>
        +getScore(String ability) int
        +getModifier(String ability) int
    }

    class Dice {
        -int faces
        +roll(int quantity) int
        +rollCritical(int quantity) int
    }

    class DiceRoll {
        <<interface>>
        +resolve(AbilityScores stats) int
    }

    class DamageRoll {
        -DamageType damageType
        -int numberOfDice
        -Dice dice
        -boolean addModifier
        -String keyAttribute
    }

    class HealRoll {
        -HealType type
        -int numberOfDice
        -Dice dice
        -boolean addModifier
        -String keyAttribute
    }

    class CheckRoll {
        -boolean advantage
        -boolean disadvantage
        -boolean addProficiency
        -String keyAttribute
    }

    class DamageType {
        <<enumeration>>
        FIRE
        COLD
        LIGHTNING
        THUNDER
        FORCE
        PSYCHIC
        RADIANT
        NECROTIC
        SLASHING
        BLUDGEONING
        PIERCING
    }

    class HealType {
        <<enumeration>>
        HP
        THP
    }

    DiceRoll <|.. DamageRoll
    DiceRoll <|.. HealRoll
    DiceRoll <|.. CheckRoll
    DamageRoll --> DamageType
    HealRoll --> HealType
    DamageRoll --> Dice
    HealRoll --> Dice

    class ClassProgression {
        -Archetype archetype
        -Subclass subclass
        -int level
    }

    class Archetype {
        -String name
        -HitDiceEnum hitDice
        -List~Feat~ classFeats
        -List~Subclass~ availableSubclasses
        -List~Spell~ availableSpells
        -SpellcastingStrategy castingStrategy
    }

    class Subclass {
        -String name
        -String description
        -List~Feat~ subclassFeats
        -List~Spell~ availableSpells
        -SpellcastingStrategy castingStrategy
    }

    class HitDiceEnum {
        <<enumeration>>
        D6
        D8
        D10
        D12
    }

    class Feat {
        <<interface>>
        +getName() String
        +getDescription() String
        +apply(PlayerCharacter pc) void
    }

    class Item {
        <<interface>>
        +getName() String
        +getWeight() float
        +getGrantedFeats() List~Feat~
        +use(PlayerCharacter pc) void
    }

    class Spell {
        <<interface>>
        +getName() String
        +getLevel() int
        +getComponents() List~String~
        +getEffects() List~DiceRoll~
        +getConditionsCaused() List~Condition~
        +cast(PlayerCharacter caster, Target target) void
    }

    class Target {
        <<interface>>
        +applyEffect(Spell spell) void
    }

    class SingleTarget
    class AreaTarget

    class SpellBuilder {
        -String name
        -int level
        -List~String~ components
        -List~DiceRoll~ effects
        -List~Condition~ conditionsCaused
        +setName(String name) SpellBuilder
        +addEffect(DiceRoll roll) SpellBuilder
        +build() Spell
    }

    class SpellcastingStrategy {
        <<interface>>
        +getSpellSlots(int level) int
        +getSpellsKnown() List~Spell~
        +learnSpell(Spell spell) void
    }

    class FullCaster
    class HalfCaster
    class ThirdCaster
    class PactMagic
    class NonCaster

    class Lineage {
        -String name
        -List~Feat~ grantedFeats
    }

    class Background {
        -String name
        -List~Feat~ backgroundFeats
    }

    class Condition {
        -boolean isActive
    }

    SpellcastingStrategy <|.. FullCaster
    SpellcastingStrategy <|.. HalfCaster
    SpellcastingStrategy <|.. ThirdCaster
    SpellcastingStrategy <|.. PactMagic
    SpellcastingStrategy <|.. NonCaster
    
    Archetype "1" o-- "1" SpellcastingStrategy : uses
    Subclass "1" o-- "0..1" SpellcastingStrategy : uses

    FullCaster "1" o-- "*" Spell : spellsKnown
    HalfCaster "1" o-- "*" Spell : spellsKnown
    ThirdCaster "1" o-- "*" Spell : spellsKnown
    PactMagic "1" o-- "*" Spell : spellsKnown

    Archetype "1" o-- "*" Spell : availableSpells
    Subclass "1" o-- "*" Spell : availableSpells
    
    Target <|.. SingleTarget
    Target <|.. AreaTarget
    SpellBuilder ..> Spell : creates
    Spell ..> Target : affects
    Spell "1" *-- "*" DiceRoll : has

    PlayerCharacter "1" *-- "*" ClassProgression : progressions
    PlayerCharacter "1" o-- "1" AbilityScores : stats
    ClassProgression "1" --> "1" Archetype : archetype
    ClassProgression "1" --> "0..1" Subclass : subclass
    Archetype "1" *-- "*" Subclass : availableSubclasses
    Archetype ..> HitDiceEnum : uses

    PlayerCharacter "1" o-- "*" Item : inventory
    PlayerCharacter "1" o-- "1" Background : background
    PlayerCharacter "1" o-- "1" Lineage : lineage
    PlayerCharacter "1" o-- "*" Condition : conditions
    PlayerCharacter "1" o-- "*" Feat : activeFeats

    Item "1" o-- "*" Feat : grantedFeats
    Lineage "1" o-- "*" Feat : grantedFeats
    Background "1" o-- "*" Feat : backgroundFeats
    Archetype "1" o-- "*" Feat : classFeats
    Subclass "1" o-- "*" Feat : subclassFeats
```

---

## REST API Contracts (`player-character-service`)

All `/api/characters/**` endpoints require the `X-User-Id` header (`UUID`) and enforce strict user scoping (IDOR / BOLA protection returning `404 Not Found`).

### Character Management & Roll Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/characters/ability-rolls` | Generate or retrieve idempotent `4d6kh3` ability roll token for `X-User-Id` |
| `POST` | `/api/characters/hp-rolls` | Generate or retrieve idempotent Hit Die rolls for level >= 1 (`{ archetypeId, level, isSecondaryClass }`) |
| `POST` | `/api/characters` | Create a new character with server-side ASI, multiclass HP calculation, roll token consumption, and skill proficiencies |
| `GET` | `/api/characters` | List all character summaries owned by `X-User-Id` ordered by `updated_at DESC` |
| `GET` | `/api/characters/{id}` | Get full hydrated character sheet by ID (returns 404 if not owned) |
| `PUT` | `/api/characters/{id}` | Update mutable sheet fields (`name`, `hitPointsCurrent`, `hitPointsTemp`, `notes`) |
| `DELETE` | `/api/characters/{id}` | Delete character owned by `X-User-Id` (`204 No Content`) |
| `POST` | `/api/characters/{id}/rest` | Execute a Short or Long Rest (`{ restType, hitDiceSpends }`) |
| `POST` | `/api/characters/{id}/level-up` | Level up a character (deferred) |
| `POST` | `/api/characters/{id}/multiclass` | Add a new class to a character (deferred) |

### Character Notes Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/characters/{id}/notes` | List all notes for a character owned by `X-User-Id` |
| `POST` | `/api/characters/{id}/notes` | Create a new character note (`{ title, body }`) |
| `PUT` | `/api/characters/{id}/notes/{noteId}` | Update an existing character note (`{ title, body }`) |
| `DELETE` | `/api/characters/{id}/notes/{noteId}` | Delete a character note (`204 No Content`) |

### Spell Search Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/spells` | List/search spells (query params: `class`, `level`, `school`, `name`) |
| `GET` | `/api/spells/{id}` | Get spell details |

### Reference Data Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/reference/classes` | List all available classes |
| `GET` | `/api/reference/lineages` | List all available lineages |
| `GET` | `/api/reference/backgrounds` | List all available backgrounds |
| `GET` | `/api/reference/feats` | List all available feats |

### Homebrew Content Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/reference/homebrew/spells` | Create homebrew spell |
| `POST` | `/api/reference/homebrew/feats` | Create homebrew feat |
| `POST` | `/api/reference/homebrew/classes` | Create homebrew class |

---

## Non-Functional Requirements

- **[RNF-01] Inbound DTO Validation**: All incoming request DTOs in `application/dto/` and `adapter/in/web/dto/` must validate fields using Jakarta Validation annotations (`@NotNull`, `@NotBlank`, `@Min`, `@Max`, `@Valid`, `@Size`).
- **[RNF-02] RFC 7807 `ProblemDetail` Error Mapping**: All domain exceptions must map to deterministic HTTP status codes via `@ControllerAdvice`:

| Domain Exception | HTTP Status | Example |
|-----------------|-------------|---------|
| `CharacterNotFoundException` | `404 Not Found` | Character ID doesn't exist or belongs to another user (IDOR) |
| `CharacterValidationException` | `422 Unprocessable Entity` | Point Buy != 27 points or invalid background ASI distribution |
| `RestValidationException` | `400 Bad Request` | Invalid rest payload (e.g. dead character, spending unowned hit dice, spending hit dice on long rest) |
| `InvalidRollTokenException` | `422 Unprocessable Entity` | Roll token doesn't match user or archetype |
| `RollConflictException` | `409 Conflict` | Attempted reuse of already consumed roll token |
| `MissingRequestHeaderException` | `401 Unauthorized` | Missing required `X-User-Id` authorization header |
| `MulticlassPrerequisiteException` | `422 Unprocessable Entity` | Doesn't meet ability score minimum |
| `SpellSlotExhaustedException` | `409 Conflict` | No spell slots remaining |

### Feat Mechanical Effects & Prerequisite Domain Model

Capabilities granted by Feats are structured via immutable domain records in `domain/model/`:
- `SpellChoice`: encapsulates granted cantrips/spells, level, and class list (e.g. Magic Initiate, Ritual Caster):
  ```java
  public record SpellChoice(
      int cantripsCount,
      int spellsCount,
      int spellLevel,
      List<String> allowedClasses
  ) {}
  ```
- `MechanicalEffects`: encapsulates all structured bonuses, proficiencies, actions, `abilityBonusChoice`, dynamic `prerequisiteRules` (`FeatPrerequisite`), and `spellChoice`.
- **Validation**: `CreateCharacterService` and `LevelUpService` evaluate `prerequisiteRules` (ability minimums and level thresholds) before persisting character feats, rejecting invalid feat selections with `CharacterValidationException` (`422 Unprocessable Entity`).
- **Half-Feat Ability Choice**: When selecting a feat with `abilityBonusChoice` upon level-up, the client must supply `abilityScoreIncreases` selecting exactly `chooseCount` ability entries from `allowedAbilities`, each with bonus value equal to `bonusAmount` (+1). `LevelUpService` validates these choices and updates the character's `AbilityScores` (capped at 20), rejecting invalid or missing selections with `CharacterValidationException` (`422 Unprocessable Entity`). Selection of non-half feats with ability increases is likewise rejected.

- **Feat Charge & Recovery Dynamics (`FeatChargeCalculator`)**: Feats with usage limits configure charges via `ChargeType` (`FIXED`, `ABILITY_MODIFIER` [min 1], `PROFICIENCY`, `LEVEL`) and rest recovery rules via `ChargeRecoveryType` (`NONE`, `ALL`, `FIXED`, `MODIFIER`, `PROFICIENCY`, `LEVEL`):
  - Pure domain calculator `FeatChargeCalculator` evaluates maximum charges and rest recovery amounts based on actor stats.
  - `CharacterSheetHydrator` dynamically recalculates `maxCharges` and clamps `currentCharges` during sheet hydration.
  - `CharacterFeat.recoverCharges` applies independent recovery per rest type (defaulting to `ALL` on long rest and `NONE` on short rest), strictly bounded between 0 and `maxCharges`.
  - Legacy feats using `usesPerRest` and `restType` are seamlessly resolved at read-time via backwards-compatible fallback mapping.

- **Rest Mechanics & RulesEngine Delegation (`RestService`)**:
  - Invariant: characters at 0 HP or dead cannot rest (`RestValidationException`).
  - **Short Rest**: Characters may spend available Hit Dice by class progression. The server rolls each die + character CON modifier (minimum 0 per die), restoring current HP up to max HP. Temporary HP is preserved. Short-rest feat charges are recovered.
  - **Long Rest**: Character restores full current HP. Temporary HP is preserved. Character recovers half of total Hit Dice across all class progressions (minimum 1), all spell slots, all long-rest feat charges, and decreases exhaustion by 1 (minimum 0). Hit dice cannot be spent during a long rest.
  - Mechanics are resolved via `RulesEngine` strategy (`SRD_2014RulesEngine` / `Srd2024RulesEngine`).
  - `RestService.recoverFeats` returns updated `CharacterFeat` instances attached to `characterToSave.withFeats(recoveredFeats)` prior to `characterRepository.save(characterToSave)`, preventing cascade overwrites.

### Item Mechanics & Dynamic Sheet Hydration (`ItemMechanics`, `CharacterSheetHydrator`)

- **Item Mechanics Hierarchy**: Equipment items represent their mechanical properties using the sealed `ItemMechanics` record hierarchy (`WeaponMechanics`, `ArmorMechanics`, `WondrousMechanics`).
  - `WondrousMechanics(Map<Ability, Integer> abilityBonuses, Map<Ability, Integer> abilityOverrides, int acBonus, int savingThrowBonus)`: Represents wondrous and magic items modifying attributes or defenses. Ability overrides must be between 1 and 30 (`CharacterValidationException`).
- **Dynamic Ability Scores & Derived Stats Hydration**: `CharacterSheetHydrator` calculates effective ability scores from equipped items (requiring `attuned == true` if `requiresAttunement == true`):
  1. Adds `abilityBonuses` to base ability scores (capped at 30).
  2. Applies `abilityOverrides` via `Math.max(scoreWithBonuses, overrideValue)` per D&D 5e mechanics.
  3. Propagates effective ability scores to derived modifiers, saving throws, skill proficiencies, weapon attack/damage bonuses, armor class (AC), and ability-modifier-based feat charges.
  4. Applies passive item `acBonus` directly to computed AC.

### Equipment Slots System (`EquipmentSlot`) & Inventory Rules

- **Discrete Slots Hierarchy**: The inventory system enforces canonical equipment slots via the `EquipmentSlot` enum (`CHEST`, `GLOVES`, `BOOTS`, `HELMET`, `PANTS`, `LEFT_HAND`, `RIGHT_HAND`, `CLOAK`, `RING_1`, `RING_2`, `NECKLACE`, `TRINKET`).
- **Slot Invariants & Conflict Resolution**:
  - Each discrete slot can hold at most one item. Equipping an item into an occupied slot automatically unequips the previous occupant.
  - The `TRINKET` slot holds belts, girdles, sashes, talismans, charms, and trinkets. Armors, weapons, shields, and rings cannot be equipped in `TRINKET`.
  - Body armors can only be equipped in `CHEST`. Attempting to equip a second armor automatically unequips the existing body armor in `CHEST`.
  - Shields can only be equipped in `LEFT_HAND` (or `RIGHT_HAND`).
  - Weapons with `WeaponProperty.TWO_HANDED` occupy `RIGHT_HAND` and lock both hands, automatically unequipping shields or off-hand weapons in `LEFT_HAND`.
  - Rings are strictly capped at two simultaneous items across `RING_1` and `RING_2`.

### Temporary Hit Points Damage Absorption Order

- When damage is applied to a character via `PlayerCharacter.takeDamage(int amount)`:
  1. `absorbedByTemp = Math.min(hitPointsTemp, amount)`
  2. `newTempHp = hitPointsTemp - absorbedByTemp`
  3. `remainingDamage = amount - absorbedByTemp`
  4. `newCurrentHp = Math.max(0, hitPointsCurrent - remainingDamage)`
  Damage never impacts true HP (`hitPointsCurrent`) until all temporary HP (`hitPointsTemp`) is completely depleted.

### Origin Feat Enforcement on Level 1 Character Creation

- `CreateCharacterService` strictly enforces that any feat provided as `originFeatId` during Level 1 character creation has `feat.getFeatType() == FeatType.ORIGIN`. Attempting to associate non-ORIGIN feats at creation triggers a 422 Unprocessable Entity error.

### Ability Score Reroll Governance & Lifecycle

- **Reroll Governance**:
  - Unbound characters (`campaignId == null`) can reroll ability scores freely.
  - Campaign-bound characters (`campaignId != null`) can only reroll ability scores when explicitly authorized by the Campaign DM via `allowAbilityReroll == true`. Once a campaign-bound character executes a reroll, `allowAbilityReroll` resets to `false`.
  - In creation flow (`POST /api/characters/ability-rolls?forceNew=true`), unused rolls for the user are invalidated (`abilityRollRepository.invalidateUnusedByUserId(userId)`), enforcing the unique constraint `idx_unused_ability_roll` while allowing fresh rolls during wizard generation.
- **Reroll Endpoints**:
  - `POST /api/characters/{id}/reroll-ability-scores`: Generates a new 4d6kh3 roll set, recalculates derived HP and AC, and resets `allowAbilityReroll` if bound to a campaign.
  - `PATCH /api/characters/{id}/reroll-permission`: Toggles `allowAbilityReroll` flag on the character sheet (DM permission control).

Example `ProblemDetail` payload:
```json
{
  "type": "https://dungeoneer.app/errors/validation",
  "title": "Validation Error",
  "status": 422,
  "detail": "Point Buy total cost must be exactly 27 points. Current total cost: 31.",
  "instance": "/api/characters"
}
```

- **[RNF-03] OpenAPI 3.0 & Client Generation**: Endpoints are documented via `springdoc-openapi-starter-webmvc-ui` (`/swagger-ui.html`), with TypeScript clients generated into `dungeoneer-frontend/lib/api/generated/`.
- **[RNF-04] Safe Internal Error Handling**: `GlobalExceptionHandler.handleGenericException` logs internal exceptions server-side and returns a generic RFC 7807 `ProblemDetail` (`"An unexpected internal error occurred."`) without leaking SQL or stack traces.

### Consolidated Domain Capabilities
- **Reference Data Text Search (`q`)**: Catalog endpoints (`/api/reference/items`, `/spells`, `/feats`, `/classes`, `/lineages`) perform case-insensitive and accent-insensitive substring matching (`translate(lower(...)) LIKE '%' || translate(lower(:q)) || '%'`) across `name`, `name_en`, and `description`.
- **Non-Consolidating Currency Deduction (`CurrencyPouch.deductWithConversion`)**: Purchasing an item deducts cost without auto-consolidating unrelated coin denominations, prioritizing exact match (`GP -> SP -> CP -> EP -> PP`) and breaking only the smallest sufficient higher coin when change is required. Explicit consolidation remains on `CurrencyPouch.consolidate()`.
- **Rest Feat Charge Recalculation & Homebrew Ownership**: `FeatChargeCalculator` and `RestService` dynamically recalculate `maxCharges`/`recoveryType` for legacy feats with `null` `maxCharges` respecting ruleset-specific rest recovery (e.g., `SRD_2024` vs `SRD_2014` Rage). All `PUT /api/reference/{spells,feats,items,classes,lineages,subclasses}/{id}` endpoints require `X-User-Id` and enforce `Ruleset.HOMEBREW` + `ownerId.equals(userId)` (`403 Forbidden` otherwise).
- **Status Effects, Grimoire & Spellcasting Baseline**: Introduces `StatusEffect`, `CharacterStatusEffect`, `CombatState`, `SpellMechanics`, `CharacterSpell`, `CharacterSpellSlot` (`STANDARD` | `PACT`), `SpellcastingType.THIRD`, `SpellSlotExhaustedException` (409), `ActionBlockedByStatusEffectException` (409), and REST routes `/api/reference/status-effects`, `/api/characters/{id}/spells/**`, `/api/characters/{id}/spell-slots`, and `/api/characters/{id}/status-effects/**`.
- **Typed `SpellMechanics` & `statusEffects` Contract on Spell Reference Endpoints**: `CreateHomebrewSpellRequest` (`POST /api/reference/spells`, `PUT /api/reference/spells/{id}`) accepts `mechanicalProperties` as a typed `@Valid` `SpellMechanicsRequest` (`attackType`, `saveAbility`, `saveEffect`, `damageRolls`, `healingRolls`, `tempHpRolls`, `higherLevelsDescription`) and optional `statusEffects` (`statusEffectId`, `triggerType`, `saveAbility`, `durationRounds`, `repeatSaveEndOfTurn`, `targetType`: `TARGET` | `SELF`). `HomebrewService` validates every referenced `statusEffectId` against accessible SRD/owner-owned `status_effects` and persists/replaces `spell_status_effects` atomically. `SpellDto` (`GET /api/reference/spells`) returns typed `SpellMechanics` and batch-hydrated `List<SpellStatusEffectDto> statusEffects` (with `SpellJpaEntity.deserializeMechanics` normalizing legacy numeric `diceType` entries). `StatusEffectReferenceController` supports `includeHomebrew=true` to return SRD + caller-owned `HOMEBREW` status effects.
- **Class-Driven Spell Slot Synchronization, Rest Recovery & `SELF` Status Auto-Application**: `SpellSlotSyncService` computes expected `STANDARD` (`FULL`, `HALF`, `THIRD`) and `PACT` (Warlock) spell slots via `RulesEngine` on character creation, level-up, subclass selection (including `THIRD` subclasses), and lazy legacy sheet load, strictly preserving rows marked `is_manual_override = true`. `GrimoireController` exposes `GET /api/characters/{id}/spell-slots`, `PATCH /api/characters/{id}/spell-slots` (clamping `slotsUsed <= slotsMax` and marking manual `slotsMax` changes as `isManualOverride = true`), and `POST /api/characters/{id}/spell-slots/reset`. `CharacterSheetResponse` hydrates `spellSlots`, `combatState`, and per-class casting metadata; `CharacterSpellDto` includes `ruleset`, `source`, `mechanicalProperties`, and `statusEffects`. `RestService.takeRest` restores `PACT` slots and `SHORT_REST` innate casts on Short Rest, and all `STANDARD`/`PACT` slots plus `SHORT_REST`/`LONG_REST` innate casts on Long Rest. `GrimoireService.castSpell` automatically applies `spell_status_effects` with `target_type = 'SELF'` to `character_status_effects` without duplicates, and `SpellDamageRoll` supports optional `damageTypeOptions` (e.g. *Chromatic Orb*) while `SpellTempHpRoll` supports `upcastFlatPerLevel`.
- **Ruleset-Aware Inventory Weight, Encumbrance & Stack-Split Equipping**:
  - `ItemWeightParser` normalizes freeform `Item.weight` strings (`"1,5 kg"`, `"10 lb"`, `"—"`) into kilograms (`1 lb = 0.5 kg`), safely defaulting invalid/blank/negative values to `0.0 kg`.
  - `CharacterSheetHydrator` computes `carriedWeightKg` summing only unequipped units (`quantity - 1` when `equipped == true`, `quantity` when `equipped == false`; coins excluded), resolves `EncumbranceProfile` via `RulesEngine.calculateEncumbrance` using effective Strength (post-`WondrousMechanics`) and `Lineage.size` multipliers (`TINY ×0.5`, `SMALL/MEDIUM ×1.0`, `LARGE ×2.0`, `HUGE ×4.0`, `GARGANTUAN ×8.0`), and exposes `carriedWeightKg`, `carryingCapacityKg`, `encumberedThresholdKg`, `heavilyEncumberedThresholdKg`, `encumbranceStatus`, and `effectiveSpeed` (`>= 0`) on `CharacterSheetResult` / `CharacterSheetResponse` (plus `weightKg` on `CharacterItemDto`).
  - `Srd2014RulesEngine` (and `HOMEBREW` fallback) enforces Variant Encumbrance (`2.5 × STR × size` → `-10 pés`, `5.0 × STR × size` → `-20 pés`, `7.5 × STR × size` → `OVER_CAPACITY` speed capped at `5 pés`); `Srd2024RulesEngine` enforces standard Carrying Capacity (`7.5 × STR × size`).
  - `InventoryService.updateItem` splits 1 dedicated equipped `CharacterItem` (`quantity = 1`) off from an unequipped stack (`quantity > 1`) when equipping, and `InventoryService.addItem` merges new items only into unequipped stacks (`!ci.isEquipped()`), enabling dual-wielding identical weapons across `RIGHT_HAND` and `LEFT_HAND`.

---

## Out of Scope

- Campaign, NPC, and combat encounter management (governed by `openspec/specs/campaign-domain.md`).
- Database column definitions and Flyway SQL schemas (governed by `openspec/specs/player-character-data-model.md`).

---

## Revision History

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| 1.14.0 | 2026-12-03 | @jaca | Added `ItemWeightParser`, `EncumbranceStatus`, `EncumbranceProfile`, `RulesEngine.calculateEncumbrance` (`SRD_2014` Variant vs `SRD_2024` Max Capacity), `CharacterSheetHydrator` `effectiveSpeed` & unequipped weight calculation, and `InventoryService` stack-split on equip (`003-fix-character-sheet-thp-speed-and-roll-modals`) |
| 1.13.0 | 2026-12-03 | @jaca | Consolidated class-driven `SpellSlotSyncService`, `GET/PATCH/POST /spell-slots/reset`, `RestService` slot/free-cast recovery, `CharacterSheetResponse` hydration, `GrimoireService.castSpell` `SELF` status auto-application, and `damageTypeOptions`/`upcastFlatPerLevel` (`002-fix-grimoire-spell-slots-and-detail-modal`) |
| 1.12.0 | 2026-12-03 | @jaca | Documented typed `SpellMechanics` (damage, healing, THP), validated `spell_status_effects` (`TARGET`/`SELF`), batch hydration, and `includeHomebrew` status-effects picker query (`001-fix-homebrew-spell-creation-and-legacy-mechanics`) |
| 1.11.0 | 2026-12-03 | @jaca | Consolidated accent-insensitive catalog search, non-consolidating currency deduction, rest feat charge fallback, homebrew ownership enforcement, safe error handling, and Grimoire/StatusEffect domain baseline (`005`, `006`, `fix-feat-charges-wizard-reference-endpoints`, `add-grimoire-and-status-effects`) |
| 1.10.0 | 2026-11-05 | @jaca | Added Origin Feat validation in CreateCharacterService, ability score reroll governance, and POST/PATCH reroll endpoints (`004-fix-character-creation-and-reroll-rules`) |
| 1.9.0 | 2026-11-05 | @jaca | Added 12th discrete TRINKET equipment slot (belts, charms, talismans) and keyword auto-inference (`007-add-trinket-equipment-slot`) |
| 1.8.0 | 2026-11-05 | @jaca | Integrated EquipmentSlot enum, slot occupancy & auto-unequip rules, 2-ring limit, two-handed hand locking, and D&D 5e Temp HP absorption order (`003-fix-equipment-slots-and-combat-sheet`) |
| 1.7.0 | 2026-11-05 | @jaca | Integrated WondrousMechanics, dynamic item ability score overrides/bonuses in CharacterSheetHydrator, and cascade-safe RestService feat charge recovery (`002-fix-legacy-items-and-feats-mechanics`) |
| 1.6.0 | 2026-11-03 | @jaca | Implemented Short and Long Rest mechanics, Hit Dice spending and recovery, exhaustion decrement, and 0 HP rest guard (`add-long-short-rest`) |
| 1.5.0 | 2026-11-03 | @jaca | Added configurable feat charge formulas (`ChargeType`), independent rest recovery rules (`ChargeRecoveryType`), dynamic hydration recalculation, and legacy fallback (`add-homebrew-feat-charges`) |
| 1.4.0 | 2026-11-03 | @jaca | Added validation and application of half-feat ability choices (`abilityBonusChoice`) during level-up (`level-up-half-feat-ability-choice`) |
| 1.3.0 | 2026-11-03 | @jaca | Added `SpellChoice` record, full `MechanicalEffects` Jackson mapping, and dynamic prerequisite evaluation for SRD General and Origin Feats (`009-seed-complete-srd-general-and-origin-feats`) |
| 1.2.0 | 2026-10-31 | @jaca | Added Character Notes CRUD (`PUT /api/characters/{id}/notes/{noteId}`), multiclass Hit Die rolling and validation (`isSecondaryClass`), and skill proficiencies (`refactor-wizard-hp-srd-and-session`) |
| 1.1.0 | 2026-10-30 | @jaca | Implemented character CRUD, single-chance server-side rolls, Dual Ruleset ASI, server-side HP, and X-User-Id scoping (`character-crud-backend`) |
| 1.0.0 | 2026-10-29 | @jaca | Migrated from `README.md`, `docs/USE-CASES.md`, `docs/spec/SPEC.md`, `docs/STATE.md`, and `docs/spec/res/api-contracts.md` |
