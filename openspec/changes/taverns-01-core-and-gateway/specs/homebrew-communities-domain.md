---
id: "homebrew-communities-domain"
title: "Homebrew Communities (Tabernas) — Domain & API"
version: "1.0.0"
status: "draft"
owners:
  - "Dungeoneer Team"
scope:
  paths:
    - "player-character-service/backend/src/main/java/com/dungeoneer/tavern/**"
    - "player-character-service/backend/src/main/java/com/dungeoneer/playerCharacter/**"
resources: []
---

# Homebrew Communities (Tabernas) — Living Specification

> This is the authoritative source of truth for the Homebrew Communities (Tabernas) module's current functional state.
> Update this file only after merging a completed change from `openspec/changes/`.

---

## Context & Objectives

**Tabernas (Taverns)** are Homebrew Communities where Dungeoneer users publish, moderate, and share custom D&D 5e/2024 homebrew content. Tabernas replace direct mixing of `HOMEBREW` records inside the official SRD Encyclopedia, functioning as a second, homebrew-only encyclopedia whose modular entries can be selectively enabled in character sheets and future Campaigns alongside `SRD_2014` and `SRD_2024`.

## Functional Requirements

- **[RF-01] Tavern Creation (`MESTRE` Gate & `toggle-dm` Retention):** A user with the `DUNGEON_MASTER` (`MESTRE`) role can create `N` Taverns, becoming each Tavern's sole `TABERNEIRO` owner. Non-`DUNGEON_MASTER` users receive `403 Forbidden`. If a `TABERNEIRO` later disables `DUNGEON_MASTER` via `/profile`, they retain full management of their existing Taverns and are only blocked from creating new Taverns.
- **[RF-02] Visibility & Consumption Without Membership:** A Tavern has visibility `PUBLIC` (listed in directory) or `PRIVATE` (accessible via invite code/link). Any authenticated user can read and enable `PUBLISHED` homebrew from a `PUBLIC` Tavern (or an accessible `PRIVATE` Tavern) in their character sheets and future Campaigns **without** needing to be a `Bebum` member.
- **[RF-03] Membership Approval & 100-Collaborator Cap:** Becoming a `BEBUM` (contributor) ALWAYS requires submitting a join request (`PENDING`) that MUST be approved by the `TABERNEIRO` or a `GARCOM` — even for `PUBLIC` Taverns. A Tavern can have at most **100 `APPROVED` collaborators** (`BEBUM + GARCOM`, excluding the `TABERNEIRO`).
- **[RF-04] Roles & Privileges:**
  - `TABERNEIRO` (Owner): Exactly 1 per Tavern. Full CRUD on Tavern settings, invite codes, member approvals/removals, `GARCOM` promotion/demotion, all homebrew entries, and Tavern soft-deletion.
  - `GARCOM` (Moderator): Promoted from `BEBUM` by `TABERNEIRO`. Holds all `TABERNEIRO` privileges **except deleting the Tavern**.
  - `BEBUM` (Contributor): Submits new homebrew entries (`PENDING_APPROVAL`); reads `PUBLISHED` entries and own submissions; edits/deletes **only** entries where `authorId == currentUserId`.
- **[RF-05] Moderation & Re-Moderation Workflow:** Homebrew submitted by a `BEBUM` enters `PENDING_APPROVAL` until approved (`PUBLISHED`) or rejected (`REJECTED`) by `TABERNEIRO`/`GARCOM`. Editing an already `PUBLISHED` entry as a `BEBUM` transitions it back to `PENDING_APPROVAL` for re-review. Entries created/edited by `TABERNEIRO`/`GARCOM` publish directly (`PUBLISHED`).
- **[RF-06] Modular Homebrew Packaging:** Each homebrew entry has a stable UUID, `tavernId`, `authorId`, `moderationStatus`, category, and optional `moduleTag` (`module_tag`), enabling granular selection by Tavern, category, module tag, or individual entry UUID.
- **[RF-07] Soft-Delete Integrity:** Deleting a Tavern or a homebrew entry sets `deleted_at` (soft-delete). Soft-deleted Taverns/entries immediately disappear from directories, searches, and pickers while preserving hydration for existing character sheets referencing those UUIDs.
- **[RF-08] Segregation from Official Encyclopedia:** Official Encyclopedia (`/api/reference/*`, `/encyclopedia/*`) serves `SRD_2014` and `SRD_2024` only; `HOMEBREW` lives exclusively in Tabernas.

## Non-Functional Requirements

- **[RNF-01] Hexagonal Architecture:** `com.dungeoneer.tavern.domain.*` MUST have zero framework imports (no Spring, JPA, or Lombok).
- **[RNF-02] Error Handling:** All `/api/taverns/**` endpoints return RFC 7807 `ProblemDetail` via `GlobalExceptionHandler`.
- **[RNF-03] Test Coverage:** >= 80% line coverage via JaCoCo on domain + application layers.
- **[RNF-04] Perimeter Security:** `X-User-Id` and `X-User-Roles` MUST be stripped from inbound client requests and injected exclusively by `api-gateway` over `X-Internal-Secret`.

## Out of Scope / Tracked Technical Debt

- **Technical Debt (`taverns-04-homebrew-backgrounds`):** Full CRUD and Taberna UI for Homebrew `Backgrounds` (Antecedentes); database columns are pre-provisioned in `V38`.
- Full Campaign-to-Tavern runtime linking (governed by `campaign-domain.md`).

## Revision History

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| 1.0.0 | 2026-12-03 | Dungeoneer Team | Initial draft via `taverns-01-core-and-gateway` |
