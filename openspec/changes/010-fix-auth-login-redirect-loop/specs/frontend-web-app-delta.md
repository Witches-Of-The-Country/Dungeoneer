# Delta Specification: Frontend Web App

> **Change ID:** `010-fix-auth-login-redirect-loop`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Affected Section:** `[RF-04]` Authentication, Session Persistence & Route Protection

---

## Added / Modified Requirements

### 1. Cookie & Session Persistence Contract (`lib/api/auth.ts`, `lib/api/client.ts`)
- `persistAuthSession(authResponse)` MUST:
  - Increment a monotonic `authSessionEpoch` counter.
  - Persist `accessToken` and `user` in memory and `localStorage`.
  - Persist only the lightweight JS-accessible fallback cookie `dungeoneer_token` (never attempt to overwrite the backend-owned `HttpOnly` `dungeoneer_auth_token` cookie via `document.cookie`).
  - Never serialize `UserProfile` JSON (which may contain large base64 `avatarUrl` data) into cookies; proactively delete any legacy `dungeoneer_auth_user` / `dungeoneer_user` cookies.
- `clearAuth()` / `logout()` MUST:
  - Increment `authSessionEpoch` and clear `inMemoryToken`, `localStorage`, and JS-accessible cookies **synchronously before** dispatching `POST /api/auth/logout` (`skipAuth: true`, `keepalive: true`).
  - Never mutate client storage after the async network request resolves if a newer `persistAuthSession` has incremented `authSessionEpoch`.
- `apiFetch` `401 Unauthorized` interceptor MUST invoke `clearAuth()` (triggering best-effort server-side `HttpOnly` cookie expiration without 401 recursion) before redirecting to `/login`.

### 2. Edge Middleware Cookie & JWT Validation (`middleware.ts`)
- `isJwtValidAndNotExpired(token)` MUST normalize base64url padding (`=`) and decode UTF-8 payload bytes before `JSON.parse`.
- For protected matchers (`/characters/:path*`, `/profile/:path*`), `middleware.ts` MUST evaluate `dungeoneer_auth_token` and `dungeoneer_token` independently and permit navigation if **either** cookie holds a valid, non-expired JWT — preventing a legacy/stale `HttpOnly` `dungeoneer_auth_token` from shadowing a valid `dungeoneer_token`.

### 3. Auth Transition Navigation & Prefetch Cache Prevention
- Public/shared links to protected routes (e.g., `<Link href="/characters">` in `app/page.tsx` and `components/navbar.tsx`) MUST set `prefetch={false}` so Next.js 16 does not cache unauthenticated `307 -> /login` middleware redirects in the Client Router Cache.
- Post-login (`LoginForm`) and post-register (`RegisterForm`) redirects MUST use hard navigation (`window.location.assign(safeTarget)`) after validating `safeTarget` against open redirects, and MUST NOT trigger a concurrent `useEffect` `router.replace` while form submission is in progress.
- `Navbar` logout MUST `await logout()` before navigating to `/login` via hard navigation.
