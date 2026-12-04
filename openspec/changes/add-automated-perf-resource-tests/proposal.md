# Proposal: Automated Performance, RAM, and CPU Validation Tests

> **Change ID:** `add-automated-perf-resource-tests`
> **Status:** draft
> **Author:** @jaca
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Introduce an automated performance, RAM, and CPU validation test suite for `player-character-service` and `dungeoneer-frontend` so regressions in latency, SQL query count, heap allocation, and CPU time are caught automatically before deployment. The suite leverages native JVM/JUnit 5 + `ThreadMXBean` / `MemoryMXBean` / Hibernate query-count assertions on the backend and Vitest `performance.now()` / `process.memoryUsage()` / `process.cpuUsage()` benchmarks on the frontend, with opt-in Maven/npm execution profiles and CI integration.

## Motivation

`player-character-service` and `dungeoneer-frontend` currently have no automated tests measuring response latency, SQL query count, heap/RAM consumption, or CPU time (as highlighted in `user_artifacts/debito-fix-inventario.txt` and `openspec/changes/perf-sheet-and-catalog-optimization/proposal.md`). Without automated resource regression gates, N+1 queries, duplicate hydration, or redundant frontend fetches can silently reintroduce high vCPU and memory spikes on shared VPS infrastructure.

## Scope

### In Scope
- **Backend (`player-character-service`) Performance & Resource Tests**:
  - JUnit 5 `@Tag("performance")` test suite (isolated from fast unit tests or runnable via `-Dgroups=performance` / dedicated Maven profile) measuring:
    - Character sheet hydration (`GET /api/characters/{id}`), character list (`GET /api/characters`), inventory equip/unequip (`PATCH /api/characters/{id}/items/{itemId}`), and catalog cursor queries (`GET /api/reference/items`).
    - Latency budgets (p95 / max ms under seeded load), Hibernate/JPA SQL statement count upper bounds (preventing N+1 regressions), JVM heap delta (`MemoryMXBean`), and thread CPU time (`ThreadMXBean.getCurrentThreadCpuTime()`).
  - Align `player-character-service/backend/pom.xml` with `api-gateway` and `auth-service` by adding `jacoco-maven-plugin` `0.8.12` (fixing the existing `.github/workflows/backend-ci.yml` JaCoCo report expectation) if approved.
- **Frontend (`dungeoneer-frontend`) Performance & Memory Tests**:
  - Vitest performance test suite (`__tests__/perf/` or `*.perf.test.tsx`, runnable via `npm run test:perf`) measuring render duration (`performance.now()`), heap delta (`process.memoryUsage().heapUsed`), CPU time (`process.cpuUsage()`), and network fetch call counts (ensuring query gating and zero redundant refetches) for `InventoryTab`, `ItemCatalogModal`, and character sheet tabs under large item lists (e.g., 100+ items).
- **Documentation & CI Integration**:
  - Document performance test commands, thresholds, and resource budgets in `openspec/specs/infrastructure-and-testing.md`.
  - Add optional/scheduled or dedicated CI step in `.github/workflows/backend-ci.yml` and `.github/workflows/frontend-ci.yml`.

### Out of Scope
- Adding external load-testing engines (k6, Gatling, JMH) or paid APM agents unless explicitly requested later.
- Modifying `docker-compose.yml` production container limits or VPS infrastructure (handled separately).
- Rewriting application business logic (tracked in `perf-sheet-and-catalog-optimization` and `fix-inventory-stacking-and-misc-items`).

## Proposed Solution

### Approach
1. **Backend JUnit 5 Resource & Latency Harness (`@Tag("performance")`)**:
   Use standard JDK `java.lang.management.ManagementFactory` (`MemoryMXBean`, `ThreadMXBean`, `GarbageCollectorMXBean`) alongside Spring Boot Test / MockMvc + Testcontainers PostgreSQL (or H2/PostgreSQL profile) and Hibernate `Statistics` (`SessionFactory.getStatistics()`) to assert:
   - Query count upper bounds per endpoint (`getPrepareStatementCount()`).
   - Execution time budgets (warmed-up iterations) for sheet load, inventory equip/unequip, and item catalog search.
   - Bounded heap growth (`usedHeapAfter - usedHeapBefore` after GC hint) and thread CPU time per N operations, catching memory leaks or algorithmic CPU regressions.
2. **Frontend Vitest Resource & Render Harness**:
   Add a dedicated `npm run test:perf` script in `dungeoneer-frontend/package.json` running Vitest on `*.perf.test.ts(x)` files. Assert:
   - Render/re-render time budgets for `InventoryTab` (100+ items) and `ItemCatalogModal` (100+ catalog items) using `performance.now()`.
   - Bounded `process.memoryUsage().heapUsed` and `process.cpuUsage()` deltas across repeated mount/unmount and filter cycles.
   - Mocked `fetch` / API client call-count assertions verifying no redundant requests on tab switches or cached modal reopens.
