# Tasks: Taverns 03 — Frontend Tabernas, Encyclopedia Cleanup & Character Pickers

> **Change ID:** `taverns-03-frontend-tabernas-and-pickers`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] **API Layer (`lib/api/taverns.ts`, `lib/api/homebrew.ts`, `lib/api/encyclopedia.ts`):** Create TanStack Query hooks for Taverns, join requests, member/role management, moderation queue, and multi-Tavern modular catalog queries; remove `HOMEBREW` from official `encyclopedia.ts` helpers
- [x] **Navigation & Middleware:** Add `/taverns/:path*` to `middleware.ts`; add **Tabernas** entry points in `Navbar`, `EncyclopediaMenu`, and `app/characters/page.tsx`
- [x] **Official Encyclopedia Cleanup:** Remove `HOMEBREW` ruleset option and `CreateHomebrewDialog` from `/encyclopedia/{spells,feats,items,classes,lineages}` and remove `HOMEBREW` subclass fetch from `ClassDetailModal` in SRD mode
- [x] **Shared Encyclopedia Components:** Extend `ReferenceCard`, detail modals, and `CreateHomebrewDialog` with optional Tavern context (`tavernId`, `moduleTag`, `moderationStatus`, author/role edit & soft-delete controls, re-moderation warning)
- [x] **Tabernas Directory (`/taverns`):** Build "Minhas Tabernas", "Explorar Tabernas Públicas", join-by-invite-code modal, and DM-gated "Criar Taberna" modal (pt-BR)
- [x] **Tavern Detail & Homebrew Encyclopedia (`/taverns/[id]`):** Build 7-category homebrew catalog with `moduleTag` filters, "Solicitar entrada como Bebum" (`PENDING` state), "Fila de Moderação" (`PENDING` approve/reject), and "Membros & Solicitações" (100-collaborator counter, `Bebum` approval, `Garçom` toggle, invite code management, `Taberneiro`-only soft-delete)
- [x] **Character Pickers (`TavernSelector`):** Build reusable `TavernSelector` and integrate into `app/characters/new/page.tsx`, `LevelUpWizardModal`, `ItemCatalogModal`, and `SpellsTab`

## Test Tasks

- [x] **Unit Tests (Vitest + Testing Library):** Test Encyclopedia SRD-only rendering, `CreateHomebrewDialog` pending/re-moderation UX & form input validation, role-based visibility (`BARKEEPER` vs `WAITER` vs `DRUNKARD` vs non-member, plus `PLAYER`-only "Criar Taberna" hidden), `TE-03` invalid invite code RFC 7807 error display, `/taverns/:path*` `middleware.ts` protection, and `TavernSelector`
- [x] **E2E Tests (Playwright):** Scaffold `playwright.config.ts` and `e2e/taverns.spec.ts` (`TP-04` gated by `RUN_E2E_TAVERNS=1` for live stack)
- [ ] **Build, Lint & Coverage Check:** `npm run build` and scoped `eslint` pass; full-repo `npm run lint` has pre-existing React 19 compiler errors in unrelated files and `character-sheet.test.tsx` has a pre-existing failure

## Documentation Tasks

- [x] Review `specs/frontend-web-app-delta.md` matches final routes, components, and pt-BR copy

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests, lint, and coverage passing (`npm run lint`, `npx vitest run --coverage`, `npm run build`)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
