# Proposal: Taverns 02 — Homebrew Relocation, Moderation & Modular Queries

> **Change ID:** `taverns-02-homebrew-relocation-and-moderation`
> **Execution Order:** 2 of 4 (`taverns-01` → `taverns-02` → `taverns-03` → `taverns-04`)
> **Depends On:** `taverns-01-core-and-gateway`
> **Status:** draft
> **Author:** Dungeoneer Team
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Relocate the 7 existing homebrew reference categories (`spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `status_effects`) out of the official SRD Encyclopedia (`/api/reference/*`) into **Tabernas** (`/api/taverns/{tavernId}/homebrew/**`), implementing the full contributor moderation workflow, re-moderation on `Bebum` edits, soft-delete integrity, and modular consumption queries for character sheets and future Campaigns.

## Motivation

Once the Tavern core domain and `V38` schema are in place (`taverns-01`), `/api/reference/*` must be cleaned up to serve exclusively official `SRD_2014` and `SRD_2024` reference data, while all `HOMEBREW` lifecycle operations (submit, edit, soft-delete, approve/reject, modular listing) move under Tavern governance with strict role and authorship enforcement.

Source specification: [homebrew-communities.md](../../../homebrew-communities.md).

## Scope

### In Scope
- **Official Encyclopedia Segregation (`/api/reference/*` & `/api/reference/status-effects`):**
  - `ReferenceDataService`, `ReferenceDataController`, `StatusEffectReferenceController`, and `SpringData*Repository` cursor queries exclude `HOMEBREW` and soft-deleted rows (`deleted_at IS NULL`), returning official `SRD_2014` / `SRD_2024` only.
  - Remove or deprecate direct homebrew creation/update endpoints on `/api/reference/*`.
- **Tavern-Scoped Homebrew CRUD & Moderation (`/api/taverns/{tavernId}/homebrew/**`):**
  - Cover all 7 existing categories: `spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `status-effects`.
  - Support optional `moduleTag` (`module_tag`) on creation/update and filtering by `moduleTag`, category, search query, and cursor pagination.
  - **Submission & Moderation Rules:**
    - `TABERNEIRO` or `GARCOM` creating/editing an entry publishes directly (`PUBLISHED`).
    - `BEBUM` (`APPROVED` member) submitting a new entry creates it with `PENDING_APPROVAL` (hidden from published catalog until approved).
    - `BEBUM` editing their own entry that is already `PUBLISHED` transitions it **back to `PENDING_APPROVAL`** for re-review by `TABERNEIRO`/`GARCOM`.
    - `BEBUM` can read, edit, and soft-delete **only** entries where `authorId == currentUserId` (`403 Forbidden` for entries authored by others).
    - `TABERNEIRO` and `GARCOM` can read, edit, soft-delete, approve (`PUBLISHED`), or reject (`REJECTED`) any entry in the Tavern, and list the Tavern's moderation queue (`GET /api/taverns/{tavernId}/homebrew/pending`).
  - **Soft-Delete (`deleted_at`):**
    - Deleting any homebrew entry sets `deleted_at = now()`, hiding it from Tavern catalogs, moderation queues, and new character pickers without breaking existing character sheets referencing its UUID.
- **Modular Consumption Queries & Character Sheet Validation:**
  - Read endpoints for any authenticated user to browse `PUBLISHED` entries of a `PUBLIC` Tavern (or accessible `PRIVATE` Tavern) **without** needing to be a `Bebum`, filterable by `tavernIds`, `category`, `moduleTag`, or specific entry UUIDs (supporting character pickers and future Campaign opt-in).
  - Update `CreateCharacterService`, `LevelUpService`, `CharacterSheetHydrator`, `GrimoireService`, and `InventoryService`:
    - When attaching a **new** homebrew entry to a character, verify it is `PUBLISHED`, not soft-deleted, and belongs to an accessible Tavern.
    - When hydrating an **existing** character sheet, continue resolving previously attached UUIDs even if the entry or Tavern was later soft-deleted.

### Out of Scope
- Tavern CRUD, visibility, invite codes, and membership approvals (delivered in `taverns-01-core-and-gateway`).
- Frontend UI changes (delivered in `taverns-03-frontend-tabernas-and-pickers`).
- Homebrew `Backgrounds` CRUD endpoints (tracked as tech debt in `taverns-04-homebrew-backgrounds`).

## Proposed Solution

### Approach

1. **Domain & DTO Extensions:** Extend reference domain models (`Spell`, `Feat`, `Item`, `Archetype`, `Subclass`, `Lineage`, `StatusEffect`) and their DTOs with `tavernId`, `authorId` (`ownerId`), `moderationStatus`, `moduleTag`, and `deletedAt` (keeping zero framework imports in `domain/model/`).
2. **Authorization & Moderation Engine:** Refactor `HomebrewService` to replace single-owner `verifyOwnership` with a Tavern authorization helper backed by `TavernRepository`: verify active non-deleted Tavern, `APPROVED` membership + role (`TABERNEIRO`/`GARCOM`/`BEBUM`), strict `entry.tavernId == path.tavernId` binding (anti-IDOR), `authorId == currentUserId` for `BEBUM`, and automatic `PENDING_APPROVAL` transition on `BEBUM` create or edit of `PUBLISHED` entries.
3. **Clean Query Separation:** Split `SpringData*Repository` queries into (a) official SRD-only Encyclopedia queries (`source IN ('SRD_2014', 'SRD_2024') AND deleted_at IS NULL`) and (b) Tavern-scoped / multi-Tavern modular queries (`tavern_id IN (...) AND moderation_status = 'PUBLISHED' AND deleted_at IS NULL`, with optional `module_tag` filter). Keep `findById` hydration lookups able to resolve soft-deleted rows for existing characters.

### Impacted Files
<!-- Populated from sdd-code-explorer report. -->
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/.../playerCharacter/domain/model/{Spell,Feat,Item,Archetype,Subclass,Lineage,Ruleset}.java` | Modify | Add `tavernId`, `moderationStatus`, `moduleTag`, `deletedAt` fields (pure domain, zero framework imports) |
| `player-character-service/.../playerCharacter/application/port/{in/GetReferenceDataUseCase,in/CreateHomebrewUseCase,out/ReferenceDataRepository}.java` | Modify | Separate SRD-only queries from Tavern-scoped / modular queries and add moderation & soft-delete use cases |
| `player-character-service/.../playerCharacter/application/service/{ReferenceDataService,HomebrewService}.java` | Modify | Exclude `HOMEBREW` from official SRD; enforce Tavern roles, `Bebum` authorship, re-moderation on edit, and soft-delete |
| `player-character-service/.../playerCharacter/application/dto/{*Dto,CreateHomebrew*Request}.java` | Modify | Add `tavernId`, `authorId`, `moderationStatus`, `moduleTag` to DTOs and Jakarta-validated requests |
| `player-character-service/.../playerCharacter/adapter/in/web/controller/{ReferenceDataController,StatusEffectReferenceController}.java` | Modify | Restrict `/api/reference/*` to official SRD only; remove/relocate homebrew write endpoints |
| `player-character-service/.../tavern/adapter/in/web/TavernHomebrewController.java` | Create | REST endpoints under `/api/taverns/{tavernId}/homebrew/**` (CRUD, pending queue, approve/reject, modular catalog) + `/api/taverns/homebrew/catalog` multi-Tavern query |
| `player-character-service/.../playerCharacter/adapter/out/persistence/{ReferenceDataPersistenceAdapter,*JpaEntity,SpringData*Repository}.java` | Modify | Map `tavern_id`, `moderation_status`, `module_tag`, `deleted_at`; split SRD-only vs Tavern modular queries |
| `player-character-service/.../playerCharacter/application/service/{CreateCharacterService,LevelUpService,CharacterSheetHydrator,GrimoireService,InventoryService}.java` | Modify | Validate `PUBLISHED` & non-deleted status on new character attachments while preserving hydration of soft-deleted UUIDs |

### Data Model Changes
- No new Flyway migration required (all columns and indexes were provisioned in `V38` under `taverns-01-core-and-gateway`).

## Acceptance Criteria

- [ ] **Given** `/api/reference/{spells|feats|items|classes|lineages|subclasses|status-effects}` **When** queried with or without `ruleset` **Then** only official `SRD_2014` / `SRD_2024` entries are returned (zero `HOMEBREW` leakage).
- [ ] **Given** an `APPROVED` `BEBUM` **When** they submit a new homebrew entry to their Tavern **Then** it is persisted with `moderationStatus = PENDING_APPROVAL` and hidden from the published Tavern catalog.
- [ ] **Given** a `TABERNEIRO` or `GARCOM` **When** they approve a `PENDING_APPROVAL` entry **Then** it transitions to `PUBLISHED` and appears in the Tavern catalog and modular queries.
- [ ] **Given** a `BEBUM` **When** they edit their own `PUBLISHED` entry **Then** the entry's changes are saved and `moderationStatus` automatically reverts to `PENDING_APPROVAL`.
- [ ] **Given** a `BEBUM` **When** they attempt to edit or delete an entry authored by another `BEBUM`, `GARCOM`, or `TABERNEIRO` **Then** `403 Forbidden` is returned.
- [ ] **Given** a non-member authenticated user **When** they query `PUBLISHED` homebrew from a `PUBLIC` Tavern (filtered by `tavernId`, category, or `moduleTag`) **Then** the published entries are returned without requiring `Bebum` membership.
- [ ] **Given** a character sheet referencing a Tavern homebrew spell/item/class **When** that entry or its Tavern is soft-deleted **Then** the entry disappears from catalogs and new character creation, **while** hydrating the existing character sheet still succeeds cleanly.

## Defensive Security & Validation Considerations

### Input Validation
- Jakarta Validation on all homebrew DTOs (`@Size(max = 80)` on `moduleTag`, required fields per category).
- Reject any client attempt to inject `moderationStatus = PUBLISHED` or override `authorId` in request payloads.

### Secret Isolation
- No secrets introduced; continues relying on `X-Internal-Secret` + `api-gateway` verified headers.

### Authorization & Authentication Impact
- Enforces strict Tavern membership (`status = APPROVED`) and role checks on all write/moderation endpoints.
- Enforces `PRIVATE` Tavern visibility checks on read/catalog endpoints (non-members cannot read `PRIVATE` Tavern entries without access).

### Other Security Risks
- **Cross-Tavern IDOR:** Every `PUT`/`DELETE`/`approve`/`reject` verifies `entry.tavernId.equals(pathTavernId)` before mutating; mismatches return `404 Not Found`.
- **Mass Assignment:** `moderationStatus`, `authorId`, `tavernId`, and `deletedAt` are server-controlled fields, never bound from client DTOs.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `BEBUM` submits spell -> `TABERNEIRO` approves -> visible in catalog | Unit / Integration | `PENDING_APPROVAL` -> `PUBLISHED` |
| TP-02 | `BEBUM` edits own `PUBLISHED` spell | Unit / Integration | Reverts to `PENDING_APPROVAL` |
| TP-03 | `TABERNEIRO` / `GARCOM` creates and edits item directly | Unit / Integration | Immediately `PUBLISHED` |
| TP-04 | Non-member queries `PUBLISHED` entries of `PUBLIC` Tavern by `moduleTag` | Integration | Returns matching `PUBLISHED` entries |
| TP-05 | Soft-deleted entry still hydrates on existing character sheet | Integration (Testcontainers) | Catalog excludes entry; `CharacterSheetHydrator` succeeds |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `GET /api/reference/spells?ruleset=HOMEBREW` | MockMvc | Rejected (`400`) or returns empty official SRD only (zero `HOMEBREW`) |
| TE-02 | `BEBUM` tries to edit/delete another member's entry | Unit / MockMvc | `403 Forbidden` |
| TE-03 | `BEBUM` tries to call `/approve` or `/reject` | Unit / MockMvc | `403 Forbidden` |
| TE-04 | Cross-tavern IDOR (`PUT /api/taverns/{B}/homebrew/spells/{spellFromA}`) | MockMvc / Integration | `404 Not Found` |
| TE-05 | Attaching a `PENDING_APPROVAL` or soft-deleted homebrew entry to a new character | Unit / Integration | Rejected (`422` / `403`) |
| TE-06 | Non-member queries `PUBLISHED` entries of a `PRIVATE` Tavern | MockMvc / Integration | `403 Forbidden` |

### Test Commands
- **Backend tests & coverage:** `mvn clean verify` (in `player-character-service/backend`, JaCoCo >= 80%)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Frontend breaks temporarily if `/api/reference/*?ruleset=HOMEBREW` is removed before `taverns-03` | Med | Med | Keep `taverns-02` and `taverns-03` on the same feature branch or document transition cleanly |
| Complex cursor pagination across multiple Taverns | Med | Low | Use composite keyset cursor `(name, id)` over `WHERE tavern_id = ANY(:tavernIds) AND moderation_status = 'PUBLISHED' AND deleted_at IS NULL` |

## Specification Changes & Delta Stubs

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Official `/api/reference/*` SRD-only contract, Tavern-scoped homebrew CRUD/moderation/re-moderation rules, soft-delete hydration contract, and modular multi-Tavern queries.

### `specs/campaign-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/campaign-domain.md`
- **Summary of Updates:** Modular homebrew selection contract (`tavernId`, `category`, `moduleTag`, and entry UUIDs) for future Campaign ruleset composition.

## References

- Previous: `taverns-01-core-and-gateway`
- Next: `taverns-03-frontend-tabernas-and-pickers`
- Tech debt follow-up: `taverns-04-homebrew-backgrounds`
