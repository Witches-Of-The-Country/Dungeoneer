# Bugfix Proposal: Fix Post-Login Redirect Loop & Auth Session Race Conditions

> **Change ID:** `010-fix-auth-login-redirect-loop`
> **Execution Order:** `010`
> **Type:** Bugfix & Legacy Adaptation
> **Priority:** Critical
> **Status:** draft
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Submitting valid registered credentials via *"Desvendar os Mistérios"* on `/login` results in a redirect loop that sends the user right back to `/login`. Deep end-to-end investigation revealed four interacting root causes across the Next.js 16 frontend and `auth-service`: (1) Next.js App Router client-side prefetch cache replaying cached `307 -> /login` middleware redirects on soft `router.push` navigation; (2) RFC 6265 `HttpOnly` cookie shadowing where `document.cookie` writes/deletes to `dungeoneer_auth_token` are silently ignored while stale `HttpOnly` cookies remain prioritized by `middleware.ts`; (3) an asynchronous `logout()`/`clearAuth()` race condition where an unawaited `POST /api/auth/logout` clears newly created login sessions after completion; and (4) `AuthController.getProfile` (`GET /api/auth/me`) ignoring the auth cookie and gateway `X-User-Id` header. This change resolves all four defects, fixes identical latent bugs in registration, logout, and role-mutation flows, and provides seamless handling for browsers with legacy stale `HttpOnly` cookies.

## Grouped Bugs & Symptoms

- **Bug 1 (Critical Blocker):** Clicking *"Desvendar os Mistérios"* on `/login` with a registered email and password succeeds on `POST /api/auth/login` but repeatedly redirects the user back to `/login` (or `/login?redirect=%2Fcharacters`), blocking access to `/characters` and `/profile`.

## Root Cause Analysis (Causa Raiz)

1. **Next.js 16 Client Router Prefetch Cache + Soft Navigation (`router.push`)**
   - `dungeoneer-frontend/app/page.tsx` (`L33-L37`) renders `<Link href="/characters">` with default `prefetch={true}`. Before login, Next.js prefetches `/characters?_rsc=...`, and `dungeoneer-frontend/middleware.ts` (`L30-L38`) responds with `307 -> /login?redirect=%2Fcharacters`, which is cached in the Client Router Cache.
   - In `dungeoneer-frontend/components/login-form.tsx` (`L75-L96`), `onSubmit` navigates via soft `router.push(safeTarget)` without invalidating the router cache or doing a hard navigation, allowing Next.js to immediately replay the cached redirect to `/login`.
   - Additionally, when `redirectTarget` is absent, `persistAuthSession` sets `isAuthenticated = true`, firing `router.replace("/characters")` inside `useEffect` (`L70-L72`) concurrently with `router.push(safeTarget)` (`L86`).

2. **`HttpOnly` Cookie Shadowing & `document.cookie` Impotence (`dungeoneer_auth_token`)**
   - `auth-service/.../AuthController.java` (`createAuthCookie`, `L204-L212`) sets `dungeoneer_auth_token` with `HttpOnly=true; SameSite=Lax; Path=/`.
   - `dungeoneer-frontend/lib/api/auth.ts` (`L151-L152`, `deleteCookie` `L47-L52`) and `dungeoneer-frontend/lib/api/client.ts` (`L237`) attempt to write and delete `dungeoneer_auth_token` via `document.cookie`, which browsers silently ignore under RFC 6265 once an `HttpOnly` cookie with that name exists.
   - When `apiFetch` handles a `401` (`client.ts:230-252`), it clears `localStorage` and calls `window.location.assign('/login')` **without** invoking `POST /api/auth/logout`, leaving a stale `HttpOnly` `dungeoneer_auth_token` cookie intact.
   - `dungeoneer-frontend/middleware.ts` (`L23-L25`) checks `dungeoneer_auth_token` before `dungeoneer_token`. In cross-host setups (or when `dungeoneer_auth_token` holds a stale `HttpOnly` token that `document.cookie` cannot overwrite), `middleware.ts` reads the stale cookie and bounces the user back to `/login`.
   - `middleware.ts` (`L10-L12`) also decodes JWT payloads with raw `atob(base64)` without base64url `=` padding normalization or UTF-8 decoding.

