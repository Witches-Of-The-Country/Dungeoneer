# Delta Spec: `infrastructure-and-testing`

> **Change ID:** `004-fix-frontend-container-request-logging`
> **Target Canonical Spec:** `openspec/specs/infrastructure-and-testing.md`
> **Change Type:** Modify

## Architectural Updates

### Frontend Container HTTP Request Logging (`dungeoneer-frontend/Dockerfile`)
- `dungeoneer-frontend/Dockerfile` preloads zero-dependency `scripts/http-logger.cjs` via `NODE_OPTIONS="--require ./scripts/http-logger.cjs"` and executes `next start` directly via `node` as PID 1 (`CMD ["node", "node_modules/next/dist/bin/next", "start"]`).
- Incoming HTTP requests in production containers emit single-line access logs (`timestamp`, `method`, sanitized `pathname`, `statusCode`, `durationMs`) to `stdout` visible in `docker logs -f`, stripping query parameters and control characters and omitting `/_next/static/*` assets unless `LOG_STATIC_ASSETS=true`.
