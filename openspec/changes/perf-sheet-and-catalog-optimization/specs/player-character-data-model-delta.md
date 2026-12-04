# Delta Spec: `player-character-data-model`

> **Change ID:** `perf-sheet-and-catalog-optimization`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates

### JPA Fetch Strategy & Mapping
- `PlayerCharacterJpaEntity.toDomain()` MUST NOT implicitly trigger Hibernate lazy-loading on `characterItems` or `characterFeats`.
- `PlayerCharacterPersistenceAdapter.findById` and `findByIdAndUserId` MUST load each child collection at most once per call.
- `PlayerCharacterPersistenceAdapter.findAllByUserIdOrderByUpdatedAtDesc` MUST map to a lightweight summary representation without triggering lazy-loading of `character_items`, `character_feats`, or `ability_scores`.

### Performance Indexes (Flyway `V37`)
- Ensure B-tree indexes exist on `character_items(character_id)`, `character_feats(character_id)`, and `character_notes(character_id)`.
- Add PostgreSQL `pg_trgm` GIN indexes on searchable reference catalog columns (`items`, and sibling reference tables as applicable) to accelerate cursor-based text search queries.
