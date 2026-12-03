# Delta Spec: `frontend-web-app`

> **Change ID:** `002-fix-grimoire-spell-slots-and-detail-modal`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Grimoire (`SpellsTab`) Detail Modal, Class-Gated Slots & House-Rule Editor
- Clicking any known/prepared spell card in `SpellsTab` opens `SpellDetailModal` displaying full spell details, damage/healing mechanics, and status effects (inline action buttons call `e.stopPropagation()`).
- `"Espaços de Magia (Padrão)"` and `"Magia de Pacto (Descanso Curto)"` cards are conditionally rendered based on the character's casting class progressions (or active manual house-rule overrides), hiding Pact Magic for characters without Warlock levels.
- `SpellsTab` provides a `"Configurar Espaços"` control to customize `slotsMax` (levels 1–9, Standard or Pact) for house rules and `"Restaurar Padrão da Classe"` to reset to class defaults.
- All grimoire React Query mutations in `lib/api/grimoire.ts` invalidate `['characters', characterId]` to keep the character sheet synchronized.
- Casting a spell with attack, saving throw, damage, healing, or temporary HP mechanics via `CastSpellModal` automatically opens `DiceRollerModal` with scaled dice (cantrip tiers & upcast slots) and separate, conditional sections for Salvaguarda, Ataque, Dano, Cura, and PV Temporários.
- Rolled healing and temporary HP from self-effect spells are automatically applied to `hitPointsCurrent` (clamped to `hitPointsMax`) and `hitPointsTemp` (replacing any previous THP with `rolled`).
