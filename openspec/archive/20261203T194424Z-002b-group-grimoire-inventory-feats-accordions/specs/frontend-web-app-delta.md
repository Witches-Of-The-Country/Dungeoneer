# Delta Spec: `frontend-web-app`

> **Change ID:** `002b-group-grimoire-inventory-feats-accordions`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Collapsible Category Accordions Across Character Sheet Tabs
- **Reusable UI Primitive (`components/ui/accordion.tsx`):** Provides an accessible collapsible container with `ChevronDown`/`ChevronUp` icons, item count badge, and `aria-expanded` state.
- **Grimoire (`SpellsTab`):** Filter bar includes an `"Agrupar por"` selector allowing players to switch between grouping spells by **Nível** (`Truques`, `1º Círculo` … `9º Círculo`) or **Escola** (`Abjuração`, `Evocação`, etc.), with each non-empty group rendered in a collapsible `Accordion`.
- **Inventory (`InventoryTab`):** Items are grouped by `itemCategory` (localized pt-BR category headers) inside collapsible `Accordion` sections.
- **Feats (`FeatsTab`):** Character feats are grouped by type/origin (`Classe`, `Subclasse`, `Linhagem`, `Origem`, `Talento Geral / de Nível`, `Homebrew`, etc.) inside collapsible `Accordion` sections.
