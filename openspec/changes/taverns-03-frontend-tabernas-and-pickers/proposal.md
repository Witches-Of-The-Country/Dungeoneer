# Proposal: Taverns 03 — Frontend Tabernas, Encyclopedia Cleanup & Character Pickers

> **Change ID:** `taverns-03-frontend-tabernas-and-pickers`
> **Execution Order:** 3 of 4 (`taverns-01` → `taverns-02` → `taverns-03` → `taverns-04`)
> **Depends On:** `taverns-01-core-and-gateway`, `taverns-02-homebrew-relocation-and-moderation`
> **Status:** draft
> **Author:** Dungeoneer Team
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Deliver the complete Next.js 16 (`pt-BR`, Dark Fantasy RPG UI) frontend experience for **Tabernas (Homebrew Communities)**:
1. Clean up the official SRD Encyclopedia (`/encyclopedia/*`) by removing `HOMEBREW` ruleset filters, `CreateHomebrewDialog`, and `HOMEBREW` subclass fetches in `ClassDetailModal`.
2. Build the **Tabernas** section (`/taverns` and `/taverns/[id]/**`) acting as a second, homebrew-only encyclopedia reusing Encyclopedia UI components (`ReferenceCard`, `SearchBar`, detail modals, `CreateHomebrewDialog`) and visual assets — supporting public directory browsing, private invite codes, `Bebum` join-request & approval flows, 100-collaborator / `Garçom` management, `PENDING_APPROVAL` moderation queue, and `moduleTag` filtering.
3. Add a **Seletor de Tabernas** to Character Creation (`app/characters/new`), `LevelUpWizardModal`, `ItemCatalogModal`, and `SpellsTab` so players/DMs can enable chosen `PUBLIC` (or member) Taverns and pick `PUBLISHED` homebrew entries without needing `Bebum` membership.

## Motivation

With backend Tavern governance (`taverns-01`) and Tavern-scoped homebrew endpoints (`taverns-02`) complete, users need an intuitive `pt-BR` interface to create and manage Tabernas, submit and moderate homebrew entries, browse Tabernas like a dedicated homebrew encyclopedia, and select Tabernas when building or leveling up characters.

Source specification: [homebrew-communities.md](../../../homebrew-communities.md).

## Scope

### In Scope
- **Navigation & Route Protection:**
  - Add **Tabernas** link to `Navbar` and `EncyclopediaMenu` (and `/characters` dashboard).
  - Protect `/taverns/:path*` in `middleware.ts`.
- **Official Encyclopedia Cleanup (`/encyclopedia/*`):**
  - Remove `HOMEBREW` from `RULESETS` and remove `CreateHomebrewDialog` / "Criar novo" triggers from `spells`, `feats`, `items`, `classes`, and `lineages` pages.
  - Update `ClassDetailModal` so SRD mode does not fetch `HOMEBREW` subclasses.
  - Update `app/encyclopedia/layout.tsx` copy to clarify official SRD 5.1/5.2 scope with a quick link to **Tabernas**.
- **Tabernas Directory & Detail Pages (`/taverns`, `/taverns/[id]/**`):**
  - **Directory (`/taverns`):** Tabs for "Minhas Tabernas" and "Explorar Tabernas Públicas", join-by-invite-code modal for `PRIVATE` Taverns, and "Criar Taberna" modal gated on `isDM` (`DUNGEON_MASTER` / `MESTRE`).
  - **Tavern Homebrew Encyclopedia (`/taverns/[id]`):** Reuses `ReferenceCard`, `ReferenceCardSkeleton`, `SearchBar`, `EmptySearchResults`, and detail modals across the 7 categories (`Magias`, `Talentos`, `Itens`, `Classes`, `Subclasses`, `Linhagens`, `Efeitos de Status`), with `moduleTag` filter chips and role-aware actions:
    - Non-member on `PUBLIC` Tavern: read-only catalog + "Solicitar entrada como Bebum" button (shows "Solicitação pendente" after requesting).
    - `BEBUM`: "Submeter Homebrew" (`CreateHomebrewDialog` scoped to `tavernId`, showing `Aguardando aprovação` banner), "Minhas Submissões" view, and edit/delete buttons visible **only** on own entries (with warning that editing a published entry sends it back to moderation).
    - `GARCOM`: all moderation, member approval, invite code, and entry CRUD controls **except** "Excluir Taberna".
    - `TABERNEIRO`: full controls including `Garçom` promote/demote and "Excluir Taberna" (soft-delete confirmation modal).
  - **Moderation Queue & Members Management (`/taverns/[id]` tabs):**
    - Fila de Moderação (`PENDING_APPROVAL` entries with preview, Approve, and Reject actions).
    - Membros & Solicitações (`PENDING` `Bebum` join requests with Approve/Reject, collaborator counter `X / 100`, `Garçom` toggle, remove member, and invite-code copy/regenerate).
