# Proposal: Performance Optimization for Character Sheet & Item/Shop Catalog

> **Change ID:** `perf-sheet-and-catalog-optimization`
> **Status:** draft
> **Author:** @jaca
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Eliminate CPU and PostgreSQL query bottlenecks identified in `player-character-service` and `dungeoneer-frontend` during character sheet loading, sheet mutations, and Item & Shop Catalog browsing. By removing duplicate JPA/Hibernate queries, batching reference lookups, introducing Caffeine in-memory caching for SRD reference data, adding missing database/search indexes, and gating/caching frontend TanStack Query requests, a single user's interactions will no longer trigger ~72% vCPU spikes on `dungeoneer-character` or ~40% vCPU spikes on `dungeoneer-db`, enabling smooth concurrent multi-user sessions on shared VPS resources.

## Motivation

Live `docker stats` monitoring on the production Cloud VPS 6 (6 shared vCPUs / 12 GB RAM, co-hosted with a modded Minecraft server) revealed that **a single user** navigating a character sheet and opening the Item & Shop Catalog ("Catálogo de Itens & Loja") caused:
- `dungeoneer-character` CPU spikes up to **71.88%** (~0.72 vCPU) when opening the Item & Shop Catalog and **20%–36%** during normal sheet navigation.
- `dungeoneer-db` (PostgreSQL 15) CPU spikes of **24%–40%** during tab switches and catalog loads.
- `dungeoneer-frontend` CPU spikes of **53%–56%** on route changes.

While RAM usage is healthy across all containers (~40% on `player-character-service`, ~8% on `db`, ~13% on `frontend`), these per-user CPU spikes create a concurrency risk when 5+ players and a DM interact simultaneously (e.g., at session start or during combat/shopping).

## Scope

### In Scope
- **`player-character-service` (Persistence & Hydration)**:
  - Eliminate double-querying of `character_items` and `character_feats` in `PlayerCharacterPersistenceAdapter` (`findById`, `findByIdAndUserId`, `findAllByUserIdOrderByUpdatedAtDesc`).
  - Eliminate N+1 queries in `CharacterSheetHydrator`, `CharacterQueryService`, `SpellSlotSyncService`, `InventoryService`, and `StatusEffectService` via batch reference lookups (`findItemsByIds`, `findFeatsByIds`, etc.), single-pass hydration, and read-only transactions (`@Transactional(readOnly = true)`) for queries.
  - Introduce Spring Cache + Caffeine (`spring-boot-starter-cache`, `caffeine`) for immutable/low-churn SRD reference data (`items`, `spells`, `feats`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, `status_effects`), with explicit cache eviction on homebrew writes.
  - Add a Flyway migration verifying/creating missing FK indexes (`character_items`, `character_feats`, `character_notes`) and PostgreSQL `pg_trgm` GIN indexes for catalog text search (`items`, `spells`, `feats`, `archetypes`, `lineages`).
- **`dungeoneer-frontend` (Query Caching & Lazy Fetching)**:
  - Migrate `ItemCatalogModal` from raw `useState`/`useEffect` (`3 × limit=100` calls per open/search) to TanStack Query (`useInfiniteItems` / `useQuery`) with server-side category filtering and caching.
  - Gate modal/tab-only queries (`LevelUpWizardModal`, `SpellsTab` catalog search, `StatusEffectsBar` picker, `useCharacterNotes`) behind `enabled` flags so they only fetch when the modal/tab is opened.
  - Remove redundant `invalidateQueries({ queryKey: ['characters', characterId] })` calls in `lib/api/characters.ts` mutations that already receive and apply the hydrated `CharacterSheetResponse` via `setQueryData`, and fix the mismatched `['character', characterId]` cache key.

### Out of Scope
- Splitting `avatarUrl` base64 storage into object storage (S3/MinIO) — tracked separately if payload size becomes an issue.
- Replacing `spring-cloud-starter-gateway-server-webmvc` with reactive WebFlux in `api-gateway` or caching JWT `MACVerifier` instances unless gateway CPU becomes a measurable bottleneck.
- Changes to `auth-service`, `campaign-service`, or Minecraft server configuration.

