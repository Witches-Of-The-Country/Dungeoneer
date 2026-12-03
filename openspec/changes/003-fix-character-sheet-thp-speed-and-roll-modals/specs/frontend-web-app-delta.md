# Delta Spec: `frontend-web-app`

> **Change ID:** `003-fix-character-sheet-thp-speed-and-roll-modals`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Character Sheet THP Controls, Metric Speed Formatting & Check Roll Modals
- **Inline THP Controls (`app/characters/[id]/page.tsx`)**: The **Pontos de Vida** card provides a numeric input and button to add/set `hitPointsTemp` via `PUT /api/characters/{id}` alongside `Dano` and `Cura`.
- **Canonical Speed Display (`formatSpeed`)**: Movement speed stored in integer feet is rendered uniformly as `Xm (Y pés)` (e.g., `9m (30 pés)`, `7,5m (25 pés)`) across the Character Sheet, Creation Wizard, Lineages Encyclopedia, Lineage Detail Modal, and Homebrew Lineage form preview.
- **Interactive Check Roll Modals (`DiceRollerModal` `CHECK` Mode)**: Clicking any Ability Score card, Saving Throw row, or Skill row on the Character Sheet opens `DiceRollerModal` in `CHECK` mode with Normal / Advantage / Disadvantage rolling and full modifier/proficiency breakdown (including class `skillProficiencies`).