- **Character Creation & Sheet Pickers (Seletor de Tabernas):**
  - Create reusable `TavernSelector` component allowing users to enable one or more accessible Taverns (`PUBLIC` or member) with optional `moduleTag` filter.
  - Integrate `TavernSelector` into `app/characters/new/page.tsx`, `LevelUpWizardModal`, `ItemCatalogModal`, and `SpellsTab`, replacing all legacy `/api/reference/*?ruleset=HOMEBREW` queries with `lib/api/taverns.ts` hooks.
- **API Layer (`lib/api/taverns.ts`, `lib/api/homebrew.ts`, `lib/api/encyclopedia.ts`):**
  - TanStack Query hooks for Tavern CRUD, join requests, member/role management, moderation queue, and multi-Tavern modular homebrew catalog queries.

### Out of Scope
- Backend API or database changes (completed in `taverns-01` and `taverns-02`).
- Homebrew `Antecedentes` (`Backgrounds`) tab and modal (delivered in `taverns-04-homebrew-backgrounds`).

## Proposed Solution

### Approach

1. **Component Reuse Over Duplication:** Extend `ReferenceCard` and existing detail modals (`SpellDetailModal`, `FeatDetailModal`, `ItemDetailModal`, `ClassDetailModal`, `LineageDetailModal`) with optional props (`moderationStatus`, `moduleTag`, `authorBadge`, `canEdit`, `canDelete`, `onDelete`) so both `/encyclopedia/*` and `/taverns/[id]` share a single source of truth for rendering D&D cards and modals.
2. **Role-Driven UI State:** Derive UI capabilities (`isOwner`, `isWaiter`, `isContributor`, `isPendingMember`) from the Tavern detail response returned by the backend (never trusting client-side role mutations) and surface clear `pt-BR` feedback via toasts/badges for `PENDING_APPROVAL`, re-moderation warnings, and the 100-collaborator cap.
3. **Reusable `TavernSelector` for Pickers:** Provide a lightweight multi-select Tavern picker backed by TanStack Query that persists selected Tavern IDs in local/wizard state (and prepares directly for future Campaign-provided Tavern lists).

