# Proposal: Perf 02 — Backend SQL, Caching & Serialization Optimization

> **Change ID:** `perf-02-backend-sql-and-cache`
> **Status:** draft
> **Author:** @antigravity (via QA Performance Assessment)
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Eliminate SQL round-trip amplification (15–30+ queries per action), `FetchType.EAGER` N+1 loading, redundant character re-fetches, Caffeine SRD cache bypasses/evictions, unindexed catalog text scans, `open-in-view=true` connection pinning, and IDOR/avatar-BLOB bottlenecks across `player-character-service` and `auth-service`.

## Motivation

In local runs, sub-millisecond localhost DB RTT masks heavy query amplification. On a VPS with virtualized disk/network and shared PostgreSQL, these patterns directly cause >1000ms–2000ms delays per user action:
- `PlayerCharacterJpaEntity` eagerly loads `abilityScores` and `classProgressions` (`1 + 2N` in `listCharacters`), `save()` performs an extra `findById` + `merge()`, and `StatusEffectService.computeCombatStateForCharacter()` re-fetches the character on every sheet hydration.
- `InventoryService`, `RestService`, `LevelUpService`, `ReferenceDataPersistenceAdapter`, and `TavernService` execute N+1 loops and redundant reloads.
- `CharacterSheetHydrator` and character services bypass `ReferenceDataService`'s Caffeine caches, while homebrew saves run `@CacheEvict(..., allEntries = true)` wiping official SRD caches.
- Catalog searches (`translate(lower(coalesce(...))) LIKE '%...%'`) bypass B-Tree/GIN indexes.
- `auth-service` eagerly loads and re-validates 700 KB base64 `avatar_url` strings on every read, lacks a `UNIQUE` index on `users.nickname`, and runs an extra `findById` during user registration.
- `RerollCharacterService.updateRerollPermission` lacks ownership/DM authorization (IDOR).

## Scope

### In Scope
- **`player-character-service` Persistence & Hydration:**
  - Switch `PlayerCharacterJpaEntity` associations (`abilityScores`, `classProgressions`) to `FetchType.LAZY`; use `@EntityGraph` / `JOIN FETCH` for sheet reads and lightweight projections for `listCharacters`.
  - Pass `concentratingSpellId` directly into `StatusEffectService.computeCombatState(...)` instead of calling `characterRepository.findById()` during hydration.
  - Batch-load items/feats (`findAllById` / `saveAll`) and eliminate redundant `getCharacter` / `findItemsByCharacterId` reloads in `InventoryService`, `RestService`, `LevelUpService`, and `ReferenceDataPersistenceAdapter`.
  - Consolidate `TavernService` (`listPublicTaverns` / `listMyTaverns`) and `TavernHomebrewService` queries with `GROUP BY` / batching / pagination.
  - Route SRD lookups in `CharacterSheetHydrator` and character services through a dedicated SRD cache layer and stop evicting SRD caches on `Ruleset.HOMEBREW` / Tavern mutations.
  - Align PostgreSQL indexes (Flyway migration) for catalog search and `WHERE deleted_at IS NULL`, share a single `ObjectMapper`, and precompile regex patterns.
  - Enforce ownership/DM authorization in `RerollCharacterService.updateRerollPermission` and map `NoSuchElementException`/`IllegalStateException` cleanly in `GlobalExceptionHandler`.
- **`auth-service` Persistence & Avatar/Index Tuning:**
  - Add Flyway migration for `UNIQUE` index on `users(nickname)`.
  - Eliminate redundant `findById` inside `UserPersistenceAdapter.save()` on new user registration.
  - Use lightweight projections (excluding `avatar_url` BLOB or caching binary avatar endpoints) on `/users/summaries` and skip full-string re-validation on trusted DB rehydration.
  - Reuse a single `MACVerifier` instance in `JwtTokenProviderAdapter`.
- **JPA & HikariCP:** Set `spring.jpa.open-in-view=false` and configure HikariCP + Hibernate batching in `application.yml` / `application.properties`.

### Out of Scope
- `api-gateway` HTTP pooling, CORS, and container/Docker changes (covered by `perf-01-vps-infra-and-gateway`).
- Frontend React Query, modal fan-out, and optimistic UI changes (covered by `perf-03-frontend-ux-and-dedup`).

## Proposed Solution

