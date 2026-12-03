# Delta Specification: System Architecture

> **Change ID:** `010-fix-auth-login-redirect-loop`
> **Target Canonical Spec:** `openspec/specs/system-architecture.md`
> **Affected Section:** Authentication Service (`auth-service`) & Local Gateway/Docker Configuration

---

## Added / Modified Requirements

### 1. `auth-service` Cookie & Header Authentication Parity (`AuthController`)
- `GET /api/auth/me` (`AuthController.getProfile`) MUST resolve caller identity consistently with all other authenticated `auth-service` endpoints:
  1. `Authorization: Bearer <jwt>` header (validated via `TokenProviderPort`), OR
  2. Gateway-verified `X-User-Id` header (protected by `InternalSecretFilter` verifying `X-Internal-Secret`), OR
  3. `dungeoneer_auth_token` `HttpOnly` cookie (validated via `TokenProviderPort`).
- Role-mutation endpoints that mint a new JWT (`POST /api/auth/users/{userId}/roles`, `POST /api/auth/promote-dm`, `POST /api/auth/toggle-dm`) MUST include `Set-Cookie: dungeoneer_auth_token=<newJwt>; Path=/; Max-Age=86400; HttpOnly; SameSite=Lax` in the HTTP response so cookie-based authentication and Next.js edge middleware stay synchronized with the updated roles.

### 2. Local Docker & CORS Configuration
- `docker-compose.yml` MUST include `http://127.0.0.1:3000` alongside `http://localhost:3000` in `api-gateway` `CORS_ALLOWED_ORIGINS` to prevent local loopback cross-origin credential failures.
- `dungeoneer-frontend/Dockerfile` MUST declare `ARG NEXT_PUBLIC_API_URL=""` so build-time API base URL behavior is explicit and aligned with `docker-compose.yml` same-origin rewrites.
