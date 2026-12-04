# Proposal: Taverns 01 — Core Domain, Data Model & Gateway Perimeter

> **Change ID:** `taverns-01-core-and-gateway`
> **Execution Order:** 1 of 4 (`taverns-01` → `taverns-02` → `taverns-03` → `taverns-04`)
> **Status:** draft
> **Author:** Dungeoneer Team
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Establish the foundational backend and gateway infrastructure for **Homebrew Communities (Tabernas / Taverns)**:
1. Configure `api-gateway` to route `/api/taverns/**` to `player-character-service` and securely forward verified `X-User-Roles` alongside `X-User-Id` (stripping client-spoofed headers).
2. Add Flyway migration `V38__add_taverns_and_homebrew_moderation.sql` introducing `taverns` and `tavern_members` tables (supporting `PUBLIC`/`PRIVATE` visibility, invite codes, membership approval workflow, soft-delete `deleted_at`) plus `tavern_id`, `moderation_status`, `module_tag`, and `deleted_at` columns across all 8 reference tables (`spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, `status_effects`) and migrating existing `HOMEBREW` rows without breaking character UUIDs.
3. Implement the pure Hexagonal `tavern` bounded context in `player-character-service` covering Tavern CRUD, `DUNGEON_MASTER` (`MESTRE`) creation gate (preserving management of existing Taverns if `toggle-dm` is later disabled), `Bebum` join-request approval by `Taberneiro`/`Garçom` (even for `PUBLIC` Taverns), 100-collaborator cap (`BEBUM + GARCOM`), `Garçom` promotion/demotion, and soft-delete.

## Motivation

Before relocating homebrew content out of the official SRD Encyclopedia (`taverns-02`) and building the Next.js Tabernas UI (`taverns-03`), the platform needs a rock-solid, tested Tavern domain, schema, and gateway security perimeter. Isolating Phase 1 guarantees that database migrations, role propagation, and core governance invariants are verified independently via TDD before modifying reference data queries.

Source specification: [homebrew-communities.md](../../../homebrew-communities.md).

## Scope

### In Scope
- **`api-gateway`:**
  - Route `/api/taverns/**` to `player-character-service`.
  - Strip any inbound client-supplied `X-User-Id` and `X-User-Roles` headers, validate the JWT, and forward verified `X-User-Id` and `X-User-Roles` (from `auth-service` JWT `roles` claim) alongside `X-Internal-Secret`.
- **`player-character-service` — Flyway Migration `V38`:**
  - `taverns` table: `id`, `name`, `description`, `owner_id`, `visibility` (`PUBLIC` | `PRIVATE`), `invite_code` (unique nullable/regenerable), `created_at`, `updated_at`, `deleted_at` (soft-delete).
  - `tavern_members` table: `id`, `tavern_id`, `user_id`, `role` (`TABERNEIRO` | `GARCOM` | `BEBUM`), `status` (`PENDING` | `APPROVED` | `REJECTED`), `joined_at`, `updated_at`, `UNIQUE(tavern_id, user_id)`.
  - Reference table schema extensions (`spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, `status_effects`): add `tavern_id UUID NULL FK -> taverns(id)`, `moderation_status VARCHAR(30)`, `module_tag VARCHAR(80)`, `deleted_at TIMESTAMPTZ NULL`, and supporting indexes.
  - Legacy data backfill: create a default migrated Tavern per distinct `owner_id` of existing `HOMEBREW` records, attach those records with `moderation_status = 'PUBLISHED'`, preserving all existing UUIDs.
- **`player-character-service` — Tavern Bounded Context (`com.dungeoneer.tavern.*`):**
  - Pure domain models (`Tavern`, `TavernMember`, `TavernRole`, `TavernVisibility`, `MembershipStatus`, `ModerationStatus`, domain exceptions) with ZERO framework imports.
  - Use cases & REST endpoints (`/api/taverns/**`) for:
    - Creating a Tavern (requires `DUNGEON_MASTER` in verified `X-User-Roles`; creator becomes sole `TABERNEIRO` with `APPROVED` status).
    - Listing public Taverns (directory) and listing the current user's Taverns (owned/member).
    - Viewing Tavern details (public Taverns readable by any authenticated user; private Taverns readable by members or via valid invite code — reading/consuming published content does NOT require being a `Bebum`).
    - Updating Tavern metadata/visibility and regenerating invite code (`TABERNEIRO` or `GARCOM`).
    - Soft-deleting a Tavern (`deleted_at = now()`) — **exclusively `TABERNEIRO`** (`GARCOM` receives `403 Forbidden`).
    - Requesting to join a Tavern as `BEBUM` (even for `PUBLIC` Taverns, creates `PENDING` membership request; for `PRIVATE` Taverns, requires valid `inviteCode` or direct invite).
    - Approving/rejecting `PENDING` join requests (`TABERNEIRO` or `GARCOM`), enforcing the **100-collaborator cap** (`APPROVED` count of `BEBUM + GARCOM <= 100`, excluding `TABERNEIRO`).
    - Promoting a `BEBUM` to `GARCOM`, demoting a `GARCOM` to `BEBUM`, and removing collaborators (`TABERNEIRO` or `GARCOM`, with `GARCOM` unable to remove `TABERNEIRO`).
    - Leaving a Tavern voluntarily (`BEBUM` or `GARCOM`).
  - `GlobalExceptionHandler` mappings for new Tavern domain exceptions (RFC 7807 `ProblemDetail`).

### Out of Scope
- Relocating `/api/reference/*` homebrew endpoints and moderation of homebrew content items (covered in `taverns-02-homebrew-relocation-and-moderation`).
- Next.js frontend Tabernas UI and Encyclopedia cleanup (covered in `taverns-03-frontend-tabernas-and-pickers`).
- Homebrew `Backgrounds` CRUD & UI (tech debt covered in `taverns-04-homebrew-backgrounds`; only schema columns are added in `V38` here).

## Proposed Solution

### Approach

1. **Gateway Security Perimeter:** Update the `api-gateway` JWT filter so client-provided `X-User-Id` and `X-User-Roles` headers are always stripped before JWT verification, and verified claims from `auth-service` JWTs are injected downstream. Add `/api/taverns/**` routing to `player-character-service`.
2. **Database Migration (`V38`):** Add `taverns` and `tavern_members` tables with soft-delete (`deleted_at`) and extend all 8 reference tables with `tavern_id`, `moderation_status`, `module_tag`, and `deleted_at`. Backfill any pre-existing `HOMEBREW` rows into a migrated Tavern per `owner_id` so no character UUIDs break.
3. **Hexagonal Tavern Module (`com.dungeoneer.tavern.*`):** Implement pure domain classes enforcing all invariants: `MESTRE` (`DUNGEON_MASTER`) required only on creation (so disabling `toggle-dm` in `/profile` never orphans existing Taverns), `PENDING` approval required even on `PUBLIC` Taverns to become a `Bebum`, `BEBUM + GARCOM <= 100`, `Garçom` inherits all `Taberneiro` actions except Tavern soft-deletion.

### Impacted Files
<!-- Populated from sdd-code-explorer report. -->
| File | Change Type | Notes |
|------|-------------|-------|
| `api-gateway/backend/src/main/resources/application.properties` | Modify | Add `/api/taverns/**` route to `player-character-service` |
| `api-gateway/backend/src/main/java/.../JwtHeaderFilter.java` (and route config) | Modify | Strip spoofed `X-User-Id`/`X-User-Roles`; forward verified `X-User-Roles` from JWT claims |
| `player-character-service/backend/src/main/resources/db/migration/V38__add_taverns_and_homebrew_moderation.sql` | Create | Create `taverns`, `tavern_members`; extend 8 reference tables (`tavern_id`, `moderation_status`, `module_tag`, `deleted_at`); backfill legacy `HOMEBREW` |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/domain/model/{Tavern,TavernMember,TavernRole,TavernVisibility,MembershipStatus,ModerationStatus}.java` | Create | Pure domain models (zero framework imports) |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/domain/exception/{TavernNotFoundException,TavernCapacityExceededException,TavernAccessDeniedException,InvalidInviteCodeException}.java` | Create | Domain exceptions mapped to RFC 7807 `ProblemDetail` |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/application/port/{in/*,out/TavernRepository}.java` | Create | Inbound use cases & outbound repository port |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/application/service/{TavernService,TavernMembershipService}.java` | Create | Use case implementations enforcing governance & capacity invariants |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/application/dto/*` | Create | Jakarta-validated request/response DTOs |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/adapter/in/web/{TavernController,TavernMembershipController,TavernWebMapper}.java` | Create | REST controllers under `/api/taverns/**` with OpenAPI annotations |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/adapter/out/persistence/{TavernJpaEntity,TavernMemberJpaEntity,SpringDataTavernRepository,SpringDataTavernMemberRepository,TavernPersistenceAdapter}.java` | Create | JPA entities & repository adapter |
| `player-character-service/backend/src/main/java/com/dungeoneer/core/web/GlobalExceptionHandler.java` | Modify | Map Tavern domain exceptions to `403`, `404`, `409`/`422` `ProblemDetail` |

### Data Model Changes
- `player_character.taverns`: `id UUID PK`, `name VARCHAR(120) NOT NULL`, `description TEXT`, `owner_id UUID NOT NULL`, `visibility VARCHAR(20) NOT NULL DEFAULT 'PUBLIC'`, `invite_code VARCHAR(64) UNIQUE`, `created_at TIMESTAMPTZ NOT NULL`, `updated_at TIMESTAMPTZ NOT NULL`, `deleted_at TIMESTAMPTZ NULL`.
- `player_character.tavern_members`: `id UUID PK`, `tavern_id UUID NOT NULL FK -> taverns(id)`, `user_id UUID NOT NULL`, `role VARCHAR(20) NOT NULL`, `status VARCHAR(20) NOT NULL`, `joined_at TIMESTAMPTZ NOT NULL`, `updated_at TIMESTAMPTZ NOT NULL`, `UNIQUE(tavern_id, user_id)`.
- Reference tables (`spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, `status_effects`): add `tavern_id UUID NULL FK -> taverns(id)`, `moderation_status VARCHAR(30) NULL`, `module_tag VARCHAR(80) NULL`, `deleted_at TIMESTAMPTZ NULL`.

## Acceptance Criteria

- [ ] **Given** a user with `DUNGEON_MASTER` in verified `X-User-Roles` **When** they `POST /api/taverns` **Then** the Tavern is created (`201 Created`) with that user as sole `TABERNEIRO` (`APPROVED`).
- [ ] **Given** a user without `DUNGEON_MASTER` in `X-User-Roles` **When** they `POST /api/taverns` **Then** the request is rejected with RFC 7807 `403 Forbidden`.
- [ ] **Given** a `Taberneiro` who later disabled `DUNGEON_MASTER` via `/api/auth/me/roles/toggle-dm` **When** they manage their existing Tavern **Then** management succeeds, **When** they try to create a new Tavern **Then** `403 Forbidden` is returned.
- [ ] **Given** a `PUBLIC` Tavern **When** a non-member requests to become a `Bebum` **Then** a `PENDING` membership record is created (not `APPROVED` immediately) and requires `TABERNEIRO` or `GARCOM` approval.
- [ ] **Given** a `PRIVATE` Tavern **When** a user requests to join with a valid `inviteCode` **Then** a `PENDING` request is created; **When** an invalid `inviteCode` is supplied **Then** `403 Forbidden` / `404 Not Found` is returned.
- [ ] **Given** a Tavern with 100 `APPROVED` collaborators (`BEBUM + GARCOM`, excluding `TABERNEIRO`) **When** a `TABERNEIRO` or `GARCOM` attempts to approve a 101st collaborator **Then** the operation fails with `422 Unprocessable Entity` (`TavernCapacityExceededException`).
- [ ] **Given** a `GARCOM` **When** they approve/reject `Bebum` requests, update Tavern metadata, or remove a `Bebum` **Then** the action succeeds; **When** they attempt to `DELETE /api/taverns/{id}` **Then** `403 Forbidden` is returned.
- [ ] **Given** a `TABERNEIRO` **When** they `DELETE /api/taverns/{id}` **Then** `deleted_at` is set (soft-delete) and the Tavern no longer appears in active directory or list endpoints.

## Defensive Security & Validation Considerations

### Input Validation
- Jakarta Validation on all DTOs (`@NotBlank`, `@Size(max = 120)` on Tavern name, `@Size(max = 2000)` on description, `@NotNull` on `TavernVisibility`).
- Strict enum parsing for `TavernRole`, `TavernVisibility`, `MembershipStatus`.

### Secret Isolation
- `X-Internal-Secret` and JWT signing keys remain environment-variable injected; invite codes generated via `SecureRandom` (URL-safe base64/hex, never predictable sequences).

### Authorization & Authentication Impact
- `api-gateway` MUST strip client-sent `X-User-Id` and `X-User-Roles` before setting verified headers from JWT.
- `player-character-service` validates `X-Internal-Secret` and authorizes all Tavern operations against DB membership records + verified `X-User-Id`/`X-User-Roles`.

### Other Security Risks
- **Privilege Escalation:** Reject any attempt to self-assign `TABERNEIRO`/`GARCOM` or self-approve a `PENDING` join request.
- **Race Condition on 100-Collaborator Cap:** Enforce collaborator count check inside a transactional boundary (with pessimistic lock or atomic count check on `tavern_id`).

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `DUNGEON_MASTER` creates `PUBLIC` and `PRIVATE` Taverns | Unit / Integration | Both created with creator as `TABERNEIRO` |
| TP-02 | User requests to join `PUBLIC` Tavern -> `TABERNEIRO` approves | Unit / Integration | Status transitions `PENDING` -> `APPROVED` (`BEBUM`) |
| TP-03 | `TABERNEIRO` promotes `BEBUM` to `GARCOM`; `GARCOM` approves another `BEBUM` | Unit / Integration | Promotion & approval succeed |
| TP-04 | `TABERNEIRO` soft-deletes Tavern | Integration | `deleted_at` populated; excluded from active queries |
| TP-05 | Flyway `V38` migrates pre-existing `HOMEBREW` records preserving UUIDs | Integration (Testcontainers) | Existing `HOMEBREW` rows linked to migrated Tavern with `PUBLISHED` status |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Non-`DUNGEON_MASTER` calls `POST /api/taverns` | MockMvc / Integration | `403 Forbidden` `ProblemDetail` |
| TE-02 | Client spoofs `X-User-Roles: DUNGEON_MASTER` header at `api-gateway` | Gateway Integration | Header stripped; rejected with `403 Forbidden` |
| TE-03 | Approving 101st collaborator (`BEBUM + GARCOM`) | Unit / Integration | `422 Unprocessable Entity` |
| TE-04 | `GARCOM` calls `DELETE /api/taverns/{id}` | MockMvc / Integration | `403 Forbidden` |
| TE-05 | `Bebum` attempts to self-approve or promote themselves to `GARCOM` | Unit / MockMvc | `403 Forbidden` |
| TE-06 | `Taberneiro` without `DUNGEON_MASTER` role updates existing Tavern vs creates new Tavern | Unit / MockMvc | Update succeeds (`200`); create fails (`403`) |

### Test Commands
- **Gateway tests:** `mvn clean test` (in `api-gateway/backend`)
- **Service tests & coverage:** `mvn clean verify` (in `player-character-service/backend`, JaCoCo >= 80%)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Legacy `HOMEBREW` rows have `NULL` `owner_id` in existing DBs | Low | Med | Handle `owner_id IS NULL` gracefully in `V38` (assign deterministic system/legacy Tavern UUID) |
| Concurrent join approvals exceed 100 collaborators | Low | Med | Lock Tavern row (`SELECT ... FOR UPDATE`) during membership approval transaction |

## Specification Changes & Delta Stubs

### `specs/homebrew-communities-domain.md`
- **Target Canonical Spec:** `New Specification` (`openspec/specs/homebrew-communities-domain.md`)
- **Summary of Updates:** Canonical living spec for the Tavern bounded context (roles, visibility, approval-gated `Bebum` membership, 100-collaborator cap, moderation lifecycle, modularity, soft-delete, and `Backgrounds` tech debt).

### `specs/system-architecture-delta.md`
- **Target Canonical Spec:** `openspec/specs/system-architecture.md`
- **Summary of Updates:** `/api/taverns/**` Gateway route, `X-User-Roles` propagation, and `player-character-service` ownership of `com.dungeoneer.tavern.*`.

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Flyway `V38` schema additions (`taverns`, `tavern_members`, reference table extensions, and legacy `HOMEBREW` backfill).

## References

- [homebrew-communities.md](../../../homebrew-communities.md)
- Next in sequence: `taverns-02-homebrew-relocation-and-moderation`
