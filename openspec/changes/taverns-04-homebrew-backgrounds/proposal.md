# Proposal: Taverns 04 — Homebrew Backgrounds (Antecedentes)

> **Change ID:** `taverns-04-homebrew-backgrounds`
> **Execution Order:** 4 of 4 (`taverns-01` → `taverns-02` → `taverns-03` → `taverns-04`) — **Technical Debt Resolution**
> **Depends On:** `taverns-01-core-and-gateway`, `taverns-02-homebrew-relocation-and-moderation`, `taverns-03-frontend-tabernas-and-pickers`
> **Status:** draft
> **Author:** Dungeoneer Team
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Resolve the tracked technical debt from `taverns-01`..`taverns-03` by adding full end-to-end support for **Homebrew Backgrounds (Antecedentes)** inside **Tabernas**:
1. Backend CRUD, moderation (`PENDING_APPROVAL` / `PUBLISHED` / `REJECTED`), re-moderation on `Bebum` edits, `moduleTag`, soft-delete (`deleted_at`), and modular multi-Tavern queries for `Background` under `/api/taverns/{tavernId}/homebrew/backgrounds` (reusing the columns already provisioned on `backgrounds` in Flyway `V38`).
2. Frontend **Antecedentes** tab in `/taverns/[id]`, `BackgroundDetailModal`, Background form in `CreateHomebrewDialog`, and Character Creation Wizard (`app/characters/new`) integration via `TavernSelector`.

## Motivation

`player-character-service` originally lacked homebrew CRUD endpoints and Encyclopedia UI for `Backgrounds` (Antecedentes), so Phases 1–3 migrated the 7 existing homebrew categories while pre-provisioning `tavern_id`, `moderation_status`, `module_tag`, and `deleted_at` on the `backgrounds` table in `V38`. Completing `taverns-04` brings full feature parity across all D&D 5e/2024 character building blocks inside Tabernas.

## Scope

### In Scope
- **Backend (`player-character-service`):**
  - Extend `Background` domain model (zero framework imports), `BackgroundDto`, `BackgroundJpaEntity`, and `SpringDataBackgroundRepository` with `tavernId`, `authorId` (`ownerId`), `moderationStatus`, `moduleTag`, `deletedAt`, and cursor-paginated Tavern / modular queries.
  - Add `CreateHomebrewBackgroundRequest` (with Jakarta Validation for name, description, skill proficiencies, tool/language proficiencies, feature/origin feat, equipment, optional `moduleTag`).
  - Add Background create, update, soft-delete, approve, reject, and modular catalog endpoints under `TavernHomebrewController` (`/api/taverns/{tavernId}/homebrew/backgrounds/**`), enforcing all Tavern role, authorship, re-moderation, and anti-IDOR rules.
  - Update `CreateCharacterService` and `CharacterSheetHydrator` to validate `PUBLISHED` + accessible Tavern for newly selected homebrew backgrounds while preserving hydration of soft-deleted UUIDs.
- **Frontend (`dungeoneer-frontend`, pt-BR):**
  - Add `Background` hooks to `lib/api/taverns.ts` and `lib/api/homebrew.ts`.
  - Add `BackgroundDetailModal` (reusable card/modal pattern matching Encyclopedia modals).
  - Add `Antecedentes` tab inside `/taverns/[id]` and Background authoring form inside `CreateHomebrewDialog`.
  - Integrate `PUBLISHED` Tavern Backgrounds into the Character Creation Wizard (`app/characters/new/page.tsx`) via `TavernSelector`.

### Out of Scope
- Database migration changes (columns `tavern_id`, `moderation_status`, `module_tag`, `deleted_at` on `backgrounds` are already created in `V38`; only add a follow-up migration if `backgrounds` lacks `owner_id` or extra columns discovered at implementation time).
- Official SRD Encyclopedia `/encyclopedia/backgrounds` page (remains out of scope unless requested separately).

## Proposed Solution

### Approach

