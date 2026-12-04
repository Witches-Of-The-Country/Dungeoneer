# Tasks: Performance Optimization for Character Sheet & Item/Shop Catalog

> **Change ID:** `perf-sheet-and-catalog-optimization`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

### Backend (`player-character-service`)
- [x] Request user authorization and add `spring-boot-starter-cache` + `caffeine` to `player-character-service/backend/pom.xml`, then enable `@EnableCaching` with bounded TTL/size in `BackendApplication.java`
- [x] Fix `PlayerCharacterJpaEntity.toDomain()` and `PlayerCharacterPersistenceAdapter` (`findById`, `findByIdAndUserId`, `findAllByUserIdOrderByUpdatedAtDesc`) to eliminate duplicate `character_items`/`character_feats` queries and lazy-load N+1s on character listing
- [x] Add batch lookup methods (`findItemsByIds`, `findFeatsByIds`, `findArchetypesByIds`, `findSubclassesByIds`) to `ReferenceDataRepository` and `ReferenceDataPersistenceAdapter` with empty-collection guards
- [x] Refactor `CharacterSheetHydrator`, `CharacterQueryService`, `SpellSlotSyncService`, `InventoryService`, and `StatusEffectService` to use batch lookups, `@Transactional(readOnly = true)` for reads, and single-pass hydration
- [x] Add `@Cacheable` / `@CacheEvict` on SRD reference lookups in `ReferenceDataService` / `ReferenceDataPersistenceAdapter` with `ownerId`-safe cache keys
- [x] Create Flyway migration `V38__performance_indexes.sql` adding missing FK indexes (`character_items`, `character_feats`, `character_notes`) and `pg_trgm` GIN search indexes for catalog queries

### Frontend (`dungeoneer-frontend`)
- [x] Refactor `ItemCatalogModal` to use TanStack Query (`useQuery` / `useInfiniteItems`) with caching and server-side category filtering instead of 3 parallel `fetchItems(limit=100)` calls
- [x] Gate `LevelUpWizardModal` (`useReferenceClasses`), `StatusEffectsBar` (`useStatusEffects`), `SpellsTab` (`useInfiniteSpells` + debounced search), and `useCharacterNotes` so they only fetch when their modal/tab is active
- [x] Update `lib/api/characters.ts` mutations to rely on `setQueryData(['characters', characterId], data)` without redundant `invalidateQueries` refetches, and fix the `['character', characterId]` cache key typo

## Test Tasks

- [x] Add backend unit/integration tests for batch reference lookups (including empty ID sets), single-query character loading, and Caffeine cache hit/eviction + `ownerId` isolation
- [ ] Run `mvn clean test` in `player-character-service/backend` and verify all tests pass with >=80% coverage
- [x] Add frontend Vitest tests for `ItemCatalogModal` caching, modal/tab-gated queries, and mutation cache updates without redundant `GET` calls
- [ ] Run `npm test` in `dungeoneer-frontend` and verify all tests pass

## Documentation Tasks

- [ ] Update delta specs in `openspec/changes/perf-sheet-and-catalog-optimization/specs/` with final implementation details if any contract changes during implementation

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
