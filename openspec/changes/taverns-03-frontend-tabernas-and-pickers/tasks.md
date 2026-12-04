# Tasks: Taverns 03 — Frontend Tabernas, Encyclopedia Cleanup & Character Pickers

> **Change ID:** `taverns-03-frontend-tabernas-and-pickers`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] **API Layer (`lib/api/taverns.ts`, `lib/api/homebrew.ts`, `lib/api/encyclopedia.ts`):** Create TanStack Query hooks for Taverns, join requests, member/role management, moderation queue, and multi-Tavern modular catalog queries; remove `HOMEBREW` from official `encyclopedia.ts` helpers
- [ ] **Navigation & Middleware:** Add `/taverns/:path*` to `middleware.ts`; add **Tabernas** entry points in `Navbar`, `EncyclopediaMenu`, and `app/characters/page.tsx`
- [ ] **Official Encyclopedia Cleanup:** Remove `HOMEBREW` ruleset option and `CreateHomebrewDialog` from `/encyclopedia/{spells,feats,items,classes,lineages}` and remove `HOMEBREW` subclass fetch from `ClassDetailModal` in SRD mode
- [ ] **Shared Encyclopedia Components:** Extend `ReferenceCard`, detail modals, and `CreateHomebrewDialog` with optional Tavern context (`tavernId`, `moduleTag`, `moderationStatus`, author/role edit & soft-delete controls, re-moderation warning)
- [ ] **Tabernas Directory (`/taverns`):** Build "Minhas Tabernas", "Explorar Tabernas Públicas", join-by-invite-code modal, and DM-gated "Criar Taberna" modal (pt-BR)
- [ ] **Tavern Detail & Homebrew Encyclopedia (`/taverns/[id]`):** Build 7-category homebrew catalog with `moduleTag` filters, "Solicitar entrada como Bebum" (`PENDING` state), "Fila de Moderação" (`PENDING_APPROVAL` approve/reject), and "Membros & Solicitações" (100-collaborator counter, `Bebum` approval, `Garçom` toggle, invite code management, `Taberneiro`-only soft-delete)
- [ ] **Character Pickers (`TavernSelector`):** Build reusable `TavernSelector` and integrate into `app/characters/new/page.tsx`, `LevelUpWizardModal`, `ItemCatalogModal`, and `SpellsTab`

## Test Tasks

- [ ] **Unit Tests (Vitest + Testing Library):** Test Encyclopedia SRD-only rendering, `CreateHomebrewDialog` pending/re-moderation UX, role-based visibility (`TABERNEIRO` vs `GARCOM` vs `BEBUM` vs non-member), and `TavernSelector`
- [ ] **E2E Tests (Playwright):** Verify Tavern creation, `PUBLIC` Tavern join request + approval, homebrew submission + approval, and selection in Character Creation Wizard
- [ ] **Build Check:** Run `npm run build` and `npm test` in `dungeoneer-frontend`

## Documentation Tasks

- [ ] Review `specs/frontend-web-app-delta.md` matches final routes, components, and pt-BR copy

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing (`npm test` & `npm run build`)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
