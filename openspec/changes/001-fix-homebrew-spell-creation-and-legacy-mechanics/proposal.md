# Bugfix Proposal: Homebrew Spell Creation, Typed SpellMechanics & Legacy SRD Spell Backfill

> **Change ID:** `001-fix-homebrew-spell-creation-and-legacy-mechanics`
> **Execution Order:** `001`
> **Type:** Bugfix & Legacy Adaptation
> **Priority:** Critical
> **Status:** draft
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Fixes the critical HTTP 400 JSON deserialization crash when saving homebrew spells with damage rolls, completes the Homebrew Spell creation/editing form with Status Effects, leveled Upcast scaling, and Cantrip level progression, and backfills damage/healing mechanics and status effects on legacy/SRD seeded spells so encyclopedia cards and detail modals render complete mechanical data consistently.

## Grouped Bugs & Symptoms

- **Bug 1 (Enciclopédia #3 — Critical API Crash):** Saving a new homebrew spell with damage rolls fails with `400 Bad Request`: `Malformed request payload or invalid field format: JSON parse error: Cannot deserialize value of type java.lang.String from Object value (token JsonToken.START_OBJECT)`. Saving without damage rolls succeeds.
- **Bug 2 (Enciclopédia #2 — Missing Homebrew Spell Controls):** In the Homebrew Spell creation form (`CreateHomebrewDialog`), there is a button to add damage dice, but no controls to attach **Status Effects**, configure **Upcast scaling** for leveled spells (`level >= 1`), or configure **Cantrip progression** for cantrips (`level === 0`).
- **Bug 3 (Enciclopédia #1 — Legacy SRD Spells Missing Mechanics):** Legacy/SRD spells in the Encyclopedia do not display damage dice or status effects on their cards or detail modals because their `mechanical_properties` and `spell_status_effects` rows were not populated during migration.

## Root Cause Analysis (Causa Raiz)

1. **JSON `String` vs Object Contract Mismatch (`CreateHomebrewSpellRequest` / `SpellDto` / `SpellJpaEntity` / `Spell`):**
   - `CreateHomebrewDialog.tsx` (lines 610–632) sends `mechanicalProperties` as a JS object (`{ damageRolls: [...] }`), whereas `CreateHomebrewSpellRequest.java` (line 42) and `SpellDto.java` (line 22) declare `String mechanicalProperties`. Jackson rejects `JsonToken.START_OBJECT` into `String` with `400 Bad Request`.
   - On the read path, `Spell.java` (line 83) hardcodes `this.mechanics = SpellMechanics.empty()`, `SpellJpaEntity.java` stores raw `String` without Jackson `serializeMechanics`/`deserializeMechanics` (unlike `ItemJpaEntity` and `FeatJpaEntity`), and `SpellDetailModal.tsx` (lines 35, 119–139) attempts to read `.damageRolls` off an unparsed string.
   - Schema mismatch: `CreateHomebrewDialog.tsx` emits numeric `diceType` (e.g., `8`) and `bonusModifier`, while `SpellMechanics.SpellDamageRoll` uses string enum-style `diceType` (`"D8"`), `cantripScaling: boolean`, and `upcastDicePerLevel: int`.
2. **Incomplete Homebrew Spell Builder & Persistence:**
   - `CreateHomebrewDialog.tsx` lacks inputs for `statusEffects` (linked to `/api/reference/status-effects`), `upcastDicePerLevel`, `higherLevelsDescription`, `cantripScaling`, `healingRolls`, and `attackType`/`saveAbility`/`saveEffect`. It also fails to hydrate `castingTime`, `rangeArea`, `components`, `duration`, and `mechanicalProperties` when editing an existing spell.
   - `CreateHomebrewSpellRequest` and `HomebrewService.createSpell` / `updateSpell` do not accept or persist `spell_status_effects`; `ReferenceDataService.getSpells` never loads `spell_status_effects` via `SpringDataSpellStatusEffectRepository`.
3. **Zero-Row Legacy Backfill in `V33__add_grimoire_and_status_effects.sql`:**
   - `V8__seed_srd_spells.sql` seeded SRD spells with ruleset-suffixed slugs (`fireball-2014`, `fireball-2024`, `cure-wounds-2014`, `cure-wounds-2024`, `magic-missile-2014`, `magic-missile-2024`, `healing-word-2024`, etc.).
   - `V33` ran `UPDATE player_character.spells ... WHERE slug = 'fireball'` (unsuffixed) and `WHERE s.slug = 'hold-person'`, matching **0 rows** on `-2014`/`-2024` slugs and omitting `magic-missile-*`.
   - `app/encyclopedia/spells/page.tsx` (lines 266–283) only passes `castingTime`, `rangeArea`, `components`, and `duration` to `ReferenceCard`, without damage/healing or status effect indicators.

## Systemic Ripple Effects & Similar Latent Bugs (Repercussão no Código)

- **`StatusEffectReferenceController.list`:** Filters `WHERE s.ruleset = :ruleset` (default `SRD_2014`), which hides `HOMEBREW` status effects when a user is building a homebrew spell unless the picker queries accessible `SRD + HOMEBREW` status effects.
- **N+1 Query Risk on Encyclopedia Spell List:** Loading `spell_status_effects` per spell on paginated `GET /api/reference/spells` requires a batch repository method (`findBySpellIdIn(List<UUID> spellIds)`) in `SpringDataSpellStatusEffectRepository`.
- **Edit Hydration Consistency:** Fixing `CreateHomebrewDialog` spell hydration ensures editing a homebrew spell preserves all mechanics, scaling, and status effects without data loss.
- **Sibling Homebrew Audits (Noted / Out of Scope for 001):** `FeatDetailModal`, `Item` category enum alignment (`HEAL` vs `HEAL_HP`), and `PUT` progression feat updates on classes/lineages are separate non-spell items and intentionally kept out of scope to keep this change focused.

## Legacy Code & Data Adaptation Strategy (Adequação de Legado)

### Legacy Impact Matrix
| Legacy Artifact / Table | Discrepancy Identified | Adaptation / Migration Action |
|-------------------------|------------------------|-------------------------------|
| `player_character.spells` (`V8` seeds) | Ruleset-suffixed slugs (`*-2014`, `*-2024`) had 0 rows updated by `V33`; `mechanical_properties` remained `'{}'` | Flyway migration **`V34__backfill_legacy_spell_mechanics_and_status_effects.sql`** matching both unsuffixed and `-2014`/`-2024` slugs (and `LOWER(name_en)`), populating `mechanical_properties` respecting 2014 vs 2024 values (e.g., *Cure Wounds* `1d8` vs `2d8`, *Healing Word* `1d4` vs `2d4`, *Magic Missile*, *Fireball*, etc.) |
| `player_character.spell_status_effects` | Empty for `-2014`/`-2024` seeded condition-applying spells | Backfill in **`V34`** joining `spells` with `status_effects` by `ruleset` (with `ON CONFLICT (spell_id, status_effect_id) DO NOTHING`) |
| Existing homebrew `spells.mechanical_properties` | Legacy rows may contain `'{}'`, `NULL`, or numeric `diceType` (`8` instead of `"D8"`) | Normalize numeric `diceType` in `V34` + defensive `SpellJpaEntity.deserializeMechanics` (`FAIL_ON_UNKNOWN_PROPERTIES = false`, `ACCEPT_CASE_INSENSITIVE_ENUMS = true`, `8` → `"D8"`) and frontend `parseSpellMechanics` helper |

## Scope

### In Scope
- Refactor `CreateHomebrewSpellRequest`, `SpellDto`, `Spell`, `SpellMechanics`, and `SpellJpaEntity` to use strongly typed `SpellMechanics` + `statusEffects` list (no raw JSON `String` contract).
- Persist and batch-load `spell_status_effects` in `HomebrewService`, `ReferenceDataService`, `ReferenceDataPersistenceAdapter`, and `SpringDataSpellStatusEffectRepository`.
- Allow `StatusEffectReferenceController` / `SpringDataStatusEffectRepository` to return both SRD (`SRD_2014`/`SRD_2024`) and user-owned `HOMEBREW` status effects for the spell builder picker.
- Create Flyway migration `V34__backfill_legacy_spell_mechanics_and_status_effects.sql`.
- Upgrade `CreateHomebrewDialog` (spell creation & edit hydration) with:
  - Damage rolls (`diceCount`, `diceType` as `"D4"`..`"D12"`, `damageType`, `conditional`, `conditionNote`)
  - Cantrip progression (`cantripScaling` toggle when `level === 0`)
  - Leveled Upcast scaling (`upcastDicePerLevel` and `higherLevelsDescription` when `level >= 1`)
  - Optional Healing rolls & Attack/Save metadata (`attackType`, `saveAbility`, `saveEffect`)
  - Status Effects selector & trigger configuration (`statusEffectId`, `triggerType`, `saveAbility`, `durationRounds`, `repeatSaveEndOfTurn`)
- Display damage/healing summary and status effect badges on Encyclopedia spell cards (`app/encyclopedia/spells/page.tsx`) and full mechanics in `SpellDetailModal`.

### Out of Scope
- Character Sheet Grimoire `SpellsTab` click-to-open modal and Spell Slot calculation/configuration (handled in `002-fix-grimoire-spell-slots-and-detail-modal`).
- Character Sheet THP button, Speed formatting, and Ability/Skill/Save roll modals (handled in `003-fix-character-sheet-thp-speed-and-roll-modals`).
- Non-spell homebrew forms (`items`, `feats`, `classes`).

## Proposed Solution

### Technical Approach
1. **Backend Domain & Persistence:**
   - Update `Spell.java` to hold `SpellMechanics` directly (populated via constructor/factory instead of `SpellMechanics.empty()`).
   - Add `serializeMechanics` / `deserializeMechanics` to `SpellJpaEntity.java` with defensive normalization for `null`, blank, `"{}"`, and legacy numeric `diceType`.
   - Replace `String mechanicalProperties` with `@Valid SpellMechanicsRequest` (or `@Valid SpellMechanics`) + `@Valid List<SpellStatusEffectRequest> statusEffects` in `CreateHomebrewSpellRequest.java`.
   - Update `SpellDto.java` to return typed `SpellMechanics mechanicalProperties` and `List<SpellStatusEffectDto> statusEffects`.
   - Add `findBySpellIdIn(List<UUID> spellIds)` to `SpringDataSpellStatusEffectRepository` and wire batch hydration in `ReferenceDataPersistenceAdapter` / `ReferenceDataService` and transactional save/replace in `HomebrewService`.
2. **Flyway Migration (`V34`):**
   - Backfill `mechanical_properties` JSONB and `spell_status_effects` across all seeded SRD 2014 & SRD 2024 spells using slug-agnostic matching (`*-2014`, `*-2024`, unsuffixed, and `LOWER(name_en)`).
3. **Frontend Encyclopedia & Homebrew Builder:**
   - Align `lib/api/homebrew.ts` and `lib/api/encyclopedia.ts` types with typed `SpellMechanics` and `SpellStatusEffectSummary[]`.
   - Update `CreateHomebrewDialog.tsx` to build canonical `SpellMechanics` payloads (string `"D8"` dice types), conditionally render **Progressão de Truque (níveis 5/11/17)** when `level === 0` and **Upcast (por nível acima)** + **Em Níveis Superiores** when `level >= 1`, add **Efeitos de Status** picker backed by `useStatusEffects`, and fix full edit hydration.
   - Update `app/encyclopedia/spells/page.tsx` and `SpellDetailModal.tsx` to display damage/healing dice, scaling rules, and linked status effect badges.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/src/main/resources/db/migration/V34__backfill_legacy_spell_mechanics_and_status_effects.sql` | Create | Backfill SRD 2014/2024 spell `mechanical_properties` & `spell_status_effects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/Spell.java` | Modify | Store/parse `SpellMechanics` instead of hardcoding `SpellMechanics.empty()` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/domain/model/SpellMechanics.java` | Modify | Ensure complete fields for damage, healing, cantripScaling, upcastDicePerLevel, higherLevelsDescription |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/CreateHomebrewSpellRequest.java` | Modify | Replace `String mechanicalProperties` with typed `@Valid` DTO + `statusEffects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/dto/SpellDto.java` | Modify | Return typed `SpellMechanics` and `List<SpellStatusEffectDto> statusEffects` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpellJpaEntity.java` | Modify | Add `serializeMechanics` / `deserializeMechanics` with legacy fallbacks |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataSpellStatusEffectRepository.java` | Modify | Add `findBySpellIdIn` & `deleteBySpellId` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/out/ReferenceDataRepository.java` | Modify | Add spell status effect persistence/batch-fetch ports |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/ReferenceDataPersistenceAdapter.java` | Modify | Implement spell status effect persistence & batch hydration |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/HomebrewService.java` | Modify | Persist typed `SpellMechanics` & validated `spell_status_effects` on create/update |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/ReferenceDataService.java` | Modify | Batch-hydrate `statusEffects` on spell catalog queries |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/in/web/controller/StatusEffectReferenceController.java` | Modify | Support including `HOMEBREW` status effects alongside SRD in picker queries |
| `dungeoneer-frontend/lib/api/homebrew.ts` | Modify | Align `CreateHomebrewSpellPayload` with `SpellMechanics` & `statusEffects` |
| `dungeoneer-frontend/lib/api/encyclopedia.ts` | Modify | Add `mechanicalProperties?: SpellMechanics` and `statusEffects` to `Spell` |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Fix payload schema, add Status Effects / Upcast / Cantrip Scaling controls & edit hydration |
| `dungeoneer-frontend/components/encyclopedia/spell-detail-modal.tsx` | Modify | Render typed damage/healing, cantrip/upcast scaling, and status effect badges |
| `dungeoneer-frontend/app/encyclopedia/spells/page.tsx` | Modify | Render damage/healing & status effect badges/metadata on spell cards |

### Data Model & API Changes
- **POST/PUT `/api/reference/spells`**: `mechanicalProperties` changes from raw `String` to structured JSON object (`SpellMechanics`); adds optional `statusEffects: [{ statusEffectId, triggerType, saveAbility, durationRounds, repeatSaveEndOfTurn }]`.
- **GET `/api/reference/spells`**: Returns typed `mechanicalProperties` object and `statusEffects` array per `SpellDto`.
- **Flyway `V34`**: Data-only backfill on `player_character.spells` and `player_character.spell_status_effects`.

## Acceptance Criteria

- [ ] **Given** an authenticated DM opening the Homebrew Spell creation modal **When** they configure damage rolls (e.g., `3d6` fire), upcast (`+1d6` per slot level), and a linked Status Effect and submit **Then** `POST /api/reference/spells` returns `201 Created` with typed `mechanicalProperties` and `statusEffects` (no HTTP 400 JSON parse error).
- [ ] **Given** a DM creating a Cantrip (`level = 0`) in `CreateHomebrewDialog` **When** they add a damage roll **Then** the UI displays the Cantrip Progression (`cantripScaling`, levels 5/11/17) control and hides leveled Upcast inputs; **When** `level >= 1` **Then** the UI displays Upcast per-level dice and `higherLevelsDescription` controls.
- [ ] **Given** legacy/SRD spells seeded by `V8` (`fireball-2014`, `fireball-2024`, `magic-missile-2014`, `cure-wounds-2014`, `cure-wounds-2024`, etc.) after `V34` runs **When** a user opens `/encyclopedia/spells` **Then** the spell cards and `SpellDetailModal` display their configured damage/healing dice and linked status effects without discrepancy from newly created spells.
- [ ] **Given** an existing homebrew spell with damage rolls and status effects **When** the DM clicks Edit in the Encyclopedia **Then** `CreateHomebrewDialog` hydrates all fields (casting time, range, components, duration, damage rolls, scaling, status effects) accurately.

## Defensive Security & Validation Considerations

### Input Validation
- Enforce Jakarta Validation (`@Valid`, `@Min(1)` on `diceCount`, `@Min(0)` on `upcastDicePerLevel`, `@NotNull` on `statusEffectId`, allowlisted `diceType` enum/pattern) on `CreateHomebrewSpellRequest`.
- Verify every referenced `statusEffectId` exists and is accessible (`owner_id IS NULL` or owned by caller `userId`) before inserting into `spell_status_effects`, returning `400`/`404` otherwise.

### Secret Isolation
- No credentials, tokens, or secrets involved.

### Authorization & Authentication Impact
- Preserves existing `X-User-Id` ownership enforcement on `PUT /api/reference/spells/{id}` (`403 Forbidden` if caller does not own the homebrew spell).

### Other Security Risks
- Prevents JSON injection/malformed JSONB persistence by deserializing through typed `SpellMechanics` DTOs rather than accepting arbitrary raw strings.

## Testing Strategy & Shift-Left Plan

### Regression & Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TR-01 | `POST /api/reference/spells` with JSON object `mechanicalProperties` (damageRolls + upcast + cantripScaling) and `statusEffects` | Integration (MockMvc + Testcontainers) | Returns `201 Created`, persists JSONB and `spell_status_effects` rows |
| TR-02 | `GET /api/reference/spells?ruleset=SRD_2014` & `SRD_2024` after `V34` | Integration (Testcontainers PostgreSQL) | Seeded spells (`fireball-*`, `magic-missile-*`, `cure-wounds-*`) return non-empty `mechanicalProperties` and `statusEffects` |
| TR-03 | `CreateHomebrewDialog` cantrip (`level=0`) vs leveled (`level=1`) form toggles, status effect picker, and submit payload | Frontend Unit (Vitest + RTL) | Emits typed `SpellMechanics` (`diceType: "D8"`) and `statusEffects`; hydrates on edit |
| TR-04 | Encyclopedia spell card & `SpellDetailModal` rendering damage/healing & status effect badges | Frontend Unit (Vitest + RTL) | Displays dice, scaling, and status effect badges |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `SpellJpaEntity.deserializeMechanics` with `null`, `"{}"`, unknown fields, or legacy numeric `diceType: 8` | Unit (JUnit 5) | Safely parses without throwing; normalizes `8` → `"D8"` |
| TE-02 | `POST /api/reference/spells` with nonexistent `statusEffectId` or negative `diceCount` | Integration (MockMvc) | Rejects with `400`/`404` RFC 7807 `ProblemDetail` |

### Test Commands
- **Backend tests:** `mvn -f player-character-service/backend/pom.xml clean test`
- **Frontend tests:** `npm --prefix dungeoneer-frontend test`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Breaking existing callers/tests sending `mechanicalProperties` as `null` | Low | Med | Treat `null` `mechanicalProperties` as `SpellMechanics.empty()` |
| Flyway `V34` slug mismatch on custom/translated databases | Med | Med | Match both suffixed (`*-2014`, `*-2024`), unsuffixed slugs, and `LOWER(name_en)` with idempotent `ON CONFLICT DO NOTHING` |

## Specification Changes & Delta Stubs

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Typed `SpellMechanics` and `statusEffects` contract on `POST/PUT/GET /api/reference/spells`.

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Document Flyway migration `V34__backfill_legacy_spell_mechanics_and_status_effects.sql`.

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Homebrew Spell builder controls (Status Effects, Upcast, Cantrip Scaling, edit hydration) and Encyclopedia spell card/modal mechanics display.
