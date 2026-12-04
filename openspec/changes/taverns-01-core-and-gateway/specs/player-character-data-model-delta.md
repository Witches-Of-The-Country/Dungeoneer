# Delta Spec: `player-character-data-model`

> **Change ID:** `taverns-01-core-and-gateway`
> **Target Canonical Spec:** `openspec/specs/player-character-data-model.md`
> **Change Type:** Modify

## Architectural Updates

- **Flyway `V38__add_taverns_and_homebrew_moderation.sql` (`player_character` schema):**
  - `taverns`: `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`, `name VARCHAR(120) NOT NULL`, `description TEXT`, `owner_id UUID NOT NULL`, `visibility VARCHAR(20) NOT NULL DEFAULT 'PUBLIC'`, `invite_code VARCHAR(64) UNIQUE`, `created_at TIMESTAMPTZ NOT NULL`, `updated_at TIMESTAMPTZ NOT NULL`, `deleted_at TIMESTAMPTZ NULL`.
  - `tavern_members`: `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`, `tavern_id UUID NOT NULL REFERENCES taverns(id)`, `user_id UUID NOT NULL`, `role VARCHAR(20) NOT NULL` (`TABERNEIRO`, `GARCOM`, `BEBUM`), `status VARCHAR(20) NOT NULL` (`PENDING`, `APPROVED`, `REJECTED`), `joined_at TIMESTAMPTZ NOT NULL`, `updated_at TIMESTAMPTZ NOT NULL`, `UNIQUE (tavern_id, user_id)`.
- **Reference Table Extensions:** Add `tavern_id UUID NULL REFERENCES taverns(id)`, `moderation_status VARCHAR(30) NULL`, `module_tag VARCHAR(80) NULL`, `deleted_at TIMESTAMPTZ NULL`, and partial/composite indexes to `spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `backgrounds`, and `status_effects`.
- **Legacy Backfill:** Associate pre-existing `source = 'HOMEBREW'` records to a default migrated Tavern per `owner_id` with `moderation_status = 'PUBLISHED'`, preserving all existing UUIDs.
