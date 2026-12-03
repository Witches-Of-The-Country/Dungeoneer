# Proposal: Group Grimoire, Inventory, and Feats with Collapsible Accordions

> **Change ID:** `002b-group-grimoire-inventory-feats-accordions`
> **Execution Order:** `002b` (execute before `003-fix-character-sheet-thp-speed-and-roll-modals`)
> **Status:** draft
> **Author:** Antigravity
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Introduces a reusable collapsible `Accordion` UI component (with `ChevronDown` / `ChevronUp` indicators) and uses it to group entries across the Character Sheet's **Magias** (`SpellsTab`), **Inventário** (`InventoryTab`), and **Talentos** (`FeatsTab`) tabs. In `SpellsTab`, players can choose via the search/filter bar whether to group spells **by Level** (`Truques`, `1º Círculo` … `9º Círculo`) or **by School** (`Abjuração`, `Evocação`, etc.); `InventoryTab` groups items by `itemCategory`; and `FeatsTab` groups feats by origin/type (`Classe`, `Subclasse`, `Linhagem`, `Origem`, `Talento Geral / Nível`, `Homebrew`, etc.).

## Motivation

Currently, `SpellsTab`, `InventoryTab`, and `FeatsTab` render flat lists/grids of cards. As characters advance in level and accumulate dozens of spells, equipment items, and class/subclass/lineage/level feats, finding specific entries requires scrolling through an unorganized list. Grouping entries into collapsible category accordions keeps all items of a category together and lets players collapse sections they are not currently inspecting.

## Scope

### In Scope
- Create a reusable accessible `Accordion` component in `dungeoneer-frontend/components/ui/accordion.tsx` using React state + TailwindCSS + `ChevronDown` / `ChevronUp` from `lucide-react` (no new npm dependencies).
- **Grimoire (`SpellsTab`):**
  - Add a grouping selector (`Agrupar por: Nível | Escola`) in the search/filter bar.
  - Group filtered spells by `level` (ordered `0` = `Truques`, `1º Círculo` … `9º Círculo`) or by `school` (alphabetical pt-BR school name), rendering each non-empty group inside a collapsible `Accordion` with item count badge.
- **Inventory (`InventoryTab`):**
  - Group `inventory` items by `itemCategory` (localized pt-BR category labels such as `Armas`, `Armaduras`, `Poções`, `Consumíveis`, `Itens Maravilhosos`, `Anéis`, `Equipamento de Aventura`, etc.), rendering each non-empty category inside a collapsible `Accordion` with item count badge.
- **Feats (`FeatsTab`):**
  - Group `feats` by type/origin (`Classe`, `Subclasse`, `Linhagem`, `Origem`, `Talento Geral / Nível`, `Homebrew`, etc. derived from `featType` and `source`), rendering each non-empty group inside a collapsible `Accordion` with item count badge.
- **Shift-Left Tests:**
  - Unit tests (Vitest + Testing Library) for `Accordion`, `SpellsTab` level/school grouping toggle, `InventoryTab` category grouping, and `FeatsTab` type/origin grouping.

### Out of Scope
- Backend API or PostgreSQL schema changes (all grouping fields `level`, `school`, `itemCategory`, `featType`, `source` are already returned by `GET /api/characters/{id}` and `GET /api/characters/{id}/spells`).
- Character Sheet THP button, Speed formatting, and Ability/Skill/Save roll modals (handled in `003-fix-character-sheet-thp-speed-and-roll-modals`).
- Adding new npm packages such as `@radix-ui/react-accordion`.

## Proposed Solution

### Approach
1. **Reusable `Accordion` Component (`components/ui/accordion.tsx`):**
   - Provide `Accordion` / `AccordionItem` (or a clean `CategoryAccordion` / `AccordionSection` API) with `title`, `count` (optional badge), `defaultOpen` (default `true`), `headerExtra`, and `children`.
   - Use a semantic `<button type="button" aria-expanded={isOpen}>` header displaying `ChevronUp` when expanded and `ChevronDown` when collapsed, wrapping all items of that category inside the same accordion container.
2. **Grimoire Grouping (`spells-tab.tsx`):**
   - Add `groupBy` state (`'LEVEL' | 'SCHOOL'`, default `'LEVEL'`) controlled by a `<select aria-label="Agrupar magias por">` (or segmented toggle) alongside `search` and `modeFilter`.
   - Compute grouped buckets from `filteredSpells` via `useMemo` and render one `Accordion` per non-empty group.
3. **Inventory Grouping (`inventory-tab.tsx`):**
   - Map `item.itemCategory` to clean pt-BR labels (preserving unknown categories gracefully) and group `inventory` items into ordered buckets (`WEAPON`, `ARMOR`, `POTION`, `CONSUMABLE`, `SCROLL`, `WAND`, `ROD`, `STAFF`, `RING`, `WONDROUS`, `ADVENTURING_GEAR`, `TOOL`, `EQUIPMENT`, fallback `Outros`), rendering each non-empty bucket in an `Accordion` wrapping the existing 2-column item card grid.
