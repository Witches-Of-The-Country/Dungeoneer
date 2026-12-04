# Tasks: Taverns 01 — Core Domain, Data Model & Gateway Perimeter

> **Change ID:** `taverns-01-core-and-gateway`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] **Gateway:** Update `api-gateway` JWT filter to strip inbound `X-User-Id`/`X-User-Roles` and inject verified `X-User-Roles` from JWT claims alongside `X-User-Id`
- [ ] **Gateway:** Add `/api/taverns/**` route to `player-character-service` in `api-gateway` config
- [ ] **Database (Flyway `V38`):** Create `V38__add_taverns_and_homebrew_moderation.sql` (`taverns`, `tavern_members`, reference table columns `tavern_id`/`moderation_status`/`module_tag`/`deleted_at` across all 8 tables including `backgrounds`, indexes, and legacy `HOMEBREW` backfill)
- [ ] **Domain (`com.dungeoneer.tavern.domain`):** Implement pure domain classes (`Tavern`, `TavernMember`, `TavernRole`, `TavernVisibility`, `MembershipStatus`, `ModerationStatus`) and domain exceptions with zero framework imports
- [ ] **Application (`com.dungeoneer.tavern.application`):** Implement inbound/outbound ports, Jakarta-validated DTOs, `TavernService` (CRUD, `MESTRE` creation gate, `toggle-dm` retention, soft-delete), and `TavernMembershipService` (join requests for `PUBLIC`/`PRIVATE`, approval/rejection, 100-collaborator cap, `Garçom` promote/demote, leave/remove)
- [ ] **Persistence (`com.dungeoneer.tavern.adapter.out.persistence`):** Implement JPA entities, Spring Data repositories, pessimistic locking on collaborator approval, and `TavernPersistenceAdapter`
- [ ] **Web (`com.dungeoneer.tavern.adapter.in.web` & `GlobalExceptionHandler`):** Implement `/api/taverns/**` REST controllers, OpenAPI annotations, and RFC 7807 `ProblemDetail` exception mappings

## Test Tasks

- [ ] **Gateway Tests:** Unit/integration tests verifying `/api/taverns/**` routing, `X-User-Roles` forwarding, and stripping of spoofed client headers
- [ ] **Domain Unit Tests:** JUnit 5 tests for all Tavern invariants (`MESTRE` gate, 100-collaborator cap, `GARCOM` cannot delete Tavern, `PENDING` required on `PUBLIC` Taverns, `toggle-dm` retention)
- [ ] **API Tests (MockMvc):** Controller tests covering `201`, `200`, `204`, `400`, `403`, `404`, `422` RFC 7807 `ProblemDetail` responses
- [ ] **Integration Tests (Testcontainers PostgreSQL):** Verify Flyway `V38` migration, legacy `HOMEBREW` UUID preservation, soft-delete filtering, and collaborator cap enforcement
- [ ] **Coverage Check:** Run `mvn clean verify` and confirm JaCoCo >= 80% line coverage on domain + application layers

## Documentation Tasks

- [ ] Verify OpenAPI / Swagger annotations for all `/api/taverns/**` endpoints
- [ ] Review delta specs (`homebrew-communities-domain.md`, `system-architecture-delta.md`, `player-character-data-model-delta.md`) match implementation

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing (`mvn clean verify`)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
