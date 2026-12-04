# Delta Spec: `frontend-web-app`

> **Change ID:** `taverns-03-frontend-tabernas-and-pickers`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

- **Encyclopedia (`/encyclopedia/*`):** Exclusively displays official `SRD 2014` and `SRD 2024` content; removes `HOMEBREW` filter, `CreateHomebrewDialog` triggers, and `HOMEBREW` subclass fetching in `ClassDetailModal`.
- **Tabernas Module (`/taverns`, `/taverns/[id]`):**
  - Second, homebrew-only encyclopedia in `pt-BR` reusing `ReferenceCard`, `SearchBar`, detail modals, and `CreateHomebrewDialog` across the 7 existing categories with `moduleTag` filtering.
  - Supports `PUBLIC` directory browsing, `PRIVATE` invite-code entry, approval-gated `Bebum` join requests even on `PUBLIC` Taverns, 100-collaborator cap display, `Garçom` management, `PENDING_APPROVAL` moderation queue, and `Taberneiro`-only soft-delete.
- **Navigation & Auth:** Adds **Tabernas** to `Navbar` and `EncyclopediaMenu`; protects `/taverns/:path*` in `middleware.ts`.
- **Character Pickers (`TavernSelector`):** Integrates multi-Tavern selection into Character Creation Wizard, `LevelUpWizardModal`, `ItemCatalogModal`, and `SpellsTab` using `lib/api/taverns.ts`.
