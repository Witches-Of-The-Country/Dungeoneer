# Tasks: Group Grimoire, Inventory, and Feats with Collapsible Accordions

> **Change ID:** `002b-group-grimoire-inventory-feats-accordions`
> **Execution Order:** `002b` (execute before `003`)
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** draft
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] **1.1** Create reusable `Accordion` component in `dungeoneer-frontend/components/ui/accordion.tsx` with `ChevronDown` / `ChevronUp` icons, `aria-expanded`, title, optional count badge, and `defaultOpen = true`.
- [x] **1.2** Update `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` to add a `"Agrupar por"` selector (`Nível` | `Escola`) in the filter bar and render each non-empty group inside an `Accordion`.
- [x] **1.3** Update `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx` to group inventory items by `itemCategory` (localized pt-BR labels + `"Outros"` fallback) inside collapsible `Accordion` sections.
- [x] **1.4** Update `dungeoneer-frontend/components/character-sheet/feats-tab.tsx` to group character feats by type/origin (`Classe`, `Subclasse`, `Linhagem`, `Origem`, `Talento Geral / de Nível`, `Homebrew`, etc.) inside collapsible `Accordion` sections.

## Test Tasks

- [x] **2.1** Create `dungeoneer-frontend/__tests__/accordion.test.tsx` verifying default open state, chevron toggle, and `aria-expanded`.
- [x] **2.2** Update `dungeoneer-frontend/__tests__/spells-tab.test.tsx` to verify level vs school grouping toggle, collapsible spell accordions, fallback `"Outros"` for missing/unrecognized `school` (`TE-01`), and empty search results (`TE-02`).
- [x] **2.3** Create `dungeoneer-frontend/__tests__/inventory-tab.test.tsx` verifying `itemCategory` grouping, accordion collapse, and fallback `"Outros"` for missing/unrecognized `itemCategory` (`TE-01`).
- [x] **2.4** Create `dungeoneer-frontend/__tests__/feats-tab.test.tsx` verifying feat type/origin grouping, accordion collapse, and fallback `"Outros"` for missing/unrecognized `featType` (`TE-01`).
- [x] **2.5** Verify `npm --prefix dungeoneer-frontend test`, `npm --prefix dungeoneer-frontend run lint`, and `npm --prefix dungeoneer-frontend run build` pass.

## Documentation Tasks

- [x] **3.1** Verify `specs/frontend-web-app-delta.md` accurately reflects the implemented grouping behavior.

## Review Gate

- [x] All implementation tasks complete
- [x] All tests passing
- [x] Proposal acceptance criteria verified
- [x] Ready for `sdd-spec-archive`
