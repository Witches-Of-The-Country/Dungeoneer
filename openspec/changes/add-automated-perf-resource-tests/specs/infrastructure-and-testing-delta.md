# Delta Spec: `infrastructure-and-testing`

> **Change ID:** `add-automated-perf-resource-tests`
> **Target Canonical Spec:** `openspec/specs/infrastructure-and-testing.md`
> **Change Type:** Modify

## Architectural Updates

### Automated Performance, RAM, and CPU Testing
- **Backend (`player-character-service`)**:
  - Performance and resource tests are tagged with JUnit 5 `@Tag("performance")` and executed via `mvn -f player-character-service/backend/pom.xml test -Dgroups=performance`.
  - Tests assert deterministic SQL query-count upper bounds (via Hibernate `Statistics`), warmed-up latency budgets, JVM heap allocation deltas (`MemoryMXBean`), and thread CPU time (`ThreadMXBean`).
- **Frontend (`dungeoneer-frontend`)**:
  - Performance and memory tests live under `__tests__/perf/*.perf.test.tsx` and are executed via `npm --prefix dungeoneer-frontend run test:perf`.
  - Tests assert render duration (`performance.now()`), `process.memoryUsage().heapUsed` delta, `process.cpuUsage()` delta, and API fetch call counts under 100+ item datasets.
- **CI Integration**:
  - `.github/workflows/backend-ci.yml` and `.github/workflows/frontend-ci.yml` run the performance/resource validation suites without slowing down local unit test feedback loops.
