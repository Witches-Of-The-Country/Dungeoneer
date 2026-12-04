# Tasks: Taverns 04 — Homebrew Backgrounds (Antecedentes)

> **Change ID:** `taverns-04-homebrew-backgrounds`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] **Schema Check:** Verify `backgrounds` has `owner_id` (add `V39__add_owner_id_to_backgrounds.sql` if absent; `tavern_id`, `moderation_status`, `module_tag`, `deleted_at` are already in `V38`)
- [ ] **Backend Domain & Persistence:** Extend `Background`, `BackgroundDto`, `BackgroundJpaEntity`, `SpringDataBackgroundRepository`, and `ReferenceDataPersistenceAdapter` with Tavern, moderation, `moduleTag`, and soft-delete support
- [ ] **Backend Service & Web:** Add `CreateHomebrewBackgroundRequest` (Jakarta Validation), Background CRUD/moderation/re-moderation in `HomebrewService`, `/api/taverns/{tavernId}/homebrew/backgrounds/**` endpoints in `TavernHomebrewController`, and SRD-only filter on `/api/reference/backgrounds`
- [ ] **Backend Character Integration:** Update `CreateCharacterService` and `CharacterSheetHydrator` to validate `PUBLISHED` Tavern Backgrounds on creation while preserving soft-delete hydration
- [ ] **Frontend API & UI:** Add Background hooks in `lib/api/taverns.ts`/`homebrew.ts`, create `BackgroundDetailModal`, add Background form to `CreateHomebrewDialog`, add `Antecedentes` tab to `/taverns/[id]`, and integrate into `app/characters/new/page.tsx` via `TavernSelector`

## Test Tasks

- [ ] **Backend Unit & API Tests:** JUnit 5 + MockMvc tests for Background CRUD, `Bebum` moderation/re-moderation, authorship enforcement, anti-IDOR, and `/api/reference/backgrounds` SRD-only isolation
- [ ] **Backend Integration Tests (Testcontainers):** Verify Background persistence, modular `moduleTag` query, and soft-delete hydration on existing characters
- [ ] **Backend Coverage Check:** Run `mvn clean verify` (JaCoCo >= 80%)
- [ ] **Frontend Tests & Build:** Vitest unit tests for `BackgroundDetailModal`, `CreateHomebrewDialog` Background form, and Character Creation Wizard; run `npm test` and `npm run build`

## Documentation Tasks

- [ ] Verify OpenAPI / Swagger annotations for `/api/taverns/{tavernId}/homebrew/backgrounds/**`
- [ ] Review delta specs (`homebrew-communities-domain-delta.md`, `frontend-web-app-delta.md`) and close technical debt entry

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing (backend + frontend)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
