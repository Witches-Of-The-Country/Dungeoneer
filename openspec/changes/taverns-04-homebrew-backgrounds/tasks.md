# Tasks: Taverns 04 — Homebrew Backgrounds (Antecedentes) & Item Action Rest Recovery Fix

> **Change ID:** `taverns-04-homebrew-backgrounds`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] **Backend Domain & Persistence:** Implement `HomebrewGoverned` on `Background`, extend `BackgroundDto`, `BackgroundJpaEntity`, `SpringDataBackgroundRepository`, `ReferenceDataRepository`, and `ReferenceDataPersistenceAdapter` with Tavern, moderation, `moduleTag`, soft-delete, SRD-only filter, and `saveBackground`
- [ ] **Backend Service & Web:** Add `CreateHomebrewBackgroundRequest` (Jakarta Validation for `name`, `description`, canonical `skillProficiencies`, 3 `allowedAbilityBonuses`, `originFeatName`/`originFeatDescription`, `toolProficiencies`, `languages`, `moduleTag`), Background CRUD/moderation/re-moderation in `TavernHomebrewUseCase`/`TavernHomebrewService`/`TavernPendingQueueResponse`, and `/api/taverns/{tavernId}/homebrew/backgrounds/**` endpoints in `TavernHomebrewController`
- [ ] **Backend Character & Rest Integration:** Update `CreateCharacterService` (`HomebrewAttachmentGuard.validate` for `background`), verify `CharacterSheetHydrator` soft-delete hydration, and fix `RestService.recoverItemActions` to update `characterToSave = characterToSave.withItems(updatedItems)` before `characterRepository.save(characterToSave)` so `SHORT_REST` and `LONG_REST` item-action charges persist
- [ ] **Frontend API & UI (`pt-BR`):** Add `backgrounds` to `TavernHomebrewCategory`, `TavernPendingQueueResponse`, `lib/api/taverns.ts`, and `lib/api/homebrew.ts`; create `BackgroundDetailModal`; add Background form (with all active mechanics) to `CreateHomebrewDialog`; add `Antecedentes` tab to `/taverns/[id]` and `TavernModerationTab`; integrate `TavernSelector` backgrounds into `app/characters/new/page.tsx` and surface `toolProficiencies`/`languages` in Wizard Step 4 and `app/characters/[id]/page.tsx`

## Test Tasks

- [ ] **Backend Unit & API Tests:** JUnit 5 + MockMvc tests for Background CRUD, `DRUNKARD` moderation/re-moderation, authorship enforcement, anti-IDOR, `/api/reference/backgrounds` SRD-only isolation, `CreateCharacterService` `HomebrewAttachmentGuard` rejection (`TE-03`), and `RestServiceTest` verifying `SHORT_REST` & `LONG_REST` recovery of `CharacterItem` action charges (`TP-04`)
- [ ] **Backend Integration Tests (Testcontainers):** Verify Background persistence, modular `moduleTag` query, soft-delete hydration on existing characters, and item-action rest recovery persistence
- [ ] **Backend Coverage Check:** Run `mvn clean verify` (JaCoCo >= 80%)
- [ ] **Frontend Tests & Build:** Vitest unit tests for `BackgroundDetailModal`, `CreateHomebrewDialog` Background form (canonical skills, 3 `allowedAbilityBonuses`, Origin Feat), `TavernModerationTab`, and Character Creation Wizard; run `npm test` and `npm run build`

## Documentation Tasks

- [ ] Verify OpenAPI / Swagger annotations for `/api/taverns/{tavernId}/homebrew/backgrounds/**`
- [ ] Review delta specs (`homebrew-communities-domain-delta.md`, `frontend-web-app-delta.md`) and close technical debt entry

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing (backend + frontend)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
