# Tasks: Taverns 02 — Homebrew Relocation, Moderation & Modular Queries

> **Change ID:** `taverns-02-homebrew-relocation-and-moderation`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] **Domain Models:** Add `tavernId`, `moderationStatus`, `moduleTag`, and `deletedAt` to `Spell`, `Feat`, `Item`, `Archetype`, `Subclass`, `Lineage`, and `StatusEffect` (zero framework imports)
- [ ] **Persistence (`*JpaEntity` & `SpringData*Repository`):** Map new `V38` columns; split queries into official SRD-only (`SRD_2014`/`SRD_2024`, `deleted_at IS NULL`) vs Tavern-scoped / multi-Tavern modular queries (`tavern_id`, `moderation_status`, `module_tag`, `deleted_at IS NULL`)
- [ ] **Encyclopedia Segregation:** Update `ReferenceDataService`, `ReferenceDataController`, and `StatusEffectReferenceController` so `/api/reference/*` serves official SRD only (no `HOMEBREW` leakage)
- [ ] **Homebrew Service & Moderation:** Refactor `HomebrewService` for all 7 categories under Tavern governance (`TABERNEIRO`/`GARCOM` direct publish & approve/reject; `BEBUM` `PENDING_APPROVAL` on create AND on edit of `PUBLISHED` entries; `BEBUM` author-only edit/soft-delete; anti-IDOR `entry.tavernId == path.tavernId`)
- [ ] **REST Controller (`TavernHomebrewController`):** Expose `/api/taverns/{tavernId}/homebrew/{spells|feats|items|archetypes|subclasses|lineages|status-effects}`, `/pending`, `/{id}/approve`, `/{id}/reject`, and modular multi-Tavern catalog query endpoints for non-member consumption of `PUBLIC` Taverns
- [ ] **Character Sheet & Creation Guards:** Update `CreateCharacterService`, `LevelUpService`, `CharacterSheetHydrator`, `GrimoireService`, and `InventoryService` to validate `PUBLISHED` + accessible Tavern on new attachments while preserving hydration of soft-deleted UUIDs

## Test Tasks

- [ ] **Unit Tests:** JUnit 5 tests for `HomebrewService` moderation state machine (submit, approve, reject, `Bebum` re-moderation on `PUBLISHED` edit, author-only enforcement, cross-tavern IDOR, soft-delete)
- [ ] **API Tests (MockMvc):** Verify `/api/reference/*` excludes `HOMEBREW` and `/api/taverns/{id}/homebrew/**` returns proper RFC 7807 `ProblemDetail` codes (`201`, `200`, `204`, `403`, `404`, `422`)
- [ ] **Integration Tests (Testcontainers PostgreSQL):** Verify modular filtering by `moduleTag` + multi-Tavern queries, `PRIVATE` Tavern read protection, and `CharacterSheetHydrator` resilience after soft-delete
- [ ] **Coverage Check:** Run `mvn clean verify` and confirm JaCoCo >= 80% line coverage on domain + application layers

## Documentation Tasks

- [ ] Verify OpenAPI / Swagger annotations for all `/api/taverns/{tavernId}/homebrew/**` endpoints
- [ ] Review delta specs (`player-character-domain-delta.md`, `campaign-domain-delta.md`) match implementation

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing (`mvn clean verify`)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