3. **Async `logout()` / `clearAuth()` Race Condition Wiping New Login Sessions**
   - `dungeoneer-frontend/lib/api/auth.ts` (`L280-L301`) awaits `POST /api/auth/logout` **before** clearing `inMemoryToken`, `localStorage`, and cookies.
   - `dungeoneer-frontend/lib/hooks/use-auth.ts` (`L48-L53`, `L65-L68`) and `dungeoneer-frontend/components/login-form.tsx` (`L60-L66`) invoke `logout()` / `clearAuth()` **without `await`**, and `useAuth().logout()` calls `syncAuth()` synchronously while old tokens are still present in `localStorage`.
   - Any in-flight `POST /api/auth/logout` that resolves concurrently with or after a fresh `login()` emits `Set-Cookie: dungeoneer_auth_token=; Max-Age=0` and executes `localStorage.removeItem(...)` + `deleteCookie(...)` + `auth-state-change`, immediately wiping the newly created session and triggering a redirect back to `/login`.

4. **`GET /api/auth/me` Ignores Auth Cookie and Gateway `X-User-Id`**
   - `auth-service/.../AuthController.java` (`getProfile`, `L133-L144`) only inspects `@RequestHeader(value = "Authorization", required = false)` and ignores both the `dungeoneer_auth_token` cookie and the gateway-verified `X-User-Id` header (unlike `addRole`, `selfPromoteToDungeonMaster`, `toggleDungeonMasterRole`, and `updateAvatar`, which use `resolveCallerId(authHeader, xUserIdHeader)`).
   - Because every component mounting `useAuth()` (`Navbar`, `CharactersLayout`, `CharactersPage`, etc.) fires `GET /api/auth/me`, any request where `Authorization` is momentarily absent returns `401` even when the `HttpOnly` cookie was already authenticated by `JwtHeaderFilter`, triggering `apiFetch`'s global `window.location.assign('/login')`.

## Systemic Ripple Effects & Similar Latent Bugs (Repercussão no Código)

1. **Registration Flow (`dungeoneer-frontend/components/register-form.tsx`, `L52-L56, L90`):** Uses the same soft `router.push("/characters")` + concurrent `useEffect` `router.replace("/characters")` pattern vulnerable to cached prefetch redirects.
2. **Logout Flow (`dungeoneer-frontend/components/navbar.tsx`, `L35-L38`):** Calls `logout()` without `await` and immediately executes `router.push("/login")`. Because `clearAuth()` only wipes `localStorage` *after* the network call completes, `/login` mounts while `isAuthenticated` is still `true`, bouncing the logging-out user back to `/characters`.
3. **Role Mutation Endpoints (`auth-service/.../AuthController.java`, `L146-L188`):** `addRole`, `selfPromoteToDungeonMaster`, and `toggleDungeonMasterRole` return a refreshed JWT in `AuthResponseDto` without setting a new `Set-Cookie: dungeoneer_auth_token=...` header; because JS cannot overwrite `HttpOnly` cookies, `middleware.ts` and cookie-based gateway auth retain stale roles until next login.
4. **Oversized User Profile Cookies (`dungeoneer-frontend/lib/api/auth.ts`, `L157-L158`):** `persistAuthSession` writes `userJson` (which can include base64 `avatarUrl` up to 700,000 chars per `User.java:59`) into two cookies (`dungeoneer_auth_user`, `dungeoneer_user`), exceeding the 4KB cookie limit and risking browser cookie-jar eviction of auth cookies.
5. **Docker Build & Local CORS (`docker-compose.yml`, `dungeoneer-frontend/Dockerfile`):** `NEXT_PUBLIC_API_URL` is configured only at container runtime instead of as a Docker build `ARG`, and `CORS_ALLOWED_ORIGINS` in `docker-compose.yml` (`L50`) omits `http://127.0.0.1:3000`.

## Legacy Code & Data Adaptation Strategy (Adequação de Legado)

- **Database / Flyway Migrations:** **None required.** Existing `auth.users` records and schemas are unaffected; no Flyway migration is needed.
- **Browser / Legacy Session Adaptation:** Browsers with existing sessions prior to this fix may hold: (a) a stale or expired `HttpOnly` `dungeoneer_auth_token` cookie left behind by previous 401 redirects; (b) oversized `dungeoneer_auth_user`/`dungeoneer_user` cookies; and (c) cached Next.js prefetch redirects in open tabs.
- **Defensive Fallbacks:**
  - `clearAuth()` / `logout()` must clear in-memory state, `localStorage`, and JS-accessible cookies **synchronously first**, increment an auth-epoch counter, and fire `POST /api/auth/logout` with `keepalive: true` so stale `HttpOnly` cookies are purged server-side without ever racing a subsequent `login()`.
  - `apiFetch` 401 handling must trigger best-effort `POST /api/auth/logout` before redirecting to `/login` so legacy `HttpOnly` cookies are cleared.
  - `middleware.ts` must evaluate both `dungeoneer_auth_token` and `dungeoneer_token` safely (picking whichever is valid and non-expired rather than short-circuiting on a stale `dungeoneer_auth_token`), using proper base64url padding and UTF-8 decoding.
  - `persistAuthSession` must stop writing `dungeoneer_auth_user` / `dungeoneer_user` cookies and proactively delete any legacy copies of those cookies on login/logout.

