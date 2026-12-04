# Delta Spec: `system-architecture`

> **Change ID:** `taverns-01-core-and-gateway`
> **Target Canonical Spec:** `openspec/specs/system-architecture.md`
> **Change Type:** Modify

## Architectural Updates

- **Service Ownership:** `player-character-service` hosts the `tavern` bounded context (`com.dungeoneer.tavern.*`) alongside reference data to keep Tavern governance, soft-delete integrity, and modular homebrew queries transactionally consistent without cross-schema joins.
- **API Gateway Routing:** Add authenticated route `/api/taverns/**` -> `player-character-service:8080`.
- **Header Propagation & Perimeter Security:** Update `api-gateway` JWT filter to strip any client-supplied `X-User-Id` and `X-User-Roles` headers and inject verified `X-User-Id` + `X-User-Roles` (from `auth-service` JWT `roles` claim) alongside `X-Internal-Secret`.