### Approach
1. **Lazy Associations & In-Memory Hydration:** Convert `PlayerCharacterJpaEntity` eager relationships to `LAZY`, load full sheets with a single `@EntityGraph`/`JOIN FETCH` query, and pass the already-loaded `PlayerCharacter` state (including `concentratingSpellId`) to `CharacterSheetHydrator` and `StatusEffectService`.
2. **Batching & Cache Preservation:** Add `findAllById` batch ports for feats/items, refactor `InventoryService`, `RestService`, and `LevelUpService` to fetch once and batch-save, and split SRD caching from `HOMEBREW` cache eviction so official SRD data stays warm in Caffeine.
3. **Database Indexes & `auth-service` Cleanup:** Add targeted Flyway migrations for `player_character` catalog search indexes and `auth-service` `users(nickname)` unique index; set `open-in-view=false` and tune HikariCP defaults in both services.
4. **Security & Error Mapping:** Add ownership verification in `RerollCharacterService.updateRerollPermission` and replace unmapped `NoSuchElementException`/`IllegalStateException` with domain exceptions returning 404/409/422 `ProblemDetail`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PlayerCharacterJpaEntity.java` | Modify | Switch `abilityScores` and `classProgressions` from `FetchType.EAGER` to `FetchType.LAZY` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataPlayerCharacterRepository.java` | Modify | Add `@EntityGraph`/`JOIN FETCH` for sheet loads and lightweight projection for `listCharacters` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PlayerCharacterPersistenceAdapter.java` | Modify | Wire sheet fetch-join, summary projection, and batch `saveAll` for items/feats |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/out/PlayerCharacterRepositoryPort.java` | Modify | Expose batch save / summary projection port methods |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterQueryService.java` | Modify | Use lightweight projection in `listCharacters` and cached SRD lookups |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/StatusEffectService.java` | Modify | Accept `concentratingSpellId` directly to avoid `characterRepository.findById()` re-fetch |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterSheetHydrator.java` | Modify | Pass `concentratingSpellId`, use cached SRD layer, precompile weapon dice suffix regex `Pattern` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/InventoryService.java` | Modify | Batch-load `Item`s (`findItemsByIds`), reuse in-memory state, batch-save |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/RestService.java` | Modify | Batch-load feats/items, batch-save via `saveAll`, drop redundant `getCharacter` reload |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/LevelUpService.java` | Modify | Batch-load feats, reuse loaded feats across checks, batch-save, drop redundant reload |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/ReferenceDataPersistenceAdapter.java` | Modify | Batch-load feats via `findAllById`; stop evicting SRD caches on `HOMEBREW` saves |
| `player-character-service/backend/src/main/java/com/dungeoneer/core/config/CacheConfig.java` | Modify | Size Caffeine caches proportionally and isolate SRD by-ID caches |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/ReferenceDataService.java` | Modify | Expose cached SRD lookup layer for hydrator and character services |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CreateCharacterService.java` | Modify | Route SRD lookups through cached SRD layer |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/SpellSlotSyncService.java` | Modify | Route SRD lookups through cached SRD layer |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/application/service/TavernService.java` | Modify | Replace `1 + 2N` queries with batch membership + `GROUP BY` counts and pagination |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/adapter/in/web/TavernController.java` | Modify | Add pagination params for `/api/taverns` and `/api/taverns/my` (plus port/adapter updates) |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/adapter/out/persistence/SpringDataTavernMemberRepository.java` | Modify | Add batch `findByTavernIdInAndUserId` and `GROUP BY` collaborator counts (plus port/adapter) |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/application/service/TavernHomebrewService.java` | Modify | Consolidate 8-query `listPendingQueue` and `queryCatalog` |
| `player-character-service/backend/src/main/java/com/dungeoneer/tavern/application/service/TavernHomebrewAuthorizationHelper.java` | Modify | Batch-check `resolveAccessibleCatalogTaverns` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PersistenceJsonMapper.java` | Create | Shared thread-safe `ObjectMapper` for `SpellJpaEntity`, `FeatJpaEntity`, `ItemJpaEntity` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpellJpaEntity.java` | Modify | Use `PersistenceJsonMapper` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/FeatJpaEntity.java` | Modify | Use `PersistenceJsonMapper` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/ItemJpaEntity.java` | Modify | Use `PersistenceJsonMapper` |
| `player-character-service/backend/src/main/resources/application.yml` | Modify | Set `spring.jpa.open-in-view: false` and HikariCP tuning |
| `player-character-service/backend/src/main/resources/db/migration/V<next>__add_performance_indexes.sql` | Create | Catalog search expression/partial indexes (`deleted_at IS NULL`) |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/RerollCharacterService.java` | Modify | Enforce ownership / DM authorization in `updateRerollPermission` |
| `player-character-service/backend/src/main/java/com/dungeoneer/core/web/GlobalExceptionHandler.java` | Modify | Map `NoSuchElementException` (404) and `IllegalStateException` (409) to `ProblemDetail` |
| `auth-service/backend/src/main/resources/db/migration/V<next>__add_unique_nickname_index.sql` | Create | Add `UNIQUE` index on `users(nickname)` |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/out/persistence/UserJpaEntity.java` | Modify | Align `nickname` unique column and `Persistable` insert behavior |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/out/persistence/UserPersistenceAdapter.java` | Modify | Skip extra `findById` on new registration; add lightweight summary projection |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/out/persistence/UserRepository.java` | Modify | Add lightweight projection (`id`, `nickname` without `avatar_url`) for summaries |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/application/service/AuthService.java` | Modify | Use lightweight summary projection in `getUserSummaries` |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/out/persistence/UserMapper.java` | Modify | Use `User.rehydrate(...)` on DB reads |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/domain/model/User.java` | Modify | Add `rehydrate(...)` skipping full-string avatar/regex scans on trusted DB rows |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/out/security/JwtTokenProviderAdapter.java` | Modify | Reuse single `MACVerifier` initialized in `@PostConstruct init()` |
| `auth-service/backend/src/main/resources/application.properties` | Modify | Set `spring.jpa.open-in-view=false` and HikariCP tuning |

