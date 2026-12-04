# Tasks: Add Automated Perf Resource Tests

> **Change ID:** `add-automated-perf-resource-tests`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [ ] **Backend Build & Test Config (`player-character-service/backend/pom.xml`)**: Configure `@Tag("performance")` test filtering (excluded from default fast `mvn test`, enabled via `-Dgroups=performance` or `-Pperf`) and align `jacoco-maven-plugin` `0.8.12` (pending user approval for `pom.xml` plugin addition).
- [ ] **Frontend Script Config (`dungeoneer-frontend/package.json`)**: Add `test:perf` script targeting `*.perf.test.ts(x)` and exclude perf tests from default `npm test` if needed for speed.
- [ ] **CI Workflows (`.github/workflows/backend-ci.yml`, `.github/workflows/frontend-ci.yml`)**: Integrate backend performance test execution and frontend `npm run test:perf`.

## Test Tasks

- [ ] **Backend Sheet & Inventory Perf Tests (`CharacterSheetPerformanceTest.java`)**: Implement JUnit 5 `@Tag("performance")` tests asserting latency, Hibernate SQL query counts, JVM heap delta (`MemoryMXBean`), and CPU time (`ThreadMXBean`) for character sheet hydration and inventory equip/unequip.
- [ ] **Backend Catalog Perf Tests (`CatalogPerformanceTest.java`)**: Implement JUnit 5 `@Tag("performance")` tests asserting latency, SQL query counts, RAM, and CPU time for `GET /api/reference/items` cursor pagination and search.
- [ ] **Frontend Perf Tests (`inventory-and-catalog.perf.test.tsx`)**: Implement Vitest perf tests asserting render duration (`performance.now()`), heap delta (`process.memoryUsage().heapUsed`), CPU time (`process.cpuUsage()`), and fetch call counts for `InventoryTab` and `ItemCatalogModal` with 100+ items.

## Documentation Tasks

- [ ] Verify `specs/infrastructure-and-testing-delta.md` accurately documents commands, thresholds, and CI jobs.

## Review Gate

- [ ] All implementation tasks complete
- [ ] All tests passing
- [ ] Proposal acceptance criteria verified
- [ ] Ready for `sdd-spec-archive`
