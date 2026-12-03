# Delta Spec: `frontend-web-app`

> **Change ID:** `001-fix-homebrew-spell-creation-and-legacy-mechanics`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Homebrew Spell Builder & Encyclopedia Mechanics Display
- `CreateHomebrewDialog` (spells mode) emits canonical typed `SpellMechanics` (`diceType: "D4".."D12"`) and `statusEffects` payloads, exposes Cantrip progression (`cantripScaling`) when `level === 0`, Upcast per-level dice + `higherLevelsDescription` when `level >= 1`, Status Effects picker (`useStatusEffects`), and hydrates all spell fields when editing.
- `app/encyclopedia/spells/page.tsx` and `SpellDetailModal` display structured damage/healing dice, cantrip/upcast scaling rules, and linked status effect badges on both SRD and homebrew spells.
