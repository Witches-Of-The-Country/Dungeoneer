# Tasks: `004-fix-frontend-container-request-logging`

> **Proposal:** `openspec/changes/004-fix-frontend-container-request-logging/proposal.md`
> **Execution Order:** `004` (Low)
> **Status:** archived

---

## Phase 1 — Zero-Dependency HTTP Request Logger & Dockerfile
- [x] **1.1** Create `dungeoneer-frontend/scripts/http-logger.cjs` hooking `http.Server.prototype.emit` for `'request'` events in production (`NODE_ENV === 'production'`), logging `[ISO] METHOD /sanitized-path STATUS Xms` to `stdout`, stripping query strings & CR/LF control characters, and filtering static assets unless `LOG_STATIC_ASSETS=true`.
- [x] **1.2** Update `dungeoneer-frontend/Dockerfile` to copy `scripts/http-logger.cjs`, set `ENV NODE_OPTIONS="--require ./scripts/http-logger.cjs"`, and replace `CMD ["npm", "start"]` with `CMD ["node", "node_modules/next/dist/bin/next", "start"]`.

## Phase 2 — Shift-Left Automated Tests & Verification
- [x] **2.1** Create `dungeoneer-frontend/__tests__/http-logger.test.ts` covering log format, query string sanitization, CR/LF log-injection stripping, `LOG_STATIC_ASSETS` toggle, and idempotent installation guard.
- [x] **2.2** Run `npm --prefix dungeoneer-frontend test`, `npm --prefix dungeoneer-frontend run lint`, and `npm --prefix dungeoneer-frontend run build` and verify green.
- [x] **2.3** Smoke-test `docker compose build dungeoneer-frontend` and confirm `docker logs -f` outputs HTTP request lines on `GET /` and `GET /login`.

## Phase 3 — Review & Archival Gate
- [x] **3.1** Verify all acceptance criteria in `proposal.md` and `specs/infrastructure-and-testing-delta.md`.
- [x] **3.2** Archive change via `sdd-spec-archive` once complete.
