# Delta Spec: `player-character-domain`

> **Change ID:** `taverns-02-homebrew-relocation-and-moderation`
> **Target Canonical Spec:** `openspec/specs/player-character-domain.md`
> **Change Type:** Modify

## Architectural Updates

- **Encyclopedia Segregation (`/api/reference/*`):** `ReferenceDataService`, `ReferenceDataController`, and `StatusEffectReferenceController` exclusively return official `SRD_2014` and `SRD_2024` records (`deleted_at IS NULL`), excluding all `HOMEBREW` entries.
- **Tavern-Scoped Homebrew (`HomebrewService`):** All 7 existing homebrew categories (`spells`, `feats`, `items`, `archetypes`, `subclasses`, `lineages`, `status_effects`) are managed under `/api/taverns/{tavernId}/homebrew/**` with:
  - `TABERNEIRO` / `GARCOM`: direct publish, full CRUD, soft-delete, and approve/reject of `PENDING_APPROVAL` submissions.
  - `BEBUM`: creates entries as `PENDING_APPROVAL`; can edit/soft-delete only own entries (`authorId == currentUserId`); editing a `PUBLISHED` entry reverts status to `PENDING_APPROVAL`.
- **Modular Consumption & Soft-Delete Hydration:** Authenticated users (without needing `Bebum` membership) can query `PUBLISHED` non-deleted entries from `PUBLIC` Taverns (or accessible `PRIVATE` Taverns) by `tavernIds`, category, and optional `moduleTag`. Existing characters referencing soft-deleted homebrew UUIDs continue to hydrate cleanly.
