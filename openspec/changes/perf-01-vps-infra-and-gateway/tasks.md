# Tasks: Perf 01 — VPS Infra, Gateway Resilience & Perimeter Security

> **Change ID:** `perf-01-vps-infra-and-gateway`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** implemented (pending Review Gate / Docker Testcontainers verification)
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] Add `httpclient5` and configure `spring.cloud.gateway.server.webmvc.http-client.*` (connect/read timeouts, pooling) in `api-gateway`
- [x] Enable HTTP gzip compression, `X-Request-Id` MDC/header correlation, and request duration logging in `api-gateway`
- [x] Set `Access-Control-Max-Age: 3600` in `CorsConfig` and `JwtHeaderFilter`, reuse single `MACVerifier`, skip `/actuator/**`, and serialize errors via `ObjectMapper` + `ProblemDetail`
- [x] Create `application-prod.*` profiles for `api-gateway`, `auth-service`, and `player-character-service` (disabling Swagger by default, removing dev secret fallbacks)
- [x] Harden `InternalGatewaySecretFilter` (fail closed in `prod`, `MessageDigest.isEqual`, `ObjectMapper` error body) in `auth-service` and `player-character-service`, and restrict `LocalAuthHeaderFilter` to `@Profile({"dev", "local"})`
- [x] Update `api-gateway`, `auth-service`, and `player-character-service` `Dockerfile`s (non-root `spring` user, `HEALTHCHECK`, `-Djava.net.preferIPv4Stack=true`) and add `spring-boot-starter-actuator` to `auth-service` and `player-character-service`

## Test Tasks

- [x] Add MockMvc/unit tests for `api-gateway` CORS `Access-Control-Max-Age`, `X-Request-Id`, `/actuator/**` bypass, and escaped `ProblemDetail` error responses
- [x] Add unit tests for `InternalGatewaySecretFilter` fail-closed `prod` behavior and `LocalAuthHeaderFilter` profile gating
- [x] Add GitHub Actions CI workflows for `api-gateway` and `auth-service` (`mvn clean verify`)

## Documentation Tasks

- [x] Update `specs/system-architecture-delta.md` and `specs/infrastructure-and-testing-delta.md`

## Review Gate

- [x] All implementation tasks complete
- [ ] All tests passing (`api-gateway` 32/32 & `auth-service` 57/57 passed; `player-character-service` requires Docker for Testcontainers & pre-existing `HomebrewCreationControllerTest` fix)
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