### Legacy Impact Matrix
| Legacy Artifact / Table | Discrepancy Identified | Adaptation / Migration Action |
|-------------------------|------------------------|-------------------------------|
| Browser `HttpOnly` `dungeoneer_auth_token` cookie | Left stale after 401 redirects; cannot be overwritten/deleted by `document.cookie` | Invoke best-effort `POST /api/auth/logout` on 401 and in `clearAuth()`; validate both cookies in `middleware.ts` (fallback to valid `dungeoneer_token` if `dungeoneer_auth_token` is stale/expired) |
| Browser `dungeoneer_auth_user` / `dungeoneer_user` cookies | Legacy cookies may store large base64 `avatarUrl` payloads (>4KB) causing cookie eviction | Stop writing user JSON to cookies; delete legacy user cookies during `persistAuthSession()` and `clearAuth()` |
| Existing `auth.users` DB records | None — password hashes, roles, and JWT signing are intact | No Flyway migration required |

## Scope

### In Scope
- Fix post-login and post-register navigation to prevent Next.js Client Router Cache redirect replay (`window.location.assign` + `prefetch={false}` on protected links + remove concurrent `useEffect` redirect race during form submit).
- Fix `clearAuth()` / `logout()` synchronous-first clearing, auth-epoch guard against stale async logout responses, and `await logout()` in `Navbar` and `LoginForm`.
- Fix `apiFetch` 401 handler to purge server-side `HttpOnly` cookie via best-effort `/api/auth/logout` and preserve safe `?redirect=` target when appropriate.
- Fix `middleware.ts` JWT base64url decoding (padding + UTF-8) and cookie validation fallback so a stale `HttpOnly` cookie never shadows a valid token.
- Stop writing oversized `UserProfile` JSON into cookies and clean up legacy `dungeoneer_auth_user` / `dungeoneer_user` cookies.
- Update `auth-service` `AuthController.getProfile` (`GET /api/auth/me`) to support gateway-verified `X-User-Id` and `dungeoneer_auth_token` cookie, and emit refreshed `Set-Cookie` on `addRole`, `selfPromoteToDungeonMaster`, and `toggleDungeonMasterRole`.
- Fix `docker-compose.yml` (`CORS_ALLOWED_ORIGINS` including `http://127.0.0.1:3000`, `NEXT_PUBLIC_API_URL` build arg alignment) and `dungeoneer-frontend/Dockerfile`.
- Add comprehensive unit, integration, and regression tests covering login, logout, middleware decoding, race conditions, and `AuthController` cookie/header parity.

### Out of Scope
- Migrating `useAuth()` to a full React Context / TanStack Query singleton provider across all pages (can be tracked as a separate performance optimization; immediate race conditions are fixed in `use-auth.ts` and `auth.ts`).
- Introducing refresh-token rotation or OAuth2/OIDC providers.

## Proposed Solution

### Technical Approach

1. **Frontend Auth State & Cookie Lifecycle (`lib/api/auth.ts`, `lib/api/client.ts`, `lib/hooks/use-auth.ts`)**
   - Introduce a monotonic `authSessionEpoch` counter in `lib/api/auth.ts`.
   - On `persistAuthSession()`: increment `authSessionEpoch`, store token + user in memory and `localStorage`, write only the lightweight JS fallback cookie `dungeoneer_token` (do not attempt to overwrite `HttpOnly` `dungeoneer_auth_token` via `document.cookie`, and stop writing `dungeoneer_auth_user` / `dungeoneer_user`, deleting any legacy copies), and emit `'auth-state-change'`.
   - On `clearAuth()` / `logout()`: capture `epoch = ++authSessionEpoch`, **synchronously** clear `inMemoryToken`, `localStorage`, and JS cookies (`dungeoneer_token`, legacy user cookies), emit `'auth-state-change'`, and only *then* call `POST /api/auth/logout` (with `skipAuth: true`). Never clear state *after* awaiting the network response; if `authSessionEpoch` changed during the call, treat the logout as superseded.
   - In `apiFetch` (`lib/api/client.ts`), on `401` for `!skipAuth` requests: invoke `clearAuth()` (which clears client state immediately and triggers server-side `HttpOnly` cookie expiration via `/api/auth/logout`) before `window.location.assign('/login')`.
   - In `useAuth()` (`lib/hooks/use-auth.ts`), make `logout()` `async` returning the `clearAuth()` promise, and guard `/api/auth/me` error handling against stale epochs.

