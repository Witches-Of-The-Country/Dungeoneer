# Tasks: Perf 02 — Backend SQL, Caching & Serialization Optimization

> **Change ID:** `perf-02-backend-sql-and-cache`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** implemented (pending Testcontainers run in Docker-enabled CI)
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] Switch `PlayerCharacterJpaEntity` `abilityScores` and `classProgressions` to `FetchType.LAZY`, add `@EntityGraph` for `findById`, `findByIdAndUserId`, and `findAllByUserIdOrderByUpdatedAtDesc`
- [x] Add single-column `findConcentratingSpellIdById` projection in `SpringDataPlayerCharacterRepository` so `StatusEffectService.computeCombatStateForCharacter` stops loading the full `PlayerCharacter` entity
- [x] Batch-load feats/items (`findAllById`/`ReferenceBatchHelper`) and remove redundant reloads in `InventoryService`, `RestService`, `LevelUpService`, and `ReferenceDataPersistenceAdapter`
- [x] Consolidate `TavernService` (`1 + 2N` -> batch membership + `GROUP BY` collaborator counts) and `TavernHomebrewAuthorizationHelper.resolveAccessibleCatalogTaverns`
- [x] Isolate SRD Caffeine caches (`ref-srd-by-id`) from `HOMEBREW` `@CacheEvict` conditions
- [x] Add Flyway `V43__add_performance_indexes.sql` for `player_character` catalog search & `deleted_at IS NULL`, share `PersistenceJsonMapper`, and precompile regex in `CharacterSheetHydrator`
- [x] Set `spring.jpa.open-in-view=false` and configure HikariCP in `player-character-service` and `auth-service`
- [x] Enforce ownership check in `RerollCharacterService.updateRerollPermission` and map `NoSuchElementException`/`IllegalStateException` in `GlobalExceptionHandler`
- [x] In `auth-service`: add `V3__add_unique_nickname_index.sql` on `users(nickname)`, eliminate extra `findById` on `register` (`User.isNew()`), use lightweight projection (`UserSummaryProjection`) for `/users/summaries`, add `User.rehydrate`, and reuse `MACVerifier`

## Test Tasks

- [x] Run unit & MockMvc test suites (`auth-service`: 57/57 passed + JaCoCo OK; `player-character-service`: 394/394 filtered unit/controller tests passed)
- [x] Add unit test for `RerollCharacterService.updateRerollPermission` IDOR rejection (`shouldRejectUpdateRerollPermissionForNonOwner`) and update `TavernServiceTest` for batch queries
- [ ] Run full Testcontainers integration suite in Docker-enabled CI (`mvn clean verify`)

## Documentation Tasks

- [x] Update `specs/player-character-data-model-delta.md`, `specs/player-character-domain-delta.md`, and `specs/auth-domain-delta.md`

## Review Gate

- [x] All implementation tasks complete
- [ ] All tests passing (pending Docker-enabled Testcontainers run & pre-existing `HomebrewCreationControllerTest`)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
