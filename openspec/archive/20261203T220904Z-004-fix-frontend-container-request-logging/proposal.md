# Bugfix Proposal: Frontend Docker Container HTTP Request Logging

> **Change ID:** `004-fix-frontend-container-request-logging`
> **Execution Order:** `004`
> **Type:** Bugfix & Infrastructure Observability
> **Priority:** Low
> **Status:** draft
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Enables structured, single-line HTTP request/response access logs (`timestamp`, `method`, `path`, `statusCode`, `durationMs`) to `stdout` in the `dungeoneer-frontend` Docker container so `docker logs -f` immediately displays incoming requests, without adding external npm dependencies or breaking Vercel/Next.js builds.

## Grouped Bugs & Symptoms

- **Bug 1 (Infra #1):** Running `docker logs -f` on the `dungeoneer-frontend` container only prints the Next.js startup banner (`next start`) and never shows incoming HTTP request logs.

## Root Cause Analysis (Causa Raiz)

1. **`next start` Suppresses HTTP Access Logs in Production:**
   - `dungeoneer-frontend/Dockerfile` (lines 28–39) runs `NODE_ENV=production` with `CMD ["npm", "start"]` (`next start` on Next.js 16.2.6). Unlike `next dev`, Next.js's production HTTP server emits no per-request access logs to `stdout`.
2. **No Logging in `middleware.ts` & Narrow Matcher:**
   - `dungeoneer-frontend/middleware.ts` only handles JWT validation on `['/characters/:path*', '/profile/:path*']` and cannot observe final HTTP response status codes or response latencies.
3. **`npm start` PID 1 Wrapping:**
   - `CMD ["npm", "start"]` runs `npm` as PID 1 instead of executing `next start` directly via `node`, delaying `SIGTERM` shutdown signals in Docker Compose.

## Systemic Ripple Effects & Similar Latent Bugs (Repercussão no Código)

- **Backend Access Logs (Observed / Out of Scope):** `api-gateway`, `auth-service`, and `player-character-service` also lack Tomcat/Spring HTTP access logs by default; noted for a separate backend observability task.
- **Browser API Calls in Docker Compose:** Because `NEXT_PUBLIC_API_URL=http://localhost:9090` routes browser API calls directly to `api-gateway:9090`, only SSR/page/asset requests hit `dungeoneer-frontend:3000` (which will now be logged clearly in `docker logs -f`).

## Legacy Code & Data Adaptation Strategy (Adequação de Legado)

### Legacy Impact Matrix
| Legacy Artifact / Table | Discrepancy Identified | Adaptation / Migration Action |
|-------------------------|------------------------|-------------------------------|
| `dungeoneer-frontend/Dockerfile` | Runs `CMD ["npm", "start"]` with no HTTP access logger | Preload zero-dependency `scripts/http-logger.cjs` via `NODE_OPTIONS="--require ./scripts/http-logger.cjs"` and invoke `CMD ["node", "node_modules/next/dist/bin/next", "start"]` as PID 1 |
| Vercel Production Deployment | Uses `next build` directly (ignores `Dockerfile`) | Keep `next.config.ts` and `package.json` `"build"` / `"start"` completely untouched → 100% Vercel-compatible |
| Database / Domain Data | None | Zero database or Flyway impact |

## Scope

### In Scope
- Create zero-dependency CommonJS HTTP request logger preload `dungeoneer-frontend/scripts/http-logger.cjs` hooking `http.Server.prototype.emit` for `'request'` events in production (`NODE_ENV === 'production'`, toggleable via `DISABLE_REQUEST_LOGS=true`).
- Emit single-line stdout logs on `res.on('finish')`: `[ISO-8601] METHOD /pathname STATUS durationMs` (stripping query strings to avoid leaking sensitive query params/tokens, and optionally skipping `/_next/static/`, `/_next/image/`, `/favicon.ico` unless `LOG_STATIC_ASSETS=true`).
- Update `dungeoneer-frontend/Dockerfile` to copy `scripts/http-logger.cjs`, set `ENV NODE_OPTIONS="--require ./scripts/http-logger.cjs"`, and run `CMD ["node", "node_modules/next/dist/bin/next", "start"]`.
- Add unit tests for `http-logger.cjs` verifying formatting, query sanitization, and static asset filtering.

### Out of Scope
- Modifying `next.config.ts`, `middleware.ts`, `package.json` dependencies, or Vercel deployment behavior.
- Configuring Tomcat/Spring access logs on `api-gateway` / backend microservices.

## Proposed Solution

### Technical Approach
1. **Zero-Dependency Preload (`dungeoneer-frontend/scripts/http-logger.cjs`):**
   - Export pure helper functions (`shouldLogPath(pathname, logStaticAssets)`, `sanitizePath(rawUrl)`, `formatLogLine(method, pathname, statusCode, durationMs, now)`) for direct unit testing, plus `installHttpLogger(httpModule)` invoked automatically when required in production (`NODE_ENV === 'production'` and `DISABLE_REQUEST_LOGS !== 'true'`).
   - Hook `http.Server.prototype.emit` idempotently (guarded by a Symbol flag to avoid double-wrapping) so on `'request'` it records `process.hrtime.bigint()`, attaches a `res.once('finish', ...)` listener, and writes a newline-terminated log entry to `process.stdout`.
2. **Dockerfile Update (`dungeoneer-frontend/Dockerfile`):**
   - Copy `scripts/http-logger.cjs` into the `runner` stage.
   - Configure `ENV NODE_OPTIONS="--require ./scripts/http-logger.cjs"`.
   - Replace `CMD ["npm", "start"]` with `CMD ["node", "node_modules/next/dist/bin/next", "start"]`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/scripts/http-logger.cjs` | Create | Zero-dependency Node HTTP request/response stdout logger preload |
| `dungeoneer-frontend/Dockerfile` | Modify | Copy `scripts/http-logger.cjs`, set `NODE_OPTIONS`, invoke `next start` directly via `node` |
| `dungeoneer-frontend/__tests__/http-logger.test.ts` | Create | Unit tests for log formatting, query sanitization, and static asset filtering |

### Data Model & API Changes
- None.

## Acceptance Criteria

- [ ] **Given** the `dungeoneer-frontend` container built from `dungeoneer-frontend/Dockerfile` **When** an HTTP request (`GET /`, `GET /login`, `GET /characters`) hits port `3000` **Then** `docker logs -f` immediately outputs a single-line log entry containing timestamp, HTTP method, sanitized path, HTTP status code, and duration in `ms`.
- [ ] **Given** a request with query parameters (e.g., `/login?token=secret123`) **When** logged by `http-logger.cjs` **Then** query parameters are stripped so secrets/tokens are never written to container logs.
- [ ] **Given** default container environment (`LOG_STATIC_ASSETS` unset) **When** requests hit `/_next/static/*` or `/favicon.ico` **Then** noisy static asset requests are omitted unless `LOG_STATIC_ASSETS=true` is set.
- [ ] **Given** CI/Vercel build (`npm run lint`, `npm test`, `npm run build`) **When** executed **Then** all checks pass with zero new npm dependencies.

## Defensive Security & Validation Considerations

### Input Validation
- Handle malformed `req.url` values safely (`try/catch` fallback to `'/'`) so logger errors never crash or abort an HTTP request.

### Secret Isolation
- Strip query strings and never log `Authorization`, `Cookie`, or `Set-Cookie` headers to `stdout`.

### Authorization & Authentication Impact
- None; read-only observability hook on `res.on('finish')`.

### Other Security Risks
- Guard against log injection by stripping CR/LF (`\r`, `\n`) characters from logged paths and methods.

## Testing Strategy & Shift-Left Plan

### Regression & Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TR-01 | Simulated HTTP request (`GET /characters`, status `200`) through `installHttpLogger` | Unit (Vitest) | Writes formatted single-line log with status `200` and `ms` latency to stdout |
| TR-02 | Request with query string `/login?redirect=/characters&token=abc` | Unit (Vitest) | Logs only `/login` (query stripped) |
| TR-03 | Docker build + `curl http://localhost:3000/login` + `docker logs` | Manual / Infra Verification | Request line appears immediately in `docker logs` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Static asset `/_next/static/chunk.js` with `LOG_STATIC_ASSETS` unset vs `'true'` | Unit (Vitest) | Skipped by default; logged when `'true'` |
| TE-02 | Path containing `\r\n` log-injection characters | Unit (Vitest) | Control characters stripped before stdout write |

### Test Commands
- **Frontend tests:** `npm --prefix dungeoneer-frontend test`
- **Frontend build:** `npm --prefix dungeoneer-frontend run build`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Double-wrapping `http.Server.prototype.emit` if preloaded twice | Low | Low | Guard installation with a `Symbol.for('dungeoneer.httpLoggerInstalled')` flag |
| Next.js internal `next/dist/bin/next` path changes on future major upgrade | Low | Low | Verify in Docker build smoke test during CI/local build |

## Specification Changes & Delta Stubs

### `specs/infrastructure-and-testing-delta.md`
- **Target Canonical Spec:** `openspec/specs/infrastructure-and-testing.md`
- **Summary of Updates:** Document `dungeoneer-frontend` Docker container HTTP request stdout logging (`scripts/http-logger.cjs` via `NODE_OPTIONS`) and direct `node` PID 1 invocation.
