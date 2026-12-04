# Tasks: Taverns 02 — Homebrew Relocation, Moderation & Modular Queries

> **Change ID:** `taverns-02-homebrew-relocation-and-moderation`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** completed
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] **Domain Models:** Add `tavernId`, `moderationStatus`, `moduleTag`, and `deletedAt` to `Spell`, `Feat`, `Item`, `Archetype`, `Subclass`, `Lineage`, and `StatusEffect` (zero framework imports)
- [x] **Persistence (`*JpaEntity` & `SpringData*Repository`):** Map `V41` columns; split queries into official SRD-only (`SRD_2014`/`SRD_2024`, `deleted_at IS NULL`) vs Tavern-scoped / multi-Tavern modular queries (`tavern_id`, `moderation_status`, `module_tag`, `deleted_at IS NULL`)
- [x] **Encyclopedia Segregation:** Update `ReferenceDataService`, `ReferenceDataController`, and `StatusEffectReferenceController` so `/api/reference/*` serves official SRD only (no `HOMEBREW` leakage)
- [x] **Homebrew Service & Moderation:** Implement `TavernHomebrewService` + `TavernHomebrewAuthorizationHelper` for all 7 categories under Tavern governance (`BARKEEPER`/`WAITER` direct publish & approve/reject; `DRUNKARD` `PENDING` on create AND on edit of `PUBLISHED` entries; `DRUNKARD` author-only edit/soft-delete; anti-IDOR `entry.tavernId == path.tavernId`)
- [x] **REST Controller (`TavernHomebrewController`):** Expose `/api/taverns/{tavernId}/homebrew/{spells|feats|items|archetypes|subclasses|lineages|status-effects}`, `/pending`, `/{id}/approve`, `/{id}/reject`, and modular multi-Tavern catalog query endpoints for non-member consumption of `PUBLIC` Taverns
- [x] **Character Sheet & Creation Guards:** Update `CreateCharacterService`, `LevelUpService`, `GrimoireService`, `InventoryService`, and `StatusEffectService` via `HomebrewAttachmentGuard` to validate `PUBLISHED` + accessible Tavern on new attachments while preserving hydration of soft-deleted UUIDs

## Test Tasks

- [x] **Unit Tests:** JUnit 5 tests for `TavernHomebrewService` moderation state machine (submit, approve, reject, `DRUNKARD` re-moderation on `PUBLISHED` edit, author-only enforcement, cross-tavern IDOR, soft-delete)
- [x] **API Tests (MockMvc):** Verify `/api/reference/*` excludes `HOMEBREW` and `/api/taverns/{id}/homebrew/**` returns proper RFC 7807 `ProblemDetail` codes (`201`, `200`, `204`, `403`, `404`, `422`)
- [x] **Integration Tests (Testcontainers PostgreSQL):** Verify modular filtering by `moduleTag` + multi-Tavern queries, `PRIVATE` Tavern read protection, and `CharacterSheetHydrator` resilience after soft-delete
- [x] **Coverage Check:** Run `mvn verify` and confirm JaCoCo >= 80% line coverage on domain + application layers

## Documentation Tasks

- [x] Verify OpenAPI / Swagger annotations for all `/api/taverns/{tavernId}/homebrew/**` endpoints
- [x] Review delta specs (`player-character-domain-delta.md`, `campaign-domain-delta.md`) match implementation

## Review Gate

- [x] All implementation tasks complete
- [x] All tests passing (`mvn verify -Dtest="com.dungeoneer.tavern.**,ReferenceDataControllerTest"`)
- [x] Proposal acceptance criteria verified
- [x] Ready for `sdd-spec-archive`