2. **Navigation & Prefetch Cache Prevention (`components/login-form.tsx`, `components/register-form.tsx`, `components/navbar.tsx`, `app/page.tsx`, `app/characters/layout.tsx`)**
   - Add `prefetch={false}` on `<Link href="/characters">` (and `/profile`) in public/shared components (`app/page.tsx`, `components/navbar.tsx`).
   - In `LoginForm` and `RegisterForm`, track an `isSubmittingRef` / state flag so the `useEffect` authenticated redirect does not race with `onSubmit`, and navigate post-auth using `window.location.assign(safeTarget)` (hard navigation) so Next.js fetches `/characters` fresh with the new cookies instead of replaying a cached `307` prefetch redirect.
   - In `LoginForm`, `await logout()` before enabling/submitting or rely on synchronous clearing so stale session cleanup never races with login submission.
   - In `Navbar.handleLogout`, `await logout()` before navigating to `/login` (using `window.location.assign('/login')` to clear Client Router Cache cleanly).

3. **Middleware Cookie & JWT Validation (`dungeoneer-frontend/middleware.ts`)**
   - Fix `isJwtValidAndNotExpired` to normalize base64url padding (`=`) and decode UTF-8 safely before `JSON.parse`.
   - Validate `dungeoneer_auth_token` and `dungeoneer_token` independently: allow the request if **either** cookie contains a valid, non-expired JWT (preventing a stale/invalid `HttpOnly` `dungeoneer_auth_token` from shadowing a freshly issued valid `dungeoneer_token`).

4. **Backend Auth Controller Parity (`auth-service/.../AuthController.java`)**
   - Update `getProfile` (`GET /api/auth/me`) to resolve the caller via `resolveCallerId(authHeader, xUserIdHeader)` and also fall back to `@CookieValue(name = AUTH_COOKIE_NAME, required = false)` when `Authorization` and `X-User-Id` are absent.
   - Update `addRole`, `selfPromoteToDungeonMaster`, and `toggleDungeonMasterRole` to include `HttpHeaders.SET_COOKIE` via `createAuthCookie(response.accessToken())`, keeping the `HttpOnly` cookie synchronized with the newly issued JWT.

5. **Docker & Local Environment (`docker-compose.yml`, `dungeoneer-frontend/Dockerfile`)**
   - Pass `NEXT_PUBLIC_API_URL` as a Docker build `ARG` (defaulting to `""` for same-origin rewrites) and add `http://127.0.0.1:3000` to `CORS_ALLOWED_ORIGINS` in `docker-compose.yml`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/lib/api/auth.ts` | Modify | Sync-first `clearAuth()`, `authSessionEpoch` guard, stop writing oversized user cookies & `HttpOnly` cookie name via `document.cookie` |
| `dungeoneer-frontend/lib/api/client.ts` | Modify | Call `clearAuth()` (including best-effort `/api/auth/logout`) on 401 before redirecting |
| `dungeoneer-frontend/lib/hooks/use-auth.ts` | Modify | Async `logout()`, epoch-safe `/api/auth/me` error handling |
| `dungeoneer-frontend/components/login-form.tsx` | Modify | Hard navigation `window.location.assign(safeTarget)`, prevent dual `useEffect`/`onSubmit` redirect race, await stale session cleanup |
| `dungeoneer-frontend/components/register-form.tsx` | Modify | Hard navigation `window.location.assign("/characters")`, prevent dual redirect race |
| `dungeoneer-frontend/components/navbar.tsx` | Modify | `await logout()` before navigating to `/login`, `prefetch={false}` on protected links |
| `dungeoneer-frontend/app/page.tsx` | Modify | Add `prefetch={false}` on `<Link href="/characters">` |
| `dungeoneer-frontend/app/characters/layout.tsx` | Modify | Ensure redirect guard cooperates cleanly with auth state loading/transitions |
| `dungeoneer-frontend/middleware.ts` | Modify | Proper base64url padding/UTF-8 JWT decoding; validate either `dungeoneer_auth_token` or `dungeoneer_token` without stale-cookie shadowing |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/in/web/controller/AuthController.java` | Modify | `getProfile` accepts `X-User-Id` and auth cookie; `addRole`/`promote-dm`/`toggle-dm` return `Set-Cookie` |
| `docker-compose.yml` | Modify | Add `http://127.0.0.1:3000` to `CORS_ALLOWED_ORIGINS`; align `NEXT_PUBLIC_API_URL` build arg |
| `dungeoneer-frontend/Dockerfile` | Modify | Declare `ARG NEXT_PUBLIC_API_URL` for build-time parity |

