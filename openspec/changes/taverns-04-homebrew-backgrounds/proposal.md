# Proposal: Taverns 04 — Homebrew Backgrounds (Antecedentes) & Item Action Rest Recovery Fix

> **Change ID:** `taverns-04-homebrew-backgrounds`
> **Execution Order:** 4 of 4 (`taverns-01` → `taverns-02` → `taverns-03` → `taverns-04`) — **Technical Debt Resolution & Bugfix**
> **Depends On:** `taverns-01-core-and-gateway`, `taverns-02-homebrew-relocation-and-moderation`, `taverns-03-frontend-tabernas-and-pickers`
> **Status:** draft
> **Author:** Dungeoneer Team
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-04

---

## Summary

Resolve the tracked technical debt from `taverns-01`..`taverns-03` and fix item-action rest recovery:
1. **Homebrew Backgrounds (Antecedentes) — Backend:** Full CRUD, moderation (`PENDING` / `PUBLISHED` / `REJECTED`), re-moderation on `DRUNKARD` (`Bebum`) edits, `moduleTag`, soft-delete (`deleted_at`), and modular multi-Tavern queries for `Background` under `/api/taverns/{tavernId}/homebrew/backgrounds` (reusing the columns already provisioned on `backgrounds` in Flyway `V38` and `V41`, plus `owner_id` already present in `BackgroundJpaEntity`), covering **all active Background mechanics** (`skillProficiencies` with canonical English keys, `allowedAbilityBonuses` for SRD 2024 `+2/+1` & `+1/+1/+1`, `originFeatName`/`originFeatDescription` linking to `ORIGIN` feats, `toolProficiencies`, and `languages`).
2. **Homebrew Backgrounds (Antecedentes) — Frontend (`pt-BR`):** Add `Antecedentes` tab in `/taverns/[id]`, `TavernModerationTab` support, `BackgroundDetailModal`, Background authoring form in `CreateHomebrewDialog`, and Character Creation Wizard (`app/characters/new`) + Character Sheet (`app/characters/[id]`) integration via `TavernSelector` (surfacing `toolProficiencies` and `languages`).
3. **Bugfix — Item Action Rest Recovery (`RestService`):** Fix `RestService.takeRest` (`SHORT` and `LONG` rests) so recovered `CharacterItem.actionCharges` are propagated onto `characterToSave = characterToSave.withItems(updatedItems)` before `characterRepository.save(characterToSave)` instead of being overwritten by the stale pre-rest `characterToSave.getItems()` snapshot.

## Motivation

1. `player-character-service` lacked Tavern-scoped homebrew CRUD and UI for `Backgrounds` (`Antecedentes`), while `taverns-01`..`taverns-03` pre-provisioned `tavern_id`, `moderation_status`, `module_tag`, and `deleted_at` on `backgrounds`. Completing `taverns-04` brings full feature parity across all D&D 5e/2024 character building blocks inside Tabernas, ensuring every active Background mechanic works seamlessly in both `SRD_2014` and `SRD_2024` character creation.
2. Additionally, item-granted actions (`WeaponMechanics.actions()`) with `rechargeOn = SHORT_REST` or `LONG_REST` currently fail to persist recovered charges after `RestService.takeRest` because `characterRepository.save(characterToSave)` cascades stale `characterItems` over the updated `action_charges`.

## Scope

