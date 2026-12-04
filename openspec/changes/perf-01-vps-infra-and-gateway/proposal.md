# Proposal: Perf 01 — VPS Infra, Gateway Resilience & Perimeter Security

> **Change ID:** `perf-01-vps-infra-and-gateway`
> **Status:** draft
> **Author:** @antigravity (via QA Performance Assessment)
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Eliminate network, HTTP client, CORS preflight, compression, and container runtime bottlenecks in `api-gateway` and backend `Dockerfile`/`application-prod` configurations, while closing critical perimeter security gaps (`INTERNAL_GATEWAY_SECRET` fail-open defaults, baked-in `JWT_SECRET` dev fallbacks, and unverified `LocalAuthHeaderFilter` in production) identified during the VPS >1000ms–2000ms latency assessment.

## Motivation

In local development, `api-gateway` and downstream services run on `localhost` without CPU/memory limits or WAN/TLS round-trips. On the VPS, every action exhibits >1000ms–2000ms delays and perimeter security is weakened by:
- `api-gateway` lacking a pooled HTTP client (`httpclient5`), connect/read timeouts, keep-alive tuning, HTTP Gzip compression, `Access-Control-Max-Age` preflight caching, `-Djava.net.preferIPv4Stack=true`, and request timing/correlation observability (`X-Request-Id`).
- `JwtHeaderFilter` re-instantiating `MACVerifier` per request, wrapping `/actuator/**`, and building 401/403 JSON via unescaped `String.format`.
- Absence of `application-prod.*` profiles (leaving Swagger UI enabled and hardcoded dev secret fallbacks active).
- `InternalGatewaySecretFilter` failing open when `INTERNAL_GATEWAY_SECRET` is empty, and `LocalAuthHeaderFilter` decoding unverified JWTs in production.

## Scope

### In Scope
- **`api-gateway` HTTP Client & Gateway Tuning:** Add `org.apache.httpcomponents.client5:httpclient5`, configure connection pooling, keep-alive, `connect-timeout` (2s) and `read-timeout` (10s).
- **`api-gateway` Network & Payload Optimization:** Enable HTTP response compression (`application/json`, `application/problem+json`), set `Access-Control-Max-Age` (3600s) in `CorsConfig` and `JwtHeaderFilter`, and reuse a single `JWSVerifier` instance + skip `/actuator/**` in `JwtHeaderFilter`.
- **Observability:** Add `X-Request-Id` correlation propagation and request-duration logging (`%D` Tomcat access log or filter MDC) in `api-gateway` and `spring-boot-starter-actuator` in `auth-service` and `player-character-service`.
- **Security Hardening:** Remove hardcoded dev secret fallbacks from non-dev profiles (`application-prod.*`), fail closed on blank `INTERNAL_GATEWAY_SECRET` in `prod`, use `MessageDigest.isEqual` and Jackson `ProblemDetail` serialization in `InternalGatewaySecretFilter` and `JwtHeaderFilter`, and restrict `LocalAuthHeaderFilter` to `@Profile({"dev", "local"})`.
- **Container & CI:** Add `-Djava.net.preferIPv4Stack=true`, non-root `USER spring` (`auth-service`, `player-character-service`), `HEALTHCHECK`, and CI test workflows for `api-gateway` and `auth-service`.

### Out of Scope
- SQL/JPA query optimization, N+1 batching, and Caffeine cache changes (covered by `perf-02-backend-sql-and-cache`).
- Frontend React Query deduplication, optimistic updates, and Next.js proxy changes (covered by `perf-03-frontend-ux-and-dedup`).
- Already-applied `docker-compose.portainer.yml` edits.

## Proposed Solution

