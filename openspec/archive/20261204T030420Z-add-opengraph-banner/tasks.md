# Tasks: Add OpenGraph Banner

> **Change ID:** `add-opengraph-banner`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] Create `dungeoneer-frontend/app/opengraph-image.tsx` rendering a `1200x630` Dark Fantasy banner with `public/logo.png`
- [x] Update `dungeoneer-frontend/app/layout.tsx` `metadata` with `metadataBase` (`https://dungeoneer.app`), `openGraph`, and `twitter`

## Test Tasks

- [x] Add unit tests in `dungeoneer-frontend/__tests__/opengraph-metadata.test.ts` covering `metadata` (`TP-01`), `opengraph-image` (`TP-02`), `NEXT_PUBLIC_APP_URL` fallback (`TE-01`), and static logo path / no-secret checks
- [x] Run `npm test` and `npm run build` in `dungeoneer-frontend/` and verify all pass (Note: 1 pre-existing unrelated failure in `__tests__/character-sheet.test.tsx`; all 3 OpenGraph tests and `npm run build` pass)

## Documentation Tasks

- [x] Update `openspec/changes/add-opengraph-banner/specs/frontend-web-app-delta.md` with final implementation details

## Review Gate

- [x] All implementation tasks complete
- [x] All tests passing (new OpenGraph suite: 3/3 passed; `next build` passed)
- [x] Proposal acceptance criteria verified
- [x] Ready for `sdd-spec-archive`