Follow the exact Hexagonal Architecture and UI patterns established in `taverns-02` and `taverns-03`:
1. Reuse the Tavern authorization & moderation helper in `HomebrewService` for `Background` entities (`TABERNEIRO`/`GARCOM` direct publish & approve/reject; `BEBUM` `PENDING_APPROVAL` on create/edit of `PUBLISHED` entries, author-only edit/soft-delete).
2. Expose `/api/taverns/{tavernId}/homebrew/backgrounds` and include `backgrounds` in the multi-Tavern modular catalog endpoint.
3. Add the `Antecedentes` category tab to `/taverns/[id]` and wire `TavernSelector` background results into the Background step of `app/characters/new/page.tsx`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/.../playerCharacter/domain/model/Background.java` | Modify | Add `tavernId`, `ownerId`/`authorId`, `moderationStatus`, `moduleTag`, `deletedAt` |
| `player-character-service/.../playerCharacter/application/dto/{BackgroundDto,CreateHomebrewBackgroundRequest}.java` | Modify / Create | Expose Tavern/moderation metadata and validate Background homebrew payload |
| `player-character-service/.../playerCharacter/application/service/{HomebrewService,ReferenceDataService,CreateCharacterService,CharacterSheetHydrator}.java` | Modify | Add Background CRUD/moderation, keep `/api/reference/backgrounds` SRD-only, validate & hydrate Tavern backgrounds |
| `player-character-service/.../playerCharacter/adapter/out/persistence/{BackgroundJpaEntity,SpringDataBackgroundRepository,ReferenceDataPersistenceAdapter}.java` | Modify | Map `V38` columns and add SRD-only vs Tavern/modular cursor queries |
| `player-character-service/.../tavern/adapter/in/web/TavernHomebrewController.java` | Modify | Add `/backgrounds` CRUD, moderation, and modular catalog endpoints |
| `dungeoneer-frontend/lib/api/{taverns,homebrew}.ts` | Modify | Add Background query & mutation hooks |
| `dungeoneer-frontend/components/encyclopedia/background-detail-modal.tsx` | Create | Detail modal for Background entries (pt-BR) |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Add Background creation/edit form with `moduleTag` |
| `dungeoneer-frontend/app/taverns/[id]/page.tsx` & `dungeoneer-frontend/app/characters/new/page.tsx` | Modify | Add `Antecedentes` tab in Tabernas and load Tavern Backgrounds in Character Creation Wizard |

### Data Model Changes
- Reuses `tavern_id`, `moderation_status`, `module_tag`, and `deleted_at` columns added to `backgrounds` in `V38`. Verify `owner_id` exists on `backgrounds` (add lightweight `V39__add_owner_id_to_backgrounds.sql` if absent).

## Acceptance Criteria

- [ ] **Given** an `APPROVED` `BEBUM` **When** they submit a Homebrew Background to a Tavern **Then** it is saved with `PENDING_APPROVAL` and appears in the Tavern's moderation queue.
- [ ] **Given** a `TABERNEIRO` or `GARCOM` **When** they approve a pending Homebrew Background **Then** it becomes `PUBLISHED`, appears in the Tavern's `Antecedentes` tab, and can be selected in the Character Creation Wizard via `TavernSelector`.
- [ ] **Given** a `BEBUM` editing their own `PUBLISHED` Background **When** saved **Then** it reverts to `PENDING_APPROVAL`; **When** attempting to edit/delete another member's Background **Then** `403 Forbidden` is returned.
- [ ] **Given** `/api/reference/backgrounds` **When** queried **Then** only official `SRD_2014`/`SRD_2024` Backgrounds are returned (zero `HOMEBREW` leakage).
- [ ] **Given** an existing character using a Tavern Homebrew Background **When** that Background is soft-deleted **Then** it disappears from Tabernas and Character Creation pickers while the existing character sheet continues hydrating cleanly.

## Defensive Security & Validation Considerations

### Input Validation
- `CreateHomebrewBackgroundRequest` validated with Jakarta Validation (`@NotBlank`, `@Size`, valid skill/feature structures, `@Size(max = 80)` on `moduleTag`).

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
| TP-01 | `BEBUM` submits Background -> `TABERNEIRO` approves -> selectable in Character Creation | Unit / Integration / E2E | `PENDING_APPROVAL` -> `PUBLISHED` -> attached to character |
| TP-02 | `BEBUM` edits own `PUBLISHED` Background | Unit / Integration | Reverts to `PENDING_APPROVAL` |
| TP-03 | Soft-deleted Background still hydrates on existing character | Integration (Testcontainers) | Catalog excludes it; `CharacterSheetHydrator` succeeds |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `BEBUM` attempts to edit/delete another member's Background | Unit / MockMvc | `403 Forbidden` |
| TE-02 | Cross-tavern IDOR on Background endpoint | MockMvc | `404 Not Found` |
| TE-03 | Attaching `PENDING_APPROVAL` Background in `CreateCharacterService` | Unit / Integration | Rejected (`422` / `403`) |

### Test Commands
- **Backend tests & coverage:** `mvn clean verify` (in `player-character-service/backend`, JaCoCo >= 80%)
- **Frontend tests & build:** `npm test` and `npm run build` (in `dungeoneer-frontend`)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| `backgrounds` table schema differs between SRD 2014 (feature) and SRD 2024 (origin feat + ability boosts) | Med | Med | Reuse existing `BackgroundJpaEntity` JSONB/column structure and support optional SRD 2014/2024 fields cleanly |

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