### Approach
1. **Pooled HTTP & Timeouts in `api-gateway`:** Add `httpclient5` to `api-gateway/backend/pom.xml` and configure `spring.cloud.gateway.server.webmvc.http-client.*` alongside Tomcat thread/keep-alive and response compression settings in `application.properties` / `application-prod.properties`.
2. **Filter & CORS Cleanup:** Cache `MACVerifier` once in `JwtHeaderFilter`'s constructor, override `shouldNotFilter` for `/actuator/**`, replace `String.format` error responses with `ObjectMapper` + `ProblemDetail`, and centralize CORS `max-age` (`3600L`) across `CorsConfig` and `JwtHeaderFilter`.
3. **Production Profiles & Fail-Closed Perimeter:** Introduce `application-prod.*` across `api-gateway`, `auth-service`, and `player-character-service` disabling Swagger UI by default (`${SWAGGER_ENABLED:false}`), enforcing non-empty `JWT_SECRET` / `INTERNAL_GATEWAY_SECRET`, and restricting `LocalAuthHeaderFilter` to `dev`/`local` profiles. Harden `InternalGatewaySecretFilter` with `MessageDigest.isEqual` and non-empty check in `prod`.
4. **Containers & Observability:** Standardize backend `Dockerfile`s with non-root `spring` user, `HEALTHCHECK`, and `-Djava.net.preferIPv4Stack=true` in `JAVA_OPTS`, and add `spring-boot-starter-actuator` to `auth-service` and `player-character-service`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `api-gateway/backend/pom.xml` | Modify | Add `org.apache.httpcomponents.client5:httpclient5` for WebMVC Gateway HTTP client pooling |
| `api-gateway/backend/src/main/resources/application.properties` | Modify | Configure `spring.cloud.gateway.server.webmvc.http-client.*` (pooling, keep-alive, connect/read timeouts), `server.compression.*` (gzip), Tomcat `%D` access log, and `X-Request-Id` MDC logging pattern |
| `api-gateway/backend/src/main/resources/application-prod.properties` | Create | Remove dev secret fallbacks for `jwt.secret` and `internal.gateway.secret`; disable Swagger UI / OpenAPI docs by default |
| `api-gateway/backend/src/main/java/com/dungeoneer/api_gateway/config/CorsConfig.java` | Modify | Set `config.setMaxAge(3600L)` (`Access-Control-Max-Age: 3600`) |
| `api-gateway/backend/src/main/java/com/dungeoneer/api_gateway/security/JwtHeaderFilter.java` | Modify | Reuse single `MACVerifier`, skip `/actuator/**` via `shouldNotFilter`, serialize 401/403 `ProblemDetail` via `ObjectMapper`, add `Content-Security-Policy` and `Access-Control-Max-Age: 3600` |
| `api-gateway/backend/src/main/java/com/dungeoneer/api_gateway/security/RequestIdFilter.java` | Create | `OncePerRequestFilter` reading/generating `X-Request-Id`, binding to MDC, and echoing on response |
| `api-gateway/Dockerfile` | Modify | Add `HEALTHCHECK` (`/actuator/health`) and `-Djava.net.preferIPv4Stack=true` |
| `auth-service/backend/pom.xml` | Modify | Add `spring-boot-starter-actuator` |
| `auth-service/backend/src/main/resources/application-prod.properties` | Create | Require `SPRING_DATASOURCE_PASSWORD`, `JWT_SECRET`, `INTERNAL_GATEWAY_SECRET` without dev fallbacks; disable Swagger by default; set `auth.cookie.secure=true` |
| `auth-service/backend/src/main/java/com/dungeoneer/auth/core/config/InternalGatewaySecretFilter.java` | Modify | Fail closed in `prod` when secret is blank; `MessageDigest.isEqual`; serialize 403 `ProblemDetail` via `ObjectMapper` |
| `auth-service/Dockerfile` | Modify | Add `HEALTHCHECK` (`/actuator/health`) and `-Djava.net.preferIPv4Stack=true` |
| `player-character-service/backend/pom.xml` | Modify | Add `spring-boot-starter-actuator` |
| `player-character-service/backend/src/main/resources/application-prod.yml` | Create | Require `INTERNAL_GATEWAY_SECRET` and datasource secrets without dev fallbacks; disable Swagger by default |
| `player-character-service/backend/src/main/java/com/dungeoneer/core/config/InternalGatewaySecretFilter.java` | Modify | Fail closed in `prod` when secret is blank; `MessageDigest.isEqual`; serialize 403 `ProblemDetail` via `ObjectMapper` |
| `player-character-service/backend/src/main/java/com/dungeoneer/core/config/LocalAuthHeaderFilter.java` | Modify | Restrict to `@Profile({"dev", "local"})` |
| `player-character-service/Dockerfile` | Modify | Add non-root `spring:spring` user, `HEALTHCHECK` (`/actuator/health`), and `-Djava.net.preferIPv4Stack=true` |
| `api-gateway/backend/src/test/java/com/dungeoneer/api_gateway/security/JwtHeaderFilterTest.java` | Modify | Test `/actuator/**` bypass, `ProblemDetail` JSON escaping, CSP, and `Access-Control-Max-Age` |
| `api-gateway/backend/src/test/java/com/dungeoneer/api_gateway/config/CorsConfigTest.java` | Create | Verify `CorsConfig` `maxAge(3600L)` |
| `api-gateway/backend/src/test/java/com/dungeoneer/api_gateway/security/RequestIdFilterTest.java` | Create | Verify `X-Request-Id` generation, propagation, and MDC cleanup |
| `auth-service/backend/src/test/java/com/dungeoneer/auth/core/config/InternalGatewaySecretFilterTest.java` | Modify | Test fail-closed `prod` behavior, constant-time check, and `ProblemDetail` serialization |
| `player-character-service/backend/src/test/java/com/dungeoneer/core/config/InternalGatewaySecretFilterTest.java` | Modify | Test fail-closed `prod` behavior, constant-time check, and `ProblemDetail` serialization |
| `.github/workflows/api-gateway-ci.yml` | Create | CI workflow running `mvn clean verify` for `api-gateway/**` |
| `.github/workflows/auth-ci.yml` | Create | CI workflow running `mvn clean verify` for `auth-service/**` |

### Data Model Changes (if applicable)
N/A — no database schema or Flyway migrations are modified in this change.

## Acceptance Criteria

