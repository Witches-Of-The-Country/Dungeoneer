# Delta Spec: `campaign-domain`

> **Change ID:** `taverns-02-homebrew-relocation-and-moderation`
> **Target Canonical Spec:** `openspec/specs/campaign-domain.md`
> **Change Type:** Modify

## Architectural Updates

- **Modular Homebrew Composition for Future Campaigns:** A Campaign combines official rulesets (`SRD_2014` and/or `SRD_2024`) with modularly selected `PUBLISHED` homebrew content from any accessible Tavern (no `Bebum` membership required to consume). Selection supports granularity by whole Tavern (`tavernId`), category, `moduleTag`, or individual entry UUIDs.
- **Data Ownership Alignment:** `campaign-service` will store Tavern/module/entry UUID references and hydrate details via `player-character-service` REST endpoints without cross-schema database queries.