### In Scope
- **Backend (`player-character-service`):**
  - Extend `Background` domain model (zero framework imports), `BackgroundDto`, `BackgroundJpaEntity`, `SpringDataBackgroundRepository`, `ReferenceDataRepository`, and `ReferenceDataPersistenceAdapter` with `tavernId`, `ownerId` (already mapped in `BackgroundJpaEntity`), `moderationStatus`, `moduleTag`, `deletedAt`, SRD-only filter (`ruleset IN ('SRD_2014', 'SRD_2024') AND deleted_at IS NULL`), and Tavern / modular catalog queries.
  - Add `CreateHomebrewBackgroundRequest` with Jakarta Validation covering all real `Background` mechanics:
    - `name` (`@NotBlank`, `@Size(max = 50)` matching `backgrounds.name` `VARCHAR(50)`), `description` (`@NotBlank`)
    - `skillProficiencies` (non-empty list of canonical English skill keys matching `CharacterSheetHydrator.SKILL_TO_ABILITY`)
    - `allowedAbilityBonuses` (3 distinct canonical ability keys so `SRD_2024` `+2/+1` and `+1/+1/+1` validation in `Srd2024RulesEngine.validateChosenBonuses` succeeds)
    - `originFeatName` (`@Size(max = 100)`) and `originFeatDescription` (matching `BackgroundJpaEntity` columns for `SRD_2024` Origin Feat auto-matching)
    - `toolProficiencies` and `languages` (optional lists of strings)
    - `moduleTag` (`@Size(max = 80)`, optional)
  - Add Background create, update, soft-delete, approve, reject, pending queue (`TavernPendingQueueResponse.backgrounds`), and modular catalog endpoints in `TavernHomebrewUseCase`, `TavernHomebrewService`, and `TavernHomebrewController` (`/api/taverns/{tavernId}/homebrew/backgrounds/**`), enforcing all Tavern role, authorship, re-moderation, and anti-IDOR rules.
  - Update `CreateCharacterService` (add `HomebrewAttachmentGuard.validate` for `background`, validate `PUBLISHED` + accessible Tavern) and `CharacterSheetHydrator` (preserve hydration of soft-deleted `backgroundId` UUIDs).
  - **Rest Recovery Fix (`RestService.java`):** Update `recoverItemActions` to return `List<CharacterItem>` with recovered `actionCharges` (respecting `SHORT_REST` on both short/long rests and `LONG_REST` on long rests) and update `characterToSave = characterToSave.withItems(updatedItems)` before `characterRepository.save(characterToSave)`.
- **Frontend (`dungeoneer-frontend`, pt-BR):**
  - Add `backgrounds` to `TavernHomebrewCategory`, `TavernPendingQueueResponse`, `lib/api/taverns.ts`, and `lib/api/homebrew.ts`.
  - Create `BackgroundDetailModal` (displaying description, `skillProficiencies`, `allowedAbilityBonuses`, `originFeatName`/`originFeatDescription`, `toolProficiencies`, `languages`, moderation status, `moduleTag`, edit/delete, and `PENDING` approve/reject controls).
  - Add `Antecedentes` tab inside `/taverns/[id]`, add `backgrounds` to `TavernModerationTab`, and add the Background authoring form inside `CreateHomebrewDialog` (with canonical `DND_SKILLS` multi-select, 3 `allowedAbilityBonuses` selector, `ORIGIN` feat picker/custom input for `originFeatName`/`originFeatDescription`, `toolProficiencies`, `languages`, and `moduleTag`).
  - Integrate `PUBLISHED` Tavern Backgrounds into `app/characters/new/page.tsx` via `TavernSelector`, and surface `toolProficiencies` & `languages` in Wizard Step 4 and `app/characters/[id]/page.tsx`.

### Out of Scope
- Database migrations (columns `tavern_id`, `moderation_status`, `module_tag`, `deleted_at`, and `owner_id` already exist on `backgrounds`, and `action_charges` already exists on `character_items` from `V42`).
- Official SRD Encyclopedia `/encyclopedia/backgrounds` page (remains out of scope unless requested separately).

## Proposed Solution

### Approach

