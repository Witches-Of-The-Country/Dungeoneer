# Tasks: Perf 03 — Frontend UX Latency, Query Deduplication & Build Optimization

> **Change ID:** `perf-03-frontend-ux-and-dedup`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** implemented
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] Migrate `useAuth()` to TanStack Query (`['auth', 'me']`) + module-level single-flight deduplication so `/api/auth/me` is deduplicated across `Navbar`, `CharactersPage`, and `EncyclopediaMenu`
- [x] Implement optimistic updates (`onMutate` + rollback) and normalized `setQueryData` for HP, Temp HP, spell slots, consumables, and status effects without refetching the full sheet
- [x] Gate `CreateHomebrewDialog` and `TavernSelector` queries on `enabled: open`, consolidate `ItemCatalogModal`, and debounce `tavernModuleTag` via `useDebouncedValue`
- [x] Cache `ClassDetailModal` class/subclass 1–20 progression in TanStack Query (`staleTime: 30m`) in `dungeoneer-frontend`
- [x] Replace `window.location.assign` in authenticated transitions with `router.push()`, add `AbortSignal.timeout(15000)` and `401` single-flight guard in `apiFetch`, and narrow `taverns.ts` query invalidations
- [x] Enable `output: 'standalone'`, `poweredByHeader: false`, `httpAgentOptions: { keepAlive: true }`, and `Content-Security-Policy` in `next.config.ts`; fix `client.ts` SSR URL resolution; update `Dockerfile` (non-root `nextjs` user, `HEALTHCHECK`, standalone copy); fast-path `/_next/static/` in `http-logger.cjs`
- [x] Add cryptographic HS256 JWT signature verification via built-in Web Crypto in `middleware.ts`

## Test Tasks

- [x] Add Vitest tests (`__tests__/perf-optimizations.test.tsx`) for `useAuth()` deduplication, optimistic sheet updates/rollback, `TavernSelector` gating, and `apiFetch` `401` single-flight
- [x] Add Vitest tests (`__tests__/middleware-auth.test.ts`) for `middleware.ts` rejecting forged-signature JWTs
- [x] Update/verify Vitest tests for `ClassDetailModal`, `ItemCatalogModal`, `http-logger.cjs`, `login-form.test.tsx`, and `taverns.test.tsx` (156/157 passed; only pre-existing `character-sheet.test.tsx:245` "Em breve" placeholder assertion on Magias tab)

## Documentation Tasks

- [x] Update `specs/frontend-web-app-delta.md`

## Review Gate

- [x] All implementation tasks complete
- [x] Build passing (`npm run build` standalone) & 37/38 Vitest suites passing (156/157 tests)
- [x] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