3. **CI & Coverage Alignment**:
   Configure `surefire` / Maven profile so `mvn test` runs unit tests quickly while `mvn test -Dgroups=performance` (or `-Pperf`) runs the resource suite, and add `jacoco-maven-plugin` `0.8.12` to `player-character-service/backend/pom.xml` to match `.github/workflows/backend-ci.yml`.

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `player-character-service/backend/pom.xml` | Modify | Add `@Tag("performance")` exclusion/profile config and `jacoco-maven-plugin` `0.8.12` |
| `player-character-service/backend/src/test/java/com/dungeoneer/playerCharacter/performance/CharacterSheetPerformanceTest.java` | Create | Latency, SQL query count, RAM (heap), and CPU time assertions for sheet & inventory |
| `player-character-service/backend/src/test/java/com/dungeoneer/playerCharacter/performance/CatalogPerformanceTest.java` | Create | Latency, SQL query count, RAM, and CPU assertions for item/spell catalog queries |
| `dungeoneer-frontend/package.json` | Modify | Add `test:perf` script |
| `dungeoneer-frontend/__tests__/perf/inventory-and-catalog.perf.test.tsx` | Create | Render time, heap delta, CPU time, and fetch-count tests for `InventoryTab` & `ItemCatalogModal` |
| `.github/workflows/backend-ci.yml` | Modify | Run backend performance test profile |
| `.github/workflows/frontend-ci.yml` | Modify | Run `npm run test:perf` |

### Data Model Changes (if applicable)
- N/A — this change adds automated tests and build/CI configuration only; no database schema or API contract changes.

## Acceptance Criteria

- [ ] **Given** `player-character-service` with seeded SRD items and a character with 50+ inventory items **When** `mvn -f player-character-service/backend/pom.xml test -Dgroups=performance` runs **Then** sheet hydration, inventory equip/unequip, and catalog search complete within defined latency, SQL query count, heap delta, and CPU time thresholds.
- [ ] **Given** a regression that introduces an N+1 query or unbounded allocation in `InventoryService` or `CharacterSheetHydrator` **When** the backend performance suite runs **Then** the test fails with a clear diagnostic showing actual vs. expected query count, CPU ms, or heap bytes.
- [ ] **Given** `dungeoneer-frontend` **When** `npm --prefix dungeoneer-frontend run test:perf` runs **Then** `InventoryTab` and `ItemCatalogModal` pass render latency, heap delta, CPU time, and network call-count assertions.
- [ ] **Given** a standard unit test run (`mvn test` / `npm test`) **When** executed locally or in CI **Then** default unit tests remain fast and isolated from heavy performance benchmarks.

## Defensive Security & Validation Considerations

### Input Validation
- N/A — test-only change; no new production endpoints or DTOs are introduced.

### Secret Isolation
- Performance tests use Testcontainers ephemeral credentials or test-only configuration; no real secrets or production credentials are stored.

### Authorization & Authentication Impact
- N/A — this change does not modify access control or auth logic.

### Other Security Risks
- Performance tests should not expose Actuator/metrics endpoints publicly in production without explicit configuration.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Hydrate character sheet (50 items) & run 20 iterations | Integration / Perf (JUnit 5) | p95 latency, SQL count, heap delta, and CPU time within budget |
| TP-02 | Equip/unequip stackable items repeatedly | Integration / Perf (JUnit 5) | Bounded SQL count, zero heap leak, CPU time within budget |
| TP-03 | Render `InventoryTab` & `ItemCatalogModal` with 100+ items | Frontend Perf (Vitest) | Render time, `heapUsed` delta, `cpuUsage` delta, and fetch count within budget |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Large catalog search with repeated filter changes | Integration / Perf | No unbounded heap growth or linear query explosion |
| TE-02 | Repeated mount/unmount cycles on frontend inventory | Frontend Perf (Vitest) | Heap delta stays bounded across cycles |

### Test Commands
- **Backend Perf:** `mvn -f player-character-service/backend/pom.xml test -Dgroups=performance`
- **Backend Unit + Coverage:** `mvn -f player-character-service/backend/pom.xml clean verify`
- **Frontend Perf:** `npm --prefix dungeoneer-frontend run test:perf`

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Flaky CPU/latency thresholds on shared CI runners | High | Med | Use warmup iterations, assert deterministic metrics (SQL query count, fetch count) strictly, and set generous CI-safe margins on wall-clock/CPU time |
| `MemoryMXBean` / `heapUsed` noise from GC timing | Med | Low | Measure across N iterations (e.g., 50–100 ops) and compare post-warmup averages rather than single-call deltas |

## Specification Changes & Delta Stubs

### `specs/infrastructure-and-testing-delta.md`
- **Target Canonical Spec:** `openspec/specs/infrastructure-and-testing.md`
- **Summary of Updates:** Document automated performance, RAM, and CPU testing standards, JUnit 5 `@Tag("performance")` / Vitest `test:perf` conventions, and CI execution.

## References

- [debito-fix-inventario.txt](../../../user_artifacts/debito-fix-inventario.txt)
- [infrastructure-and-testing.md](../../specs/infrastructure-and-testing.md)
- [perf-sheet-and-catalog-optimization](../perf-sheet-and-catalog-optimization/proposal.md)
