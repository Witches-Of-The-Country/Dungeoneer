# Delta Spec: `player-character-data-model`

> **Change ID:** `perf-02-backend-sql-and-cache`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates
- Add Flyway performance index migration for `player_character` catalog search and partial indexes (`WHERE deleted_at IS NULL`).
- Document `FetchType.LAZY` on `PlayerCharacterJpaEntity` associations, `@EntityGraph`/`JOIN FETCH` for sheet hydration, lightweight summary projections, and `spring.jpa.open-in-view=false`.
