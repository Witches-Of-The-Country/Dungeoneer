# Delta Spec: `player-character-domain`

> **Change ID:** `perf-sheet-and-catalog-optimization`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

### Batch Reference Hydration
- `ReferenceDataRepository` (outbound port) exposes batch lookup methods (`findItemsByIds`, `findFeatsByIds`, `findArchetypesByIds`, `findSubclassesByIds`) returning `Map<UUID, T>` (or empty map when input is empty).
- `CharacterSheetHydrator` MUST resolve all character inventory items, feats, archetypes, and subclasses in batch per hydration cycle instead of issuing 1 query per item/feat/progression.
- `CharacterQueryService.getCharacter` and `listCharacters` MUST execute under `@Transactional(readOnly = true)` when no slot initialization write is required, and `listCharacters` MUST NOT load inventory items, feats, or ability scores.

### In-Memory Reference Caching (Caffeine)
- `player-character-service` caches immutable SRD reference lookups (`items`, `spells`, `feats`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, `statusEffects`) in-memory via Spring Cache + Caffeine with bounded size and TTL.
- Cache keys for endpoints/queries that may include user-owned homebrew records MUST be partitioned by `ownerId` (or cache only `owner_id IS NULL` SRD records globally) to prevent cross-user data leakage.
- Homebrew create/update/delete operations MUST evict affected cache entries.
