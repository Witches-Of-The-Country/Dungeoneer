# Delta Spec: `system-architecture`

> **Change ID:** `perf-01-vps-infra-and-gateway`
> **Target Canonical Spec:** `openspec/specs/system-architecture.md`
> **Change Type:** Modify

## Architectural Updates
- Configure `api-gateway` WebMVC gateway with Apache HttpClient 5 connection pooling, keep-alive, and explicit `connect-timeout` / `read-timeout`.
- Propagate `X-Request-Id` correlation headers and emit `Access-Control-Max-Age: 3600` on CORS and 401/403 responses.
- Enforce fail-closed `InternalGatewaySecretFilter` in `prod` profiles (constant-time `MessageDigest.isEqual` + `ProblemDetail` JSON via `ObjectMapper`), restrict `LocalAuthHeaderFilter` to `@Profile({"dev", "local"})`, and add `Content-Security-Policy` in `JwtHeaderFilter`.