### Data Model & API Changes (if applicable)
- **Database Schema:** No changes.
- **REST API (`auth-service`):**
  - `GET /api/auth/me`: Backwards-compatible enhancement — now resolves user identity from `Authorization: Bearer <token>`, gateway-verified `X-User-Id`, or `dungeoneer_auth_token` cookie.
  - `POST /api/auth/users/{userId}/roles`, `POST /api/auth/promote-dm`, `POST /api/auth/toggle-dm`: Backwards-compatible enhancement — now include `Set-Cookie: dungeoneer_auth_token=<newJwt>; Path=/; Max-Age=86400; HttpOnly; SameSite=Lax`.

## Acceptance Criteria

- [ ] **Given** an unauthenticated user who visited `/` (triggering links to `/characters`) and navigated to `/login` **When** they enter a registered email and password and click *"Desvendar os Mistérios"* **Then** `POST /api/auth/login` succeeds, session state and cookies are persisted, and the browser lands on `/characters` (or valid `redirect` target) without bouncing back to `/login`.
- [ ] **Given** a browser with a legacy stale/expired `HttpOnly` `dungeoneer_auth_token` cookie and legacy `dungeoneer_auth_user` cookie from a prior session **When** the user logs in with valid credentials on `/login` **Then** legacy user cookies are cleaned up, the valid session token is accepted by `middleware.ts` and `GET /api/auth/me`, and no redirect loop occurs.
- [ ] **Given** an unauthenticated user landing on `/login?redirect=%2Fcharacters` with stale `localStorage` tokens **When** the page clears the stale session and the user immediately submits valid login credentials **Then** an in-flight `POST /api/auth/logout` from stale cleanup does NOT wipe the newly created login session.
- [ ] **Given** an authenticated user clicking Logout in `Navbar` **When** logout executes **Then** local state is cleared synchronously, `/api/auth/logout` expires the `HttpOnly` cookie, and the user lands on `/login` without being bounced back to `/characters`.
- [ ] **Given** an authenticated user whose request to `GET /api/auth/me` carries only the `dungeoneer_auth_token` cookie or gateway `X-User-Id` header **When** `auth-service` handles the request **Then** it returns `200 OK` with `UserProfileDto` instead of `401 Unauthorized`.
- [ ] **Given** an authenticated user toggling or promoting to Dungeon Master role **When** `POST /api/auth/toggle-dm` or `POST /api/auth/promote-dm` succeeds **Then** the response sets an updated `HttpOnly` `dungeoneer_auth_token` cookie containing the new roles.
- [ ] **Given** a newly registered user submitting the registration form **When** `POST /api/auth/register` succeeds **Then** the browser navigates cleanly to `/characters` without replaying a cached unauthenticated redirect.

## Defensive Security & Validation Considerations

### Input Validation
- Retain strict open-redirect validation (`safeTarget` must start with `/` and not `//`) in `LoginForm` before calling `window.location.assign(safeTarget)`.
- `middleware.ts` continues validating JWT structure (3 segments, valid JSON payload, numeric `exp` strictly in the future) and fails closed (redirects to `/login`) on malformed tokens.

### Secret Isolation
- No secrets, JWT signing keys, or credentials are hardcoded; `JWT_SECRET` and `INTERNAL_SERVICE_SECRET` remain environment-injected.

### Authorization & Authentication Impact
- `GET /api/auth/me` only trusts `X-User-Id` when requests pass through the API Gateway (enforced by `InternalSecretFilter` verifying `X-Internal-Secret`), and validates JWT signatures via `TokenProviderPort` when reading `Authorization` or `dungeoneer_auth_token` cookie.
- Removing `UserProfile` JSON from cookies reduces client-side exposure of user metadata in HTTP headers on every request.
- `HttpOnly`, `SameSite=Lax`, and `Path=/` attributes remain preserved on `dungeoneer_auth_token`.