### Impacted Files
<!-- Populated from sdd-code-explorer report. -->
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/lib/api/taverns.ts` | Create | TanStack Query hooks & fetchers for Taverns, join requests, members, moderation, and modular catalog |
| `dungeoneer-frontend/app/taverns/page.tsx` | Create | Tabernas directory ("Minhas Tabernas", "Explorar Públicas", invite code join, DM-gated creation) |
| `dungeoneer-frontend/app/taverns/[id]/page.tsx` (and sub-components under `components/taverns/**`) | Create | Tavern Homebrew Encyclopedia (7 categories, `moduleTag` filters, moderation queue, member/request management, `TavernSelector`) |
| `dungeoneer-frontend/middleware.ts` | Modify | Add `/taverns/:path*` to protected routes |
| `dungeoneer-frontend/components/navbar.tsx`, `components/encyclopedia-menu.tsx`, `app/characters/page.tsx` | Modify | Add **Tabernas** navigation links & dashboard card |
| `dungeoneer-frontend/app/encyclopedia/{layout,spells/page,feats/page,items/page,classes/page,lineages/page}.tsx` | Modify | Remove `HOMEBREW` ruleset option and `CreateHomebrewDialog` triggers |
| `dungeoneer-frontend/components/encyclopedia/{reference-card,*-detail-modal}.tsx` | Modify | Add optional moderation/module/delete props; remove `HOMEBREW` subclass fetch from `ClassDetailModal` in SRD mode |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Accept `tavernId` + `moduleTag` input; show `Aguardando aprovação` / re-moderation messaging for `Bebuns` |
| `dungeoneer-frontend/lib/api/{encyclopedia,homebrew}.ts` | Modify | Keep `encyclopedia.ts` SRD-only; route `homebrew.ts` mutations to `/api/taverns/{tavernId}/homebrew/**` |
| `dungeoneer-frontend/app/characters/new/page.tsx`, `components/character-sheet/{level-up-wizard-modal,item-catalog-modal,spells-tab}.tsx` | Modify | Replace direct `HOMEBREW` `/api/reference/*` queries with `TavernSelector` + `lib/api/taverns.ts` hooks |

### Data Model Changes
- Frontend TypeScript types only (`Tavern`, `TavernMember`, `TavernRole`, `TavernVisibility`, `MembershipStatus`, `ModerationStatus`, `moduleTag`).

## Acceptance Criteria

- [ ] **Given** a user visiting `/encyclopedia/*` **When** viewing spells, feats, items, classes, or lineages **Then** only `SRD 2014` and `SRD 2024` options are shown and no homebrew creation buttons appear.
- [ ] **Given** a `DUNGEON_MASTER` (`MESTRE`) user on `/taverns` **When** they create a Tavern **Then** it appears in "Minhas Tabernas" (and in "Explorar Públicas" if `PUBLIC`).
- [ ] **Given** a `PLAYER`-only user **When** they visit `/taverns` **Then** the "Criar Taberna" button is hidden.
- [ ] **Given** a non-member browsing a `PUBLIC` Tavern **When** they view its catalog **Then** they see all `PUBLISHED` homebrew entries and can click "Solicitar entrada como Bebum", transitioning the button to "Solicitação pendente" until approved.
- [ ] **Given** a `BEBUM` editing their own `PUBLISHED` entry **When** they save changes **Then** the UI notifies that the entry returned to `Aguardando aprovação` and moves it to the moderation queue.
- [ ] **Given** a `GARCOM` viewing a Tavern **When** they manage members and approve pending homebrew **Then** those controls work, **and** the "Excluir Taberna" action is hidden (available only to `TABERNEIRO`).
- [ ] **Given** a user in Character Creation (`/characters/new`), `LevelUpWizardModal`, `ItemCatalogModal`, or `SpellsTab` **When** they enable one or more Taverns via `TavernSelector` **Then** `PUBLISHED` homebrew entries from those Taverns appear alongside official SRD options.

## Defensive Security & Validation Considerations

### Input Validation
- Client-side form validation (Zod / React Hook Form or controlled validation) for Tavern name, description, `moduleTag`, invite code, and homebrew payloads — complementing backend Jakarta Validation.

### Secret Isolation
- No secrets stored in client bundles; auth cookies/tokens handled via existing `middleware.ts` and `lib/api` client.

### Authorization & Authentication Impact
- `/taverns/:path*` protected in `middleware.ts`. UI hides unauthorized actions (`Criar Taberna`, `Excluir Taberna`, edit/delete of other users' entries), while backend remains the authoritative enforcement boundary.

### Other Security Risks
- **XSS Prevention:** All user-authored Tavern descriptions and homebrew text rendered safely via React text nodes (no `dangerouslySetInnerHTML`).

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `/encyclopedia/*` renders SRD only without `HOMEBREW` filter or create button | Vitest / RTL | No `HOMEBREW` option or create trigger rendered |
| TP-02 | `CreateHomebrewDialog` submits with `tavernId` & `moduleTag` and shows pending feedback for `Bebum` | Vitest / RTL | Correct API call & pending toast/badge |
| TP-03 | `TavernSelector` selects Taverns and hydrates `PUBLISHED` spells/items in pickers | Vitest / RTL | Homebrew entries rendered alongside SRD |
| TP-04 | End-to-end Tavern creation, join request approval, submission, and moderation flow | Playwright E2E | Full lifecycle passes cleanly |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `GARCOM` UI does not display "Excluir Taberna" | Vitest / RTL | Delete Tavern button absent |
| TE-02 | `BEBUM` viewing another member's entry sees no Edit/Delete buttons | Vitest / RTL | Edit/Delete actions hidden |
| TE-03 | Joining `PRIVATE` Tavern with invalid invite code displays RFC 7807 error message | Vitest / RTL | Clear pt-BR error alert shown |

### Test Commands
- **Frontend unit tests & coverage:** `npx vitest run --coverage` (in `dungeoneer-frontend`, >= 70% line coverage on components)
- **Frontend lint check:** `npm run lint` (in `dungeoneer-frontend`)
- **Frontend build check:** `npm run build` (in `dungeoneer-frontend`)
- **Frontend E2E tests:** `npx playwright test` (in `dungeoneer-frontend`)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Regression in existing Encyclopedia modals when adding Tavern props | Med | Med | Keep all new props optional with safe SRD defaults and cover with Vitest tests |
| Large bundle or query waterfalls in `TavernSelector` | Low | Med | Fetch Tavern summaries lazily when `TavernSelector` opens and cache via TanStack Query |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Official Encyclopedia SRD-only cleanup, `/taverns` & `/taverns/[id]` UI architecture reusing Encyclopedia primitives, `middleware.ts` protection, and `TavernSelector` integration across Character Wizard and Sheet modals.

## References

- Previous: `taverns-02-homebrew-relocation-and-moderation`
- Next (tech debt): `taverns-04-homebrew-backgrounds`
