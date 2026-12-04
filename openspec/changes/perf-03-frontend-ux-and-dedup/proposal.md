# Proposal: Perf 03 — Frontend UX Latency, Query Deduplication & Build Optimization

> **Change ID:** `perf-03-frontend-ux-and-dedup`
> **Status:** draft
> **Author:** @antigravity (via QA Performance Assessment)
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Eliminate duplicate `/api/auth/me` calls, sequential 2-roundtrip character sheet mutations, 21-request modal fan-out storms, unconditional background queries, full-page reload navigation (`window.location.assign`), and Next.js Docker/proxy overhead in `dungeoneer-frontend`, while adding JWT signature verification in `middleware.ts` and request timeouts in `apiFetch`.

## Motivation

In VPS deployments, every extra HTTP round-trip and large JSON payload multiplies perceived UI latency (>1000ms–2000ms per action):
- `useAuth()` uses component-local `useState` + `useEffect`, firing 3 concurrent `GET /api/auth/me` requests on `/characters` (each carrying up to 700 KB base64 avatars) and blocking UI behind spinners.
- Character sheet mutations (HP, Temp HP, spell slots, consumables, status effects) disable controls until completion and invalidate `['characters', id]`, forcing a second full-sheet round-trip.
- `ClassDetailModal` fires 21 concurrent requests on open and +20 per subclass expand; `CreateHomebrewDialog`, `TavernSelector`, and `ItemCatalogModal` fire unconditional or duplicate requests.
- `navigateTo()` uses `window.location.assign`, wiping TanStack Query and RSA key caches on login/logout.
- `next.config.ts` lacks `output: 'standalone'` and `httpAgentOptions: { keepAlive: true }`, `client.ts` shadows `INTERNAL_API_URL` when `NEXT_PUBLIC_API_URL=""`, `http-logger.cjs` parses URLs before filtering `/_next/static/`, and `middleware.ts` checks JWT `exp` without verifying its signature.

## Scope

### In Scope
- **Auth State Deduplication:** Back `useAuth()` with TanStack Query (`['auth', 'me']`) or a shared `AuthProvider` context so `/api/auth/me` is fetched once and cached.
- **Optimistic Sheet Updates:** Add `onMutate` optimistic updates + rollback and targeted `setQueryData` updates for HP, Temp HP, spell slots, and status/consumable actions, eliminating forced full-sheet refetches.
- **Fan-Out & Eager Query Elimination:** Consolidate `ClassDetailModal` progression fetching (batch/single-call endpoint or cached hook), gate `CreateHomebrewDialog` and `TavernSelector` queries on `enabled: open`, deduplicate `ItemCatalogModal`, and debounce wizard/level-up tag searches.
- **Navigation & Client Resilience:** Replace `window.location.assign` in authenticated transitions with `router.push()`, add `AbortSignal.timeout(15000)` and a single-flight `401` logout guard in `apiFetch`, and narrow `taverns.ts` query invalidations.
- **Next.js Build, Proxy & Security:** Enable `output: 'standalone'`, `poweredByHeader: false`, `httpAgentOptions: { keepAlive: true }`, and `Content-Security-Policy` in `next.config.ts`; fix `client.ts` SSR URL resolution (`typeof window === 'undefined'`); update `Dockerfile` for standalone + non-root `USER` + `HEALTHCHECK`; fast-path `/_next/static/` in `http-logger.cjs`; verify JWT signature in `middleware.ts`.

### Out of Scope
- Backend SQL/JPA/Caffeine optimizations (covered by `perf-02-backend-sql-and-cache`).
- `api-gateway` and `docker-compose.portainer.yml` infrastructure changes (covered by `perf-01-vps-infra-and-gateway`).
- Moving user/character avatars to external object storage (S3/R2) — noted as a follow-up architectural improvement if needed.

## Proposed Solution