### Other Security Risks
- **Session Fixation / Race Condition:** Mitigated by `authSessionEpoch` preventing delayed logout responses from corrupting active sessions and by calling `/api/auth/logout` on 401 to purge stale `HttpOnly` cookies.
- **Open Redirect:** Mitigated by sanitizing `redirect` query param before `window.location.assign`.

## Testing Strategy & Shift-Left Plan

### Regression & Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TR-01 | Login form submit with valid credentials after visiting `/` redirects to `/characters` via hard navigation without loop | Frontend Unit (Vitest) & E2E (Playwright) | `window.location.assign('/characters')` called once; user remains authenticated on `/characters` |
| TR-02 | `middleware.ts` allows `/characters` when `dungeoneer_auth_token` is expired/stale (`HttpOnly` legacy simulation) but `dungeoneer_token` is valid | Frontend Unit (Vitest) | Middleware returns `NextResponse.next()` instead of redirecting to `/login` |
| TR-03 | `clearAuth()` followed immediately by `persistAuthSession()` while `/api/auth/logout` resolves late does not wipe the new session | Frontend Unit (Vitest) | `getToken()` and `localStorage` retain the new login token |
| TR-04 | `AuthController.getProfile` succeeds with `X-User-Id` header or `dungeoneer_auth_token` cookie without `Authorization` header | Backend MockMvc (JUnit 5) | Returns `200 OK` with `UserProfileDto` |
| TR-05 | `AuthController` role endpoints (`addRole`, `promote-dm`, `toggle-dm`) return `Set-Cookie: dungeoneer_auth_token=...` | Backend MockMvc (JUnit 5) | Response contains `Set-Cookie` with updated JWT and `HttpOnly` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `middleware.ts` decodes JWT payloads containing unpadded base64url strings and UTF-8 characters (e.g., accented names) | Frontend Unit (Vitest) | Valid non-expired token passes; expired/malformed token redirects to `/login` |
| TE-02 | `LoginForm` rejects malicious `redirect=//evil.com` or `redirect=https://evil.com` query params | Frontend Unit (Vitest) | Falls back to `/characters` |
| TE-03 | `persistAuthSession` with 500KB base64 `avatarUrl` does not write user JSON cookies and removes legacy `dungeoneer_auth_user`/`dungeoneer_user` cookies | Frontend Unit (Vitest) | Only lightweight `dungeoneer_token` cookie written; no >4KB cookie |
| TE-04 | `Navbar` logout awaits cleanup before navigating to `/login` and does not bounce back to `/characters` | Frontend Unit (Vitest) | State cleared synchronously before redirect to `/login` |
| TE-05 | `apiFetch` 401 triggers best-effort `/api/auth/logout` before redirecting to `/login` | Frontend Unit (Vitest) | `/api/auth/logout` called and local state cleared before redirect |

### Test Commands
- **Backend tests:** `cd auth-service/backend && mvn clean test`
- **Frontend tests:** `cd dungeoneer-frontend && npm test`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Hard navigation (`window.location.assign`) causes brief full-page reload after login/register | High | Low | Acceptable UX trade-off on auth boundary; guarantees clean Next.js Client Router Cache and fresh middleware evaluation |
| `window.location.assign` is read-only in jsdom for existing Vitest unit tests | Med | Low | Wrap navigation in a small testable helper (e.g., `navigateTo(url)`) so unit tests can mock/spy cleanly without breaking jsdom |
| Calling `/api/auth/logout` inside `apiFetch` 401 handler could cause infinite 401 recursion if logout ever returns 401 | Low | High | Pass `skipAuth: true` and guard against re-entrancy when `/api/auth/logout` is called |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Updates `[RF-04]` authentication session management contract: synchronous-first logout clearing with epoch guard, elimination of oversized user cookies and `HttpOnly` cookie overwrite attempts, `prefetch={false}` on protected links, hard navigation on auth transitions, and resilient base64url/dual-cookie validation in `middleware.ts`.

### `specs/system-architecture-delta.md`
- **Target Canonical Spec:** `openspec/specs/system-architecture.md`
- **Summary of Updates:** Documents `auth-service` `/api/auth/me` authentication parity (`Authorization`, `X-User-Id`, `dungeoneer_auth_token` cookie), `Set-Cookie` refresh on role-mutation endpoints, and local Docker CORS/build-arg conventions.
