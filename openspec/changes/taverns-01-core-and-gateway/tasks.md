# Tasks: Taverns 01 — Core Domain, Data Model & Gateway Perimeter

> **Change ID:** `taverns-01-core-and-gateway`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** completed
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] **Gateway:** Update `api-gateway` JWT filter to strip inbound `X-User-Id`/`X-User-Roles` and inject verified `X-User-Roles` from JWT claims alongside `X-User-Id`
- [x] **Gateway:** Add `/api/taverns/**` route to `player-character-service` in `api-gateway` config
- [x] **Database (Flyway `V41`):** Create `V41__add_taverns_and_homebrew_moderation.sql` (`taverns`, `tavern_members`, reference table columns `tavern_id`/`moderation_status`/`module_tag`/`deleted_at` across all 8 tables including `backgrounds`, indexes, and legacy `HOMEBREW` backfill)
- [x] **Domain (`com.dungeoneer.tavern.domain`):** Implement pure domain classes (`Tavern`, `TavernMember`, `TavernRole`, `TavernVisibility`, `MembershipStatus`, `ModerationStatus`) and domain exceptions with zero framework imports
- [x] **Application (`com.dungeoneer.tavern.application`):** Implement inbound/outbound ports, Jakarta-validated DTOs, `TavernService` (CRUD, `MESTRE` creation gate, `toggle-dm` retention, soft-delete), and `TavernMembershipService` (join requests for `PUBLIC`/`PRIVATE`, approval/rejection, 100-collaborator cap, `WAITER` promote/demote, leave/remove)
- [x] **Persistence (`com.dungeoneer.tavern.adapter.out.persistence`):** Implement JPA entities, Spring Data repositories, pessimistic locking on collaborator approval, and `TavernPersistenceAdapter` / `TavernMemberPersistenceAdapter`
- [x] **Web (`com.dungeoneer.tavern.adapter.in.web` & `GlobalExceptionHandler`):** Implement `/api/taverns/**` REST controllers, OpenAPI annotations, and RFC 7807 `ProblemDetail` exception mappings

## Test Tasks

- [x] **Gateway Tests:** Unit/integration tests verifying `/api/taverns/**` routing, `X-User-Roles` forwarding, and stripping of spoofed client headers
- [x] **Domain Unit Tests:** JUnit 5 tests for all Tavern invariants (`MESTRE` gate, 100-collaborator cap, `WAITER` cannot delete Tavern, `PENDING` required on `PUBLIC` Taverns, `toggle-dm` retention)
- [x] **API Tests (MockMvc):** Controller tests covering `201`, `200`, `204`, `400`, `403`, `404`, `422` RFC 7807 `ProblemDetail` responses
- [x] **Integration Tests (Testcontainers PostgreSQL):** Verify Flyway `V41` migration, legacy `HOMEBREW` UUID preservation, soft-delete filtering, and collaborator cap enforcement
- [x] **Coverage Check:** Run `mvn clean verify` and confirm JaCoCo >= 80% line coverage on domain + application layers

## Documentation Tasks

- [x] Verify OpenAPI / Swagger annotations for all `/api/taverns/**` endpoints
- [x] Review delta specs (`homebrew-communities-domain.md`, `system-architecture-delta.md`, `player-character-data-model-delta.md`) match implementation

## Review Gate

- [x] All implementation tasks complete
- [x] All tests passing (`mvn clean verify`)
- [x] Proposal acceptance criteria verified
- [x] Ready for `sdd-spec-archive`
