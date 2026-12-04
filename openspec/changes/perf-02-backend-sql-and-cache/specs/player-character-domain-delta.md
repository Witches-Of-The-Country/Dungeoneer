# Delta Spec: `player-character-domain`

> **Change ID:** `perf-02-backend-sql-and-cache`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates
- Enforce character ownership / DM authorization in `RerollCharacterService.updateRerollPermission`.
- Isolate official SRD Caffeine caches from `Ruleset.HOMEBREW` / Tavern cache evictions and route sheet hydration through cached SRD lookups.
- Consolidate `TavernService` and `TavernHomebrewService` listing/catalog queries with batching and pagination, and map `NoSuchElementException`/`IllegalStateException` to 404/409 `ProblemDetail`.
