# Delta Spec: `frontend-web-app`

> **Change ID:** `perf-03-frontend-ux-and-dedup`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates
- Deduplicate `useAuth()` via TanStack Query (`['auth', 'me']`) / `AuthProvider`.
- Implement optimistic updates (`onMutate` + rollback) and normalized `setQueryData` for character sheet and grimoire mutations.
- Gate modal/selector queries on `enabled: open`, consolidate `ClassDetailModal` progression fetching, debounce `tavernModuleTag`, and use `router.push()` for authenticated transitions.
- Enable `output: 'standalone'`, `httpAgentOptions: { keepAlive: true }`, `Content-Security-Policy`, `AbortSignal.timeout(15000)`, `/_next/static/` fast-path logging, and cryptographic HS256 JWT verification in `middleware.ts`.
