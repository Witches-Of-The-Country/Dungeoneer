# Delta Spec: `auth-domain`

> **Change ID:** `perf-02-backend-sql-and-cache`
> **Target Canonical Spec:** `openspec/specs/auth-domain.md`
> **Change Type:** Modify

## Architectural Updates
- Add `UNIQUE` index on `users(nickname)` via Flyway migration.
- Use lightweight projection (omitting `avatar_url` BLOB) for `/api/auth/users/summaries`, skip redundant `findById` on user registration, and reuse a single `MACVerifier` in `JwtTokenProviderAdapter`.