Follow the exact Hexagonal Architecture and UI patterns established in `taverns-02` and `taverns-03`:
1. Extend `TavernHomebrewService` and `TavernHomebrewController` (plus `TavernPendingQueueResponse`) for `Background` entities (`BARKEEPER`/`WAITER` direct publish & approve/reject; `DRUNKARD` `PENDING` on create/edit of `PUBLISHED` entries, author-only edit/soft-delete).
2. Enforce `HomebrewAttachmentGuard` for `background` in `CreateCharacterService` and keep `/api/reference/backgrounds` SRD-only.
3. Add the `Antecedentes` category tab to `/taverns/[id]`, `TavernModerationTab`, `BackgroundDetailModal`, and `CreateHomebrewDialog` with full active mechanics (`skillProficiencies`, `allowedAbilityBonuses`, `originFeatName`/`originFeatDescription`, `toolProficiencies`, `languages`), and wire `useTavernCatalog({ category: 'backgrounds' })` into `app/characters/new/page.tsx`.
4. Fix `RestService.recoverItemActions` to return updated `CharacterItem` instances and attach them to `characterToSave.withItems(...)` before `characterRepository.save(characterToSave)`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/.../playerCharacter/domain/model/Background.java` | Modify | Implement `HomebrewGoverned`; add `tavernId`, `moderationStatus`, `moduleTag`, `deletedAt` |
| `player-character-service/.../playerCharacter/application/dto/{BackgroundDto,CreateHomebrewBackgroundRequest}.java` | Modify / Create | Expose Tavern/moderation metadata and validate all active Background fields |
| `player-character-service/.../playerCharacter/application/port/out/ReferenceDataRepository.java` & `adapter/out/persistence/{BackgroundJpaEntity,SpringDataBackgroundRepository,ReferenceDataPersistenceAdapter}.java` | Modify | Map `V38`/`V41` columns, SRD-only query, Tavern/modular queries, and `saveBackground` |
| `player-character-service/.../tavern/{application/port/in/TavernHomebrewUseCase,application/service/TavernHomebrewService,application/dto/TavernPendingQueueResponse,adapter/in/web/TavernHomebrewController}.java` | Modify | Add `backgrounds` CRUD, moderation, pending queue, and modular catalog endpoints |
| `player-character-service/.../playerCharacter/application/service/{CreateCharacterService,RestService}.java` | Modify | Add `HomebrewAttachmentGuard` for `background`; fix `recoverItemActions` updating `characterToSave.withItems(...)` |
| `dungeoneer-frontend/lib/api/{taverns,homebrew}.ts` | Modify | Add `backgrounds` to `TavernHomebrewCategory`, `TavernPendingQueueResponse`, and create/update hooks |
| `dungeoneer-frontend/components/encyclopedia/background-detail-modal.tsx` | Create | Detail modal for Background entries (`pt-BR`) |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` & `components/taverns/tavern-moderation-tab.tsx` | Modify | Add Background form (active mechanics) and moderation queue support |
| `dungeoneer-frontend/app/taverns/[id]/page.tsx`, `app/characters/new/page.tsx`, `app/characters/[id]/page.tsx` | Modify | Add `Antecedentes` tab, Wizard `TavernSelector` background hydration, and display `toolProficiencies`/`languages` |

### Data Model Changes
- No new Flyway migrations required; reuses `tavern_id`, `moderation_status`, `module_tag`, `deleted_at`, and `owner_id` on `backgrounds`, and `action_charges` on `character_items`.

## Acceptance Criteria

- [ ] **Given** an `APPROVED` `DRUNKARD` (`Bebum`) **When** they submit a Homebrew Background to a Tavern **Then** it is saved with `PENDING` status and appears in the Tavern's moderation queue (`TavernPendingQueueResponse.backgrounds`).
- [ ] **Given** a `BARKEEPER` or `WAITER` **When** they approve a pending Homebrew Background **Then** it becomes `PUBLISHED`, appears in the Tavern's `Antecedentes` tab, and can be selected in the Character Creation Wizard via `TavernSelector`.
- [ ] **Given** a `DRUNKARD` editing their own `PUBLISHED` Background **When** saved **Then** it reverts to `PENDING`; **When** attempting to edit/delete another member's Background **Then** `403 Forbidden` is returned.
- [ ] **Given** a Homebrew Background created with `skillProficiencies`, `allowedAbilityBonuses` (3 abilities), `originFeatName`, `toolProficiencies`, and `languages` **When** attached to a new `SRD_2024` or `SRD_2014` character **Then** skill modifiers, 2024 ASI validation (`+2/+1` and `+1/+1/+1`), Origin Feat matching, and proficiencies all apply cleanly.
- [ ] **Given** `/api/reference/backgrounds` **When** queried **Then** only official `SRD_2014`/`SRD_2024` Backgrounds are returned (zero `HOMEBREW` leakage).
- [ ] **Given** an existing character using a Tavern Homebrew Background **When** that Background is soft-deleted **Then** it disappears from Tabernas and Character Creation pickers while the existing character sheet continues hydrating cleanly.
- [ ] **Given** a character with an equipped weapon granting an action with `maxCharges` and `rechargeOn = SHORT_REST` or `LONG_REST` **When** charges are spent and the character takes a Short Rest or Long Rest **Then** `SHORT_REST` actions recover on both Short and Long Rest, `LONG_REST` actions recover on Long Rest, and the recovered `action_charges` persist after `characterRepository.save`.