### Data Model Changes (if applicable)
- New Flyway migration in `player-character-service`: expression/partial indexes for catalog search and `deleted_at IS NULL`.
- New Flyway migration in `auth-service`: `UNIQUE` index on `users (nickname)`.

## Acceptance Criteria

- [ ] **Given** a character sheet is loaded (`GET /api/characters/{id}`) or mutated (`POST/PATCH /items`, `/rest`, `/level-up`) **When** Hibernate executes SQL **Then** `StatusEffectService` does not issue a duplicate `PlayerCharacter` `SELECT`, `abilityScores`/`classProgressions` are not N+1 loaded, and items/feats are batch-fetched via `IN (...)` instead of per-ID loops.
- [ ] **Given** a Tavern homebrew item/spell/feat is created or moderated **When** cache eviction runs **Then** official `SRD_2014` and `SRD_2024` Caffeine caches remain populated (`allEntries = true` is not triggered on SRD caches).
- [ ] **Given** `GET /api/characters` or `GET /api/taverns` is called with N items **When** the query executes **Then** SQL query count is O(1) (constant, not `1 + 2N`).
- [ ] **Given** `spring.jpa.open-in-view` is `false` **When** controllers serialize DTOs **Then** no `LazyInitializationException` occurs and DB connections are released immediately after the service transaction commits.
- [ ] **Given** a user attempts `PATCH /api/characters/{id}/reroll-permission` for another user's character without ownership/DM authority **When** `RerollCharacterService` executes **Then** access is denied (`403`/`404`).
- [ ] **Given** a new user registers in `auth-service` **When** `AuthService.register` persists the user **Then** `users(nickname)` uniqueness is enforced by DB index and `save()` issues an `INSERT` without a preceding `SELECT ... WHERE id = ?`.

## Defensive Security & Validation Considerations

### Input Validation
- Catalog search queries and pagination cursors remain parameterized via Spring Data JPA / JPQL (no string concatenation in SQL).

### Secret Isolation
- No secrets are touched or logged in persistence/service layers.

### Authorization & Authentication Impact
- Fixes IDOR in `RerollCharacterService.updateRerollPermission` by enforcing character ownership / DM authorization.

### Other Security Risks
- Unmapped `NoSuchElementException`/`IllegalStateException` mapped to clean `ProblemDetail` responses without leaking stack traces.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Load and mutate character sheet (`items`, `rest`, `level-up`) with `open-in-view=false` | Integration (Testcontainers) | Correct domain state & zero `LazyInitializationException` |
| TP-02 | SRD cache hit after homebrew mutation | Unit / Integration | SRD Caffeine cache entries remain cached |
| TP-03 | `auth-service` registration & `/users/summaries` projection | Integration (Testcontainers) | Single `INSERT` on register; summaries returned accurately |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Non-owner calls `updateRerollPermission` | Unit / MockMvc | Access denied (`403`/`404`) |
| TE-02 | Concurrent registration with duplicate `nickname` | Integration (Testcontainers) | DB unique constraint catches race and maps to `409 Conflict` |
| TE-03 | Missing item/feat during `InventoryService`/`RestService` | Unit / MockMvc | Returns `404`/`422` `ProblemDetail` instead of `500` |

### Test Commands
- **Run tests:** `mvn clean verify` (using global `mvn` in `player-character-service/backend` and `auth-service/backend`)
- **Coverage check:** `mvn clean verify` (JaCoCo `>= 0.80` line coverage gate)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Switching `EAGER` -> `LAZY` triggers `LazyInitializationException` in unmigrated callers | Med | High | Audit all `findById` / `findAll` callers and cover with Testcontainers integration tests with `open-in-view=false` |
| Duplicate `nickname` rows in existing prod DB fail `UNIQUE` index migration | Low | High | Check/deduplicate or handle cleanly in Flyway pre-check if needed |

## Specification Changes & Delta Stubs

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Document new catalog/partial performance indexes and lazy-loading/projection patterns.

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Document ownership enforcement on reroll permission and SRD vs Homebrew cache separation.

## References

- `openspec/specs/player-character-domain.md`
- `openspec/specs/player-character-data-model.md`
- `openspec/specs/sdd-stack-contract.md`
