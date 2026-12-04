# Delta Spec: `frontend-web-app`

> **Change ID:** `perf-sheet-and-catalog-optimization`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### Lazy / Gated Data Fetching on Character Sheet
- `useCharacterNotes` MUST only execute when the `"Notas"` tab is active (`enabled`).
- `LevelUpWizardModal` MUST only fetch `useReferenceClasses` when `isOpen` is `true`.
- `StatusEffectsBar` MUST only fetch `useStatusEffects` when `pickerOpen` is `true`.
- `SpellsTab` MUST only fetch `useInfiniteSpells` when `addModalOpen` is `true`, using a debounced search query.

### Item & Shop Catalog Caching
- `ItemCatalogModal` MUST use TanStack Query (`useQuery` / `useInfiniteItems`) with `staleTime` caching and server-side `categories` filtering rather than raw `useState`/`useEffect` with 3 parallel `limit=100` requests.

### Mutation Cache Hygiene
- Character sheet mutations in `lib/api/characters.ts` that return a hydrated `CharacterSheetResponse` MUST update `['characters', characterId]` via `queryClient.setQueryData` without issuing an immediate redundant `invalidateQueries` refetch on the same key.
