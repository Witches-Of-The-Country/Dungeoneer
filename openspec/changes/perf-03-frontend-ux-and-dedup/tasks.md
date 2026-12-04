# Tasks: Perf 03 — Frontend UX Latency, Query Deduplication & Build Optimization

> **Change ID:** `perf-03-frontend-ux-and-dedup`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] Migrate `useAuth()` to TanStack Query (`['auth', 'me']`) or `AuthProvider` so `/api/auth/me` is deduplicated across `Navbar`, `CharactersPage`, and `EncyclopediaMenu`
- [ ] Implement optimistic updates (`onMutate` + rollback) and normalized `setQueryData` for HP, Temp HP, spell slots, consumables, and status effects without refetching the full sheet
- [ ] Gate `CreateHomebrewDialog` and `TavernSelector` queries on `enabled: open`, consolidate `ItemCatalogModal`, and debounce wizard/level-up tag fetches
- [ ] Consolidate `ClassDetailModal` progression fetching (eliminate 21-request / +20-request fan-out)
- [ ] Replace `window.location.assign` in authenticated transitions with `router.push()`, add `AbortSignal.timeout(15000)` and `401` single-flight guard in `apiFetch`, and narrow `taverns.ts` query invalidations
- [ ] Enable `output: 'standalone'`, `poweredByHeader: false`, `httpAgentOptions: { keepAlive: true }`, and `Content-Security-Policy` in `next.config.ts`; fix `client.ts` SSR URL resolution; update `Dockerfile` (non-root `USER`, `HEALTHCHECK`, standalone copy); fast-path `/_next/static/` in `http-logger.cjs`
- [ ] Add cryptographic JWT signature verification in `middleware.ts`

## Test Tasks

- [ ] Add Vitest tests for `useAuth()` deduplication, optimistic sheet updates/rollback, modal `enabled: open` gating, and `apiFetch` timeout/`401` single-flight
- [ ] Add Vitest tests for `middleware.ts` rejecting forged-signature JWTs

## Documentation Tasks

- [ ] Update `specs/frontend-web-app-delta.md`

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing (`npm test` and `npm run build` in `dungeoneer-frontend`)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
