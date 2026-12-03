# Delta Spec: `frontend-web-app`

> **Change ID:** `add-grimoire-and-status-effects`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### 1. Character Sheet — `Magias` Tab & `ActiveStatusEffectsBar`
- Replace the placeholder in `app/characters/[id]/page.tsx` with `SpellsTab` (`components/character-sheet/spells-tab.tsx`):
  - Per-source Spellcasting summary cards (Spellcasting Ability, Spell Save DC, Spell Attack Bonus), Prepared/Known limit counters with non-blocking over-limit warning, and Concentration badge.
  - Interactive Slot Tracker separating Standard Spell Slots (levels 1–9) and Warlock Pact Magic Slots, with manual pip toggles and Rest integration (`RestModal` updated to show Pact vs Standard recovery).
  - Source/mode filters (`Todas`, `Preparadas`, `Grimório / Livro`, `Sempre Preparadas`, `Inatas / Talento`), level/school/search filters, Add Spell modal (class-filtered by default with full catalog toggle), Prepare/Spellbook toggle, and Remove action.
  - `CastSpellModal` supporting base/upcast slot selection, Pact slot or innate free-cast choice, scaled damage/healing preview (cantrip & upcast), `blocksActions` warning/override, and `DiceRollerModal` roll execution.
- Add `StatusEffectsBar` in the Character Sheet header displaying active `character_status_effects`, remaining rounds, turn-tick control, combat-control flags (`skipsTurn`, `blocksActions`, `blocksReactions`, `blocksMovement`), concentration indicator, and quick apply/remove controls.
- Surface damaging/healing prepared, known, always-prepared, and innate spells as `'SPELL'` actions in `ActionsTab`.

### 2. Homebrew & Encyclopedia Updates
- Fix `CreateHomebrewDialog` spell edit hydration and `mechanicalProperties` contract; add optional **Healing** (with upcast scaling and modifier toggle), **Damage** (with cantrip progression and upcast scaling), **Status Effects**, **Associated Classes**, `THIRD` spellcasting option, and a new **Efeito de Status** homebrew creation tab.
- Add `app/encyclopedia/status-effects/page.tsx` (and navigation entry in Encyclopedia menu/layout) plus class filtering on `app/encyclopedia/spells/page.tsx` and enhanced `SpellDetailModal`.
