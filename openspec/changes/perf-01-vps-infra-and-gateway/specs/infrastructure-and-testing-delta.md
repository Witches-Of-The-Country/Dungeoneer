# Delta Spec: `infrastructure-and-testing`

> **Change ID:** `perf-01-vps-infra-and-gateway`
> **Target Canonical Spec:** `openspec/specs/infrastructure-and-testing.md`
> **Change Type:** Modify

## Architectural Updates
- Standardize backend `Dockerfile`s (`api-gateway`, `auth-service`, `player-character-service`) on non-root `spring` user, `/actuator/health` `HEALTHCHECK`, and `-Djava.net.preferIPv4Stack=true`.
- Introduce `application-prod.*` profiles disabling Swagger UI by default and removing hardcoded dev secret fallbacks.
- Add `spring-boot-starter-actuator` to `auth-service` and `player-character-service` and add CI workflows (`api-gateway-ci.yml`, `auth-ci.yml`).