- [ ] **Given** `api-gateway` is running with `httpclient5` configured **When** multiple concurrent requests are proxied to downstream services **Then** connections are pooled/reused and slow/hung upstreams time out within configured `connect-timeout` (2s) / `read-timeout` (10s) returning `504`/`502` `ProblemDetail`.
- [ ] **Given** a browser sends a CORS preflight `OPTIONS` request to `api-gateway` **When** the gateway responds **Then** `Access-Control-Max-Age: 3600` is included so subsequent requests within 1 hour skip preflight RTT.
- [ ] **Given** a client requests `/api/reference/**` or `/api/characters/**` with `Accept-Encoding: gzip` and payload >= 1024 bytes **When** `api-gateway` responds **Then** the response is gzip-compressed (`Content-Encoding: gzip`).
- [ ] **Given** `SPRING_PROFILES_ACTIVE=prod` and `INTERNAL_GATEWAY_SECRET` is blank **When** `auth-service` or `player-character-service` receives a non-exempt request (or boots) **Then** it fails closed (`403` or startup failure) instead of bypassing perimeter validation.
- [ ] **Given** `SPRING_PROFILES_ACTIVE=prod` on `player-character-service` **When** a request arrives without `X-User-Id` and only an unsigned/forged `Authorization` JWT **Then** `LocalAuthHeaderFilter` is inactive and does not inject `X-User-Id`.
- [ ] **Given** `api-gateway` proxies any request **When** no `X-Request-Id` header is provided **Then** a correlation ID is generated, forwarded to downstream services, and logged with request duration in milliseconds.

## Defensive Security & Validation Considerations

### Input Validation
- `JwtHeaderFilter` and `InternalGatewaySecretFilter` serialize `ProblemDetail` via Jackson `ObjectMapper` instead of raw `String.format`, preventing JSON injection via crafted `request.getRequestURI()` or exception messages.

### Secret Isolation
- `JWT_SECRET` and `INTERNAL_GATEWAY_SECRET` have no hardcoded defaults in `prod` profiles; startup or filter enforcement fails closed when unset.

### Authorization & Authentication Impact
- Closes perimeter bypasses in `InternalGatewaySecretFilter` (constant-time `MessageDigest.isEqual` + fail-closed in `prod`) and `LocalAuthHeaderFilter` (`@Profile({"dev", "local"})`).

### Other Security Risks
- `springdoc.swagger-ui.enabled` and `springdoc.api-docs.enabled` default to `false` in `prod` profiles; `Content-Security-Policy` header is added in `JwtHeaderFilter.applySecurityHeaders`.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | `CorsConfig` and `JwtHeaderFilter` preflight & 401/403 responses | Unit / MockMvc | `Access-Control-Max-Age: 3600` and valid JSON `ProblemDetail` returned |
| TP-02 | `GatewayRoutesConfig` proxies with `X-Request-Id` and `X-Internal-Secret` | Integration (MockMvc/WireMock) | Headers forwarded and response returned within timeout |
| TP-03 | `InternalGatewaySecretFilter` accepts valid secret via `MessageDigest.isEqual` | Unit / MockMvc | Request proceeds to controller |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | `InternalGatewaySecretFilter` with blank secret in `prod` profile | Unit / MockMvc | Fails closed (403 or startup error) |
| TE-02 | `JwtHeaderFilter` with quotes `"` in URI path on invalid token | Unit / MockMvc | Valid escaped JSON `ProblemDetail` without leaking `ex.getMessage()` |
| TE-03 | Downstream timeout > read-timeout on `api-gateway` | Integration (WireMock) | Gateway aborts within timeout instead of hanging thread |

### Test Commands
- **Run tests:** `mvn clean verify` (using global `mvn` in `api-gateway/backend`, `auth-service/backend`, `player-character-service/backend`)
- **Coverage check:** `mvn clean verify` (JaCoCo `>= 0.80` line coverage gate)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Failing closed on `INTERNAL_GATEWAY_SECRET` breaks local dev if env var unset | Med | Med | Keep dev fallback strictly in `application-dev.properties` / `docker-compose.yml` |
| Read timeout (10s) aborts slow cold-start or large export | Low | Med | Make timeouts configurable via env vars (`GATEWAY_CONNECT_TIMEOUT`, `GATEWAY_READ_TIMEOUT`) |

## Specification Changes & Delta Stubs

### `specs/system-architecture-delta.md`
- **Target Canonical Spec:** `openspec/specs/system-architecture.md`
- **Summary of Updates:** Document pooled HTTP client, gateway timeouts, correlation ID propagation, CORS preflight caching, and fail-closed perimeter security in production.

### `specs/infrastructure-and-testing-delta.md`
- **Target Canonical Spec:** `openspec/specs/infrastructure-and-testing.md`
- **Summary of Updates:** Document non-root backend containers, `HEALTHCHECK`, JVM IPv4/memory flags, Actuator endpoints, and CI workflows for `api-gateway` and `auth-service`.

## References

- `openspec/specs/system-architecture.md`
- `openspec/specs/infrastructure-and-testing.md`
- `openspec/specs/sdd-stack-contract.md`