## Defensive Security & Validation Considerations

### Input Validation
- `CreateHomebrewBackgroundRequest` validated with Jakarta Validation (`@NotBlank`, `@Size(max = 50)` on `name`, canonical `skillProficiencies` and `allowedAbilityBonuses` validation, `@Size(max = 80)` on `moduleTag`).

### Secret Isolation
- No secrets introduced.

### Authorization & Authentication Impact
- Enforces identical Tavern role, authorship, `PRIVATE` visibility, and anti-IDOR checks as the other 7 categories in `taverns-02`.

### Other Security Risks
- **Mass Assignment / XSS:** Server controls `tavernId`, `authorId`, `moderationStatus`, and `deletedAt`; frontend renders all text safely without `dangerouslySetInnerHTML`.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `Bebum` submits Background with all active mechanics -> `Taberneiro` approves -> selectable in `SRD_2024` & `SRD_2014` Character Creation | Unit / Integration | `PENDING` -> `PUBLISHED` -> attached & hydrated |
| TP-02 | `Bebum` edits own `PUBLISHED` Background | Unit / Integration | Reverts to `PENDING` |
| TP-03 | Soft-deleted Background still hydrates on existing character | Integration (Testcontainers) | Catalog excludes it; `CharacterSheetHydrator` succeeds |
| TP-04 | Weapon item-action charges spent and recovered on `SHORT` / `LONG` rest in `RestService` | Unit / Integration | `SHORT_REST` recovers on Short & Long Rest; `LONG_REST` recovers on Long Rest and persists |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `Bebum` attempts to edit/delete another member's Background | Unit / MockMvc | `403 Forbidden` |
| TE-02 | Cross-tavern IDOR on Background endpoint | MockMvc | `404 Not Found` |
| TE-03 | Attaching `PENDING` Background in `CreateCharacterService` | Unit / Integration | Rejected (`403 Forbidden` via `HomebrewAttachmentGuard`) |

### Test Commands
- **Backend tests & coverage:** `mvn clean verify` (in `player-character-service/backend`, JaCoCo >= 80%)
- **Frontend tests & build:** `npm test` and `npm run build` (in `dungeoneer-frontend`)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| `SRD_2024` character creation fails if Homebrew Background omits `allowedAbilityBonuses` | Med | High | Require 3 distinct `allowedAbilityBonuses` in `CreateHomebrewBackgroundRequest` & `CreateHomebrewDialog` |
| `RestService.takeRest` overwriting `character_items` with stale pre-rest snapshot | High | High | Return updated `CharacterItem` list from `recoverItemActions` and call `characterToSave = characterToSave.withItems(updatedItems)` before `characterRepository.save` |

## Specification Changes & Delta Stubs

### `specs/homebrew-communities-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/homebrew-communities-domain.md`
- **Summary of Updates:** Removes `Backgrounds` from Tracked Technical Debt and adds `backgrounds` to the supported Tavern homebrew categories.

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Documents `Antecedentes` tab in `/taverns/[id]`, `BackgroundDetailModal`, `CreateHomebrewDialog` Background form, and Character Creation Wizard integration.

## References

- Previous: `taverns-03-frontend-tabernas-and-pickers`
- Tracks technical debt registered in `taverns-01-core-and-gateway`
