# Tasks: 010-fix-auth-login-redirect-loop

> **Change ID:** `010-fix-auth-login-redirect-loop`
> **Execution Order:** `010`
> **Spec Proposal:** [proposal.md](./proposal.md)

---

## 1. Legacy Session & Cookie Adaptation Tasks

- [x] **1.1** Audit and remove all `document.cookie` writes/deletes targeting the `HttpOnly`-owned `dungeoneer_auth_token` cookie in `dungeoneer-frontend/lib/api/auth.ts` and `dungeoneer-frontend/lib/api/client.ts`.
- [x] **1.2** Stop writing `dungeoneer_auth_user` and `dungeoneer_user` cookies in `persistAuthSession()` (`dungeoneer-frontend/lib/api/auth.ts`) and proactively expire any legacy copies of those cookies on login and logout so large base64 `avatarUrl` payloads never exceed the 4KB cookie limit.
- [x] **1.3** Update `dungeoneer-frontend/middleware.ts` to validate `dungeoneer_auth_token` and `dungeoneer_token` independently (allowing the request if either cookie contains a valid, non-expired JWT) and fix base64url `=` padding + UTF-8 decoding in `isJwtValidAndNotExpired`.

## 2. Implementation Tasks

### Frontend (`dungeoneer-frontend`)
- [x] **2.1** Add monotonic `authSessionEpoch` guard in `dungeoneer-frontend/lib/api/auth.ts`; refactor `clearAuth()` / `logout()` to clear `inMemoryToken`, `localStorage`, and JS cookies **synchronously before** firing `POST /api/auth/logout` (`skipAuth: true`, `keepalive: true`), ensuring late logout responses never clear a newer login session.
- [x] **2.2** Update `apiFetch` 401 handler in `dungeoneer-frontend/lib/api/client.ts` to invoke `clearAuth()` (purging server-side `HttpOnly` cookie via best-effort `/api/auth/logout` without 401 recursion) before redirecting to `/login`.
- [x] **2.3** Update `dungeoneer-frontend/lib/hooks/use-auth.ts` so `logout()` returns the `clearAuth()` promise cleanly and `/api/auth/me` error handling respects the auth epoch without racing active logins.
- [x] **2.4** Update `dungeoneer-frontend/components/login-form.tsx` to eliminate the concurrent `useEffect`/`onSubmit` redirect race, sanitize `redirect` target, and perform a hard navigation (`window.location.assign(safeTarget)` via a testable helper) after `login()` succeeds.
- [x] **2.5** Update `dungeoneer-frontend/components/register-form.tsx` to eliminate the concurrent `useEffect`/`onSubmit` redirect race and perform a hard navigation (`window.location.assign("/characters")`) after `register()` succeeds.
- [x] **2.6** Update `dungeoneer-frontend/components/navbar.tsx` to `await logout()` before navigating to `/login` (hard navigation) and add `prefetch={false}` to protected links (`/characters`, `/profile`).
- [x] **2.7** Update `dungeoneer-frontend/app/page.tsx` to add `prefetch={false}` on `<Link href="/characters">` so Next.js does not cache unauthenticated `307 -> /login` redirects.
- [x] **2.8** Verify `dungeoneer-frontend/app/characters/layout.tsx` cooperates cleanly with auth loading and post-login hydration without premature redirects.

### Backend (`auth-service`)
- [x] **2.9** Update `AuthController.getProfile` (`GET /api/auth/me`) in `auth-service/backend/src/main/java/com/dungeoneer/auth/adapter/in/web/controller/AuthController.java` to resolve caller identity via `resolveCallerId(authHeader, xUserIdHeader)` and fallback to `@CookieValue(name = AUTH_COOKIE_NAME, required = false)`.
- [x] **2.10** Update `addRole`, `selfPromoteToDungeonMaster`, and `toggleDungeonMasterRole` in `AuthController.java` to emit `HttpHeaders.SET_COOKIE` via `createAuthCookie(response.accessToken())`.

### Infrastructure (`docker-compose.yml` & `Dockerfile`)
- [x] **2.11** Add `http://127.0.0.1:3000` to `CORS_ALLOWED_ORIGINS` in `docker-compose.yml` and declare `ARG NEXT_PUBLIC_API_URL` in `dungeoneer-frontend/Dockerfile` aligned with `docker-compose.yml`.

## 3. Test Tasks (Shift-Left Regression & Edge Cases)

- [x] **3.1** Add/update Vitest unit tests for `dungeoneer-frontend/middleware.ts` covering: stale `dungeoneer_auth_token` + valid `dungeoneer_token` fallback (TR-02), unpadded base64url + UTF-8 JWT payload decoding (TE-01), and expired/malformed token redirect.
- [x] **3.2** Add/update Vitest unit tests for `dungeoneer-frontend/lib/api/auth.ts` and `client.ts` covering: `clearAuth()` + immediate `persistAuthSession()` race protection (TR-03), no >4KB user cookies written + legacy user cookie cleanup (TE-03), and 401 best-effort `/api/auth/logout` without recursion (TE-05).
- [x] **3.3** Add/update Vitest unit tests for `LoginForm`, `RegisterForm`, and `Navbar` covering: single hard navigation after login/register (TR-01), open-redirect sanitization (TE-02), and `Navbar` logout awaiting cleanup before `/login` (TE-04).
- [x] **3.4** Add/update MockMvc tests in `auth-service` for `AuthController` covering: `GET /api/auth/me` via `X-User-Id` and via `dungeoneer_auth_token` cookie (TR-04), and `Set-Cookie` emission on `addRole`, `promote-dm`, and `toggle-dm` (TR-05).
- [x] **3.5** Run full backend (`cd auth-service/backend && mvn clean verify`) and frontend (`cd dungeoneer-frontend && npm test && npm run build`) suites and verify all pass with coverage thresholds met.

## 4. Documentation & Review Gate Tasks

- [x] **4.1** Validate proposal via `sdd-spec-validate` before implementation begins.
- [x] **4.2** After implementation and verification, consolidate delta specs into `openspec/specs/frontend-web-app.md` and `openspec/specs/system-architecture.md` via `sdd-spec-archive`.