## Proposed Solution

### Approach
1. **Fix JPA Entity & Adapter Double-Querying**:
   - In `PlayerCharacterJpaEntity`, stop `toDomain()` from implicitly triggering lazy-loading on `characterItems` and `characterFeats` when the caller intends to load them explicitly or does not need them (e.g., `listCharacters()` summary view). Provide a lightweight summary projection or `toSummaryDomain()` for `findAllByUserIdOrderByUpdatedAtDesc`, and load collections once per `findById` / `findByIdAndUserId` call.
   - Mark `CharacterQueryService.getCharacter` and `listCharacters` as `@Transactional(readOnly = true)` (or separate slot-sync write path only when slots are actually empty).

2. **Batch Reference Lookups & Single-Pass Hydration**:
   - Add batch lookup methods (`findItemsByIds(Collection<UUID>)`, `findFeatsByIds(Collection<UUID>)`, `findArchetypesByIds(Collection<UUID>)`, `findSubclassesByIds(Collection<UUID>)`) to `ReferenceDataRepository` and `ReferenceDataPersistenceAdapter`.
   - Refactor `CharacterSheetHydrator.hydrate()` to collect all referenced IDs up front, fetch in batch, reuse the already-loaded `PlayerCharacter` (avoiding `StatusEffectService`'s extra `characterRepository.findById`), and avoid duplicate `spellSlotRepository` queries with `SpellSlotSyncService`.
   - Refactor `InventoryService` mutations to avoid loading `getCharacter(characterId, userId)` twice per mutation.

3. **Caffeine In-Memory Cache for SRD Reference Data**:
   - Add `spring-boot-starter-cache` and `com.github.ben-manes.caffeine:caffeine` to `player-character-service/backend/pom.xml` (requires user authorization per global rules before dependency addition).
   - Enable `@EnableCaching` on `BackendApplication` with bounded TTL/size (e.g., `maximumSize=2000, expireAfterWrite=15m`) for SRD reference reads (`items`, `spells`, `feats`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, `statusEffects`), evicting only on homebrew create/update/delete.

4. **Database Indexes via Flyway**:
   - Add a new numbered Flyway migration ensuring `character_items(character_id)`, `character_feats(character_id)`, and `character_notes(character_id)` have B-tree indexes, and enabling `pg_trgm` GIN indexes on normalized/searchable catalog columns so `SpringDataItemRepository.findItemsWithCursor` and sibling catalog queries avoid full-table sequential scans.

5. **Frontend Query Gating & Cache Hygiene**:
   - Refactor `ItemCatalogModal` to use TanStack Query (`useQuery` / `useInfiniteItems`) with `staleTime: 5 * 60 * 1000`, server-side `categories` parameter, and single-query scoping instead of 3 parallel `limit=100` calls.
   - Pass `enabled` flags to `useReferenceClasses` in `LevelUpWizardModal` (`enabled: isOpen`), `useStatusEffects` in `StatusEffectsBar` (`enabled: pickerOpen`), `useInfiniteSpells` in `SpellsTab` (`enabled: addModalOpen`), and `useCharacterNotes` (`enabled: activeTab === 'notes'`).
   - In `lib/api/characters.ts`, rely on `queryClient.setQueryData(['characters', characterId], data)` for mutations returning the full `CharacterSheetResponse`, removing the immediate `invalidateQueries` refetch on `['characters', characterId]` and fixing the dead `['character', characterId]` key.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/pom.xml` | Modify | Add `spring-boot-starter-cache` and `caffeine` (pending user approval) |
| `player-character-service/backend/src/main/java/com/dungeoneer/BackendApplication.java` | Modify | Add `@EnableCaching` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PlayerCharacterJpaEntity.java` | Modify | Remove implicit lazy-load in `toDomain()`; add summary mapping |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/PlayerCharacterPersistenceAdapter.java` | Modify | Eliminate duplicate `character_items`/`character_feats` queries and N+1 on list |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/port/out/ReferenceDataRepository.java` | Modify | Add batch `find*ByIds` port methods |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/ReferenceDataPersistenceAdapter.java` | Modify | Implement batch `find*ByIds` and `@Cacheable` on reference lookups |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/ReferenceDataService.java` | Modify | Cache SRD catalog queries and evict on homebrew mutations |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterQueryService.java` | Modify | Use `@Transactional(readOnly = true)` and lightweight list projection |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/CharacterSheetHydrator.java` | Modify | Batch reference fetches; remove duplicate archetype/slot/character lookups |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/SpellSlotSyncService.java` | Modify | Avoid duplicate `resolveEffectiveSpellcastingType` and `character_spell_slots` queries |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/InventoryService.java` | Modify | Avoid double `getCharacter()` load per mutation |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/application/service/StatusEffectService.java` | Modify | Accept `concentratingSpellId` or `PlayerCharacter` to skip redundant `findById` |
| `player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/adapter/out/persistence/SpringDataItemRepository.java` | Modify | Align catalog query with indexed search/category filters |
| `player-character-service/backend/src/main/resources/db/migration/V38__performance_indexes.sql` | Create | Add missing FK indexes and `pg_trgm` GIN indexes for catalog search |
| `dungeoneer-frontend/app/characters/[id]/page.tsx` | Modify | Gate `useCharacterNotes` by active tab; pass `isOpen` to `LevelUpWizardModal` |
| `dungeoneer-frontend/components/character-sheet/level-up-wizard-modal.tsx` | Modify | Gate `useReferenceClasses` with `enabled: isOpen` |
| `dungeoneer-frontend/components/character-sheet/status-effects-bar.tsx` | Modify | Gate `useStatusEffects` with `enabled: pickerOpen` |
| `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` | Modify | Gate `useInfiniteSpells` with `enabled: addModalOpen` and debounce search |
| `dungeoneer-frontend/components/character-sheet/item-catalog-modal.tsx` | Modify | Replace 3 raw `fetchItems(limit=100)` calls with cached TanStack Query + server category filter |
| `dungeoneer-frontend/lib/api/characters.ts` | Modify | Remove redundant `invalidateQueries` after `setQueryData`; fix `['character', id]` typo |

### Data Model Changes (if applicable)
- New Flyway migration `V38__performance_indexes.sql` adding `CREATE INDEX IF NOT EXISTS` on FK columns (`character_items(character_id)`, `character_feats(character_id)`, `character_notes(character_id)`) and `pg_trgm` GIN indexes on searchable text columns for `items` (and sibling reference tables where applicable). No table schema or API contract breaking changes.

## Acceptance Criteria

- [ ] **Given** a character with 20 inventory items and 5 feats **When** `GET /api/characters/{id}` is called **Then** `character_items` and `character_feats` are each queried at most once, and reference items/feats are resolved in batch (or from Caffeine cache) rather than 1 query per row.
- [ ] **Given** a user with 5 characters **When** `GET /api/characters` is called **Then** Hibernate does not lazy-load `character_items`, `character_feats`, or `ability_scores` for the summary list.
- [ ] **Given** warm Caffeine cache on `player-character-service` **When** two users open the Item & Shop Catalog or query SRD reference endpoints within the TTL **Then** SRD reference data is served from memory without querying PostgreSQL.
- [ ] **Given** a character sheet page is loaded on the `"Resumo"` tab **When** the user has not opened `"Notas"`, `"Magias"`, or `"Level Up"` **Then** the frontend does not fire `GET /api/characters/{id}/notes`, `GET /api/reference/classes`, `GET /api/reference/spells`, or `GET /api/reference/status-effects`.
- [ ] **Given** a user opens `ItemCatalogModal`, closes it, and reopens it within 5 minutes **When** the modal reopens with the same search/category **Then** items are served from TanStack Query cache with zero redundant network requests.
- [ ] **Given** a user performs a character sheet mutation (e.g., HP update, inventory update, rest) **When** the mutation succeeds and returns `CharacterSheetResponse` **Then** the frontend updates `['characters', characterId]` via `setQueryData` without triggering an immediate redundant `GET /api/characters/{id}`.

## Defensive Security & Validation Considerations

### Input Validation
- Catalog search query (`q`) and `categories` filter parameters continue to be passed as bound JPA parameters (`:q`, `:categories`) — no string concatenation in SQL.

### Secret Isolation
- N/A — this change does not introduce credentials, tokens, or new environment secrets.

### Authorization & Authentication Impact
- Caffeine cache keys for reference endpoints that support `ownerId` (homebrew items/spells/feats/classes/lineages) MUST include `ownerId` (or cache only `owner_id IS NULL` SRD entries globally and scope homebrew queries per `ownerId`) so one user's private homebrew data is never leaked to another user.
- `CharacterQueryService` and `InventoryService` continue to enforce `userId` ownership checks on every character lookup and mutation.

### Other Security Risks
- Cache size must be bounded (`maximumSize`) with TTL (`expireAfterWrite`) in Caffeine to prevent unbounded heap growth / memory exhaustion under adversarial query parameters.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Load character sheet with items, feats, and spells | Integration (`player-character-service`) | Full `CharacterSheetResponse` returned with bounded query count (no N+1) |
| TP-02 | List characters summary (`GET /api/characters`) | Integration | Summary DTOs returned without loading items/feats |
| TP-03 | Repeated SRD item catalog / reference lookup | Integration / Unit | Second call hits Caffeine cache without hitting repository |
| TP-04 | Open `ItemCatalogModal` and switch categories | Frontend Unit (Vitest) | Uses cached TanStack Query and passes category filter |
| TP-05 | Character mutation updates cache without extra GET | Frontend Unit (Vitest) | `setQueryData` updates sheet; no extra `GET /api/characters/{id}` fired |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | User A creates homebrew item; User B queries catalog | Integration | Cache isolation prevents User B from seeing User A's private homebrew |
| TE-02 | Homebrew item updated/deleted | Integration | Cache evicted so subsequent read reflects updated item |
| TE-03 | Character with 0 items, 0 feats, non-caster class | Unit / Integration | Empty collections handled cleanly without SQL `IN ()` syntax error |
| TE-04 | `LevelUpWizardModal` and `SpellsTab` modal closed on mount | Frontend Unit (Vitest) | Reference queries remain disabled (`enabled: false`) until opened |

### Test Commands
- **Backend tests:** `mvn clean test` (in `player-character-service/backend`)
- **Frontend tests:** `npm test` (in `dungeoneer-frontend`)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Stale cache after homebrew creation/edit | Med | Med | Evict relevant cache entries on homebrew write mutations and keep TTL short (e.g., 15 min) |
| Cross-user homebrew leakage in shared cache | Low | High | Never share cache keys across `ownerId`; scope cache keys by `(ruleset, ownerId)` or cache SRD-only (`owner_id IS NULL`) |
| `pg_trgm` extension unavailable or requires superuser in PostgreSQL | Low | Med | Verify `CREATE EXTENSION IF NOT EXISTS pg_trgm` works on `postgres:15-alpine` in Testcontainers; fallback to standard B-tree/GIN if restricted |
| SQL `IN (:ids)` error on empty collection | Med | Med | Guard batch `find*ByIds` methods with early `if (ids.isEmpty()) return Map.of();` |

## Specification Changes & Delta Stubs

### `specs/player-character-domain-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
- **Summary of Updates:** Document batch reference hydration, Caffeine caching strategy with `ownerId` isolation, and read-only transaction boundaries.

### `specs/player-character-data-model-delta.md`
- **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
- **Summary of Updates:** Document JPA fetch strategy rules (no implicit lazy-load in `toDomain()`) and Flyway `V37` performance indexes.

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document modal/tab-gated TanStack Query fetching, `ItemCatalogModal` query caching, and `setQueryData`-first mutation cache updates.

## References

- [player-character-domain.md](file:///D:/Projects/Dungeoneer/openspec/specs/player-character-domain.md)
- [player-character-data-model.md](file:///D:/Projects/Dungeoneer/openspec/specs/player-character-data-model.md)
- [frontend-web-app.md](file:///D:/Projects/Dungeoneer/openspec/specs/frontend-web-app.md)