### Approach
1. **Shared Auth Query:** Replace per-component `useEffect` in `useAuth()` with `useQuery({ queryKey: ['auth', 'me'], staleTime: 60_000 })` so all consumers (`Navbar`, `CharactersPage`, `EncyclopediaMenu`) share one cached response.
2. **Optimistic Sheet Mutations:** Add `onMutate` / `onError` / `setQueryData` in `characters.ts` and `grimoire.ts` (using the same `translateReferenceName` normalization helper as `getCharacter`), updating HP and spell slots instantaneously in the UI.
3. **Modal & Catalog Query Gating:** Pass `enabled: open` to `useReferenceClasses` in `CreateHomebrewDialog` and `usePublicTaverns` in `TavernSelector`, consolidate `ItemCatalogModal` into a single query, and replace the 20-request `ClassDetailModal` loop with a single progression fetch (coordinating with backend endpoint if needed or batching cleanly).
4. **Next.js Runtime & Middleware Hardening:** Configure `output: 'standalone'`, `httpAgentOptions: { keepAlive: true }`, and `Content-Security-Policy` in `next.config.ts`, update `dungeoneer-frontend/Dockerfile` to copy `.next/standalone` under a non-root user, and verify JWT signatures in `middleware.ts` using `jose` / Web Crypto.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/lib/hooks/use-auth.ts` | Modify | Migrate from per-mount `useEffect` to TanStack Query (`['auth', 'me']`) or `AuthProvider` context |
| `dungeoneer-frontend/components/providers.tsx` | Modify | Host `AuthProvider` or shared auth cache sync if applicable |
| `dungeoneer-frontend/lib/api/auth.ts` | Modify | Sync `['auth', 'me']` cache on session/role/avatar updates; align navigation |
| `dungeoneer-frontend/lib/api/client.ts` | Modify | Fix `API_BASE_URL` SSR check (`typeof window === 'undefined'`), add `AbortSignal.timeout(15000)`, add `401` single-flight guard |
| `dungeoneer-frontend/lib/api/characters.ts` | Modify | Add optimistic updates (`onMutate` + rollback) and normalized `setQueryData` for HP, inventory, consumables, feats, item actions, and rest |
| `dungeoneer-frontend/lib/api/grimoire.ts` | Modify | Add optimistic updates (`onMutate` + rollback) and normalized `setQueryData` for spell slots, casting, and status effects |
| `dungeoneer-frontend/lib/api/taverns.ts` | Modify | Narrow broad `['taverns']` invalidations to specific sub-keys; add `enabled` param to `usePublicTaverns` |
| `dungeoneer-frontend/lib/api/encyclopedia.ts` | Modify | Consolidate class/subclass progression fetching helper |
| `dungeoneer-frontend/app/characters/[id]/page.tsx` | Modify | Use optimistic HP / Temp HP handlers without blocking controls on network RTT |
| `dungeoneer-frontend/components/homebrew/create-homebrew-dialog.tsx` | Modify | Gate `useReferenceClasses` on `enabled: open` |
| `dungeoneer-frontend/components/taverns/tavern-selector.tsx` | Modify | Gate `usePublicTaverns` on `open || selectedTavernIds.length > 0` |
| `dungeoneer-frontend/components/character-sheet/item-catalog-modal.tsx` | Modify | Consolidate duplicate `fetchItems` calls into single query |
| `dungeoneer-frontend/app/characters/new/page.tsx` | Modify | Debounce `tavernModuleTag` before triggering `useTavernCatalog` / fetch effects |
| `dungeoneer-frontend/components/character-sheet/level-up-wizard-modal.tsx` | Modify | Debounce `tavernModuleTag` before triggering `useTavernCatalog` / fetch effects |
| `dungeoneer-frontend/components/character-sheet/spells-tab.tsx` | Modify | Debounce `tavernModuleTag` passed to `useTavernCatalog` |
| `dungeoneer-frontend/components/encyclopedia/class-detail-modal.tsx` | Modify | Replace 21-request open and +20-request subclass expand fan-out with consolidated progression fetch |
| `dungeoneer-frontend/components/login-form.tsx` | Modify | Replace `navigateTo(...)` with `useRouter().push(...)` |
| `dungeoneer-frontend/components/register-form.tsx` | Modify | Replace `navigateTo(...)` with `useRouter().push(...)` |
| `dungeoneer-frontend/components/navbar.tsx` | Modify | Replace `navigateTo('/login')` with `useRouter().push('/login')` |
| `dungeoneer-frontend/next.config.ts` | Modify | Enable `output: 'standalone'`, `poweredByHeader: false`, `httpAgentOptions: { keepAlive: true }`, and `Content-Security-Policy` |
| `dungeoneer-frontend/Dockerfile` | Modify | Copy `.next/standalone`, `.next/static`, `public`; add non-root `USER`, `HEALTHCHECK`, `CMD ["node", "server.js"]` |
| `dungeoneer-frontend/scripts/http-logger.cjs` | Modify | Fast-path `/_next/static/` before `new URL()` parsing |
| `dungeoneer-frontend/middleware.ts` | Modify | Verify cryptographic HS256 JWT signature via Web Crypto (`process.env.JWT_SECRET`) |
| `dungeoneer-frontend/__tests__/login-form.test.tsx` | Modify | Update navigation assertions for `router.push` |
| `dungeoneer-frontend/__tests__/taverns.test.tsx` | Modify | Update `middleware()` calls to `await` async signature verification |
| `dungeoneer-frontend/__tests__/character-sheet.test.tsx` | Modify | Verify optimistic HP/THP updates and rollback |
| `dungeoneer-frontend/__tests__/spells-tab.test.tsx` | Modify | Verify optimistic spell slot / cast updates |
| `dungeoneer-frontend/__tests__/item-catalog-modal.test.tsx` | Modify | Verify single-query `fetchItems` consolidation |
| `dungeoneer-frontend/__tests__/http-logger.test.ts` | Modify | Verify `/_next/static/` fast-path |

### Data Model Changes (if applicable)
N/A — no database schema changes (optional single-endpoint class progression route in `player-character-service` if needed for `ClassDetailModal`).

## Acceptance Criteria

- [ ] **Given** a user loads `/characters` **When** `Navbar`, `CharactersPage`, and `EncyclopediaMenu` mount **Then** only **1** `GET /api/auth/me` network request is issued.
- [ ] **Given** a user adjusts HP, Temp HP, or spell slots on `/characters/[id]` **When** the action is clicked **Then** the UI updates immediately via optimistic update (`onMutate`) without locking controls or triggering a second full `GET /api/characters/{id}` refetch.
- [ ] **Given** `CreateHomebrewDialog` or `TavernSelector` is closed **When** the parent page renders **Then** zero reference/tavern API requests are fired until opened.
- [ ] **Given** `apiFetch` encounters a hung upstream (>15s) or concurrent `401` responses **When** requests fail **Then** `AbortSignal.timeout` aborts cleanly and at most one logout/redirect flow executes.
- [ ] **Given** a forged JWT cookie with a future `exp` and invalid signature **When** a user navigates to `/characters` **Then** `middleware.ts` rejects the token and redirects to `/login`.
- [ ] **Given** `dungeoneer-frontend` is built via `Dockerfile` **When** the production image runs **Then** it uses `.next/standalone` as a non-root user without `devDependencies`.

## Defensive Security & Validation Considerations

### Input Validation
- `middleware.ts` verifies cryptographic JWT signatures (not just `exp` decoding) before granting access to protected App Router routes.

### Secret Isolation
- JWT verification key in `middleware.ts` is injected via environment variable (`JWT_SECRET` / `AUTH_PUBLIC_KEY`), never hardcoded.

### Authorization & Authentication Impact
- Closes the forged-cookie bypass in `middleware.ts` and prevents duplicate `401` logout storms in `apiFetch`.

### Other Security Risks
- Adds `Content-Security-Policy` and `poweredByHeader: false` in `next.config.ts`.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Multiple `useAuth()` consumers mount concurrently | Unit (Vitest + Testing Library) | Single `GET /api/auth/me` call shared across consumers |
| TP-02 | Optimistic HP / spell slot update on character sheet | Unit (Vitest + Testing Library) | Immediate UI update and rollback on API error |
| TP-03 | Closed `CreateHomebrewDialog` / `TavernSelector` | Unit (Vitest) | Zero network calls while `open === false` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Forged JWT with future `exp` and invalid signature in `middleware.ts` | Unit (Vitest) | Redirects to `/login` |
| TE-02 | Concurrent `401` responses in `apiFetch` | Unit (Vitest) | Single logout/redirect call |

### Test Commands
- **Run tests:** `npm test` (in `dungeoneer-frontend`)
- **Build check:** `npm run build`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Optimistic update diverges from server-calculated derived stats | Med | Med | Reconcile targeted returned fields in `onSuccess` via `setQueryData` and rollback in `onError` |
| `output: 'standalone'` misses `scripts/http-logger.cjs` or static assets | Med | Med | Explicitly copy `public/`, `.next/static/`, and `scripts/http-logger.cjs` in `Dockerfile` and test container boot |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document `useAuth` React Query deduplication, optimistic sheet mutations, modal query gating, `output: 'standalone'`, and JWT signature verification in `middleware.ts`.

## References

- `openspec/specs/frontend-web-app.md`
- `openspec/specs/sdd-stack-contract.md`