4. **Feats Grouping (`feats-tab.tsx`):**
   - Normalize each `CharacterFeat` into a canonical group key/label (`CLASS` → `Classe`, `SUBCLASS` → `Subclasse`, `LINEAGE` → `Linhagem`, `ORIGIN` → `Origem`, `GENERAL` → `Talentos Gerais / de Nível`, `HOMEBREW` → `Homebrew`, fallback to `getSourceLabel(feat)`), and render each non-empty group in an `Accordion` wrapping the existing 2-column feat card grid.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/components/ui/accordion.tsx` | Create | Reusable accessible collapsible Accordion with `ChevronDown`/`ChevronUp` and item count |
| `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` | Modify | Add `groupBy` (`LEVEL` \| `SCHOOL`) selector in filter bar and wrap spell groups in `Accordion` |
| `dungeoneer-frontend/components/character-sheet/inventory-tab.tsx` | Modify | Group inventory items by `itemCategory` inside collapsible `Accordion` sections |
| `dungeoneer-frontend/components/character-sheet/feats-tab.tsx` | Modify | Group feats by type/origin (`Classe`, `Subclasse`, `Linhagem`, `Origem`, `Talento Geral`, etc.) inside collapsible `Accordion` sections |
| `dungeoneer-frontend/__tests__/accordion.test.tsx` | Create | Unit tests for `Accordion` expand/collapse and `aria-expanded` |
| `dungeoneer-frontend/__tests__/spells-tab.test.tsx` | Modify | Test grouping by level vs school and collapsing spell groups |
| `dungeoneer-frontend/__tests__/inventory-tab.test.tsx` | Create | Test grouping inventory items by `itemCategory` and collapsing sections |
| `dungeoneer-frontend/__tests__/feats-tab.test.tsx` | Create | Test grouping feats by type/origin and collapsing sections |

### Data Model Changes (if applicable)
N/A — no database, DTO, or API contract changes required.

## Acceptance Criteria

- [ ] **Given** a character with spells of multiple circles and schools in `SpellsTab` **When** the grouping selector is set to `Nível` **Then** spells are grouped under collapsible accordions (`Truques`, `1º Círculo`, `3º Círculo`, etc.) with `ChevronUp`/`ChevronDown`; **When** switched to `Escola` **Then** spells are regrouped by school (`Evocação`, `Abjuração`, etc.) inside collapsible accordions.
- [ ] **Given** a character with items of different `itemCategory` values in `InventoryTab` **When** the `Inventário` tab renders **Then** items of the same category are grouped inside the same collapsible `Accordion` with category label, count, and chevron toggle.
- [ ] **Given** a character with feats from `CLASS`, `SUBCLASS`, `LINEAGE`, `ORIGIN`, and `GENERAL` in `FeatsTab` **When** the `Talentos` tab renders **Then** feats of the same type/origin are grouped inside the same collapsible `Accordion` with chevron toggle.
- [ ] **Given** any grouped `Accordion` section **When** the user clicks its header button **Then** its items collapse/expand cleanly and `aria-expanded` updates accordingly.

## Defensive Security & Validation Considerations

### Input Validation
- Pure client-side presentation grouping over already-fetched character DTOs; unknown/null `school`, `itemCategory`, or `featType` values safely fall back to `"Outros"` without throwing.

### Secret Isolation
- N/A — no credentials, tokens, or secrets involved.

### Authorization & Authentication Impact
- N/A — this change does not expose endpoints or modify auth logic.

### Other Security Risks
- None; all data is rendered through standard React JSX escaping.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `Accordion` renders open by default and toggles collapsed/expanded on header click | Unit (Vitest + RTL) | `aria-expanded` toggles `true` ↔ `false` and content hides/shows |
| TP-02 | `SpellsTab` groups spells by `Nível` and switches to `Escola` via filter control | Unit (Vitest + RTL) | Accordions update from level headers to school headers |
| TP-03 | `InventoryTab` groups weapons, armor, and potions into separate `Accordion`s | Unit (Vitest + RTL) | Items appear under their respective category accordion and collapse on click |
| TP-04 | `FeatsTab` groups `CLASS`, `SUBCLASS`, `LINEAGE`, and `GENERAL` feats into separate `Accordion`s | Unit (Vitest + RTL) | Feats appear under their respective type/origin accordion and collapse on click |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Items/spells/feats with missing or unrecognized `school`/`itemCategory`/`featType` | Unit (Vitest + RTL) | Safely grouped under fallback `"Outros"` accordion without runtime errors |
| TE-02 | Empty search results in `SpellsTab` | Unit (Vitest + RTL) | No empty accordions rendered; empty state message shown |

### Test Commands
- **Run tests:** `npm --prefix dungeoneer-frontend test`
- **Lint check:** `npm --prefix dungeoneer-frontend run lint`
- **Build check:** `npm --prefix dungeoneer-frontend run build`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Unrecognized `itemCategory` or `featType` strings in legacy/homebrew data | Med | Low | Normalize case-insensitively and map unknown values to `"Outros"` |
| Existing tests querying flat lists fail if accordions start collapsed | Low | Low | Default all accordions to `defaultOpen = true` |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document reusable `Accordion` component and collapsible category grouping in `SpellsTab` (Level/School toggle), `InventoryTab` (by `itemCategory`), and `FeatsTab` (by feat type/origin).

## References

- Predecessor spec: `openspec/changes/002-fix-grimoire-spell-slots-and-detail-modal/`
- Successor spec: `openspec/changes/003-fix-character-sheet-thp-speed-and-roll-modals/`
