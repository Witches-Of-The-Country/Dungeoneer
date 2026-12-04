# Proposal: Add OpenGraph Banner

> **Change ID:** `add-opengraph-banner`
> **Status:** approved
> **Author:** @jaca
> **Created:** 2026-12-03
> **Last Updated:** 2026-12-03

---

## Summary

Add a dynamic OpenGraph and Twitter Card banner (`1200x630` PNG) featuring the Dungeoneer navbar logo (`public/logo.png`) over the Dark Fantasy RPG theme, and configure `metadataBase` (`https://dungeoneer.app`), `openGraph`, and `twitter` metadata in `dungeoneer-frontend/app/layout.tsx` so shared links render a rich preview card on WhatsApp, Discord, Telegram, and social platforms.

## Motivation

When sharing Dungeoneer links (`https://dungeoneer.app`) in messaging apps or social networks, link previews currently lack `og:image`, `og:title`, `og:description`, and `metadataBase` tags, resulting in plain text previews without brand identity.

## Scope

### In Scope
- Create `dungeoneer-frontend/app/opengraph-image.tsx` using Next.js `ImageResponse` (`next/og`) at `1200x630` (`image/png`), loading `public/logo.png` and styling with Dungeoneer's Dark Fantasy theme tokens (`#1c1816`, `#26211e`, `#3e342e`, `#b84514`, `#d6c5b3`, `#8c7b6b`).
- Update `metadata` in `dungeoneer-frontend/app/layout.tsx` to include `metadataBase: new URL("https://dungeoneer.app")`, `openGraph`, and `twitter` (`summary_large_image`).
- Add Vitest unit tests verifying `metadata` configuration and `opengraph-image` generation.

### Out of Scope
- Per-character or per-campaign dynamic OpenGraph images (e.g., `/characters/[id]/opengraph-image`).
- Changes to `public/logo.png` or Navbar UI (`dungeoneer-frontend/components/navbar.tsx`).
- Backend or API Gateway changes.

## Proposed Solution

### Approach
Use Next.js 16 App Router's file-based metadata convention (`app/opengraph-image.tsx`) in the default Node.js runtime so it can read `public/logo.png` directly from disk (`fs/promises`), convert it to a base64 data URI, and render a centered `1200x630` Dark Fantasy banner via `ImageResponse` from `next/og`. Next.js automatically wires `<meta property="og:image">` and `<meta name="twitter:image">` (with width/height/type) across all routes.

In `dungeoneer-frontend/app/layout.tsx`, set `metadataBase` to `new URL("https://dungeoneer.app")` (with optional `NEXT_PUBLIC_APP_URL` override defaulting to `"https://dungeoneer.app"`) and define `openGraph` (`type: "website"`, `locale: "pt_BR"`, `siteName: "Dungeoneer"`, `title`, `description`) and `twitter` (`card: "summary_large_image"`, `title`, `description`).

### Impacted Files
| File | Change Type | Notes |
|------|-------------|-------|
| `dungeoneer-frontend/app/opengraph-image.tsx` | Create | Dynamic `1200x630` OpenGraph PNG banner using `public/logo.png` |
| `dungeoneer-frontend/app/layout.tsx` | Modify | Add `metadataBase`, `openGraph`, and `twitter` to `metadata` |
| `dungeoneer-frontend/app/__tests__/opengraph-metadata.test.ts` | Create | Unit tests for `metadata` and `opengraph-image` output |

### Data Model Changes (if applicable)
N/A — frontend metadata and static/generated image route only.

## Acceptance Criteria

- [ ] **Given** a social crawler or messaging app requests `https://dungeoneer.app` **When** Next.js renders the root HTML `<head>` **Then** `og:title`, `og:description`, `og:site_name`, `og:locale` (`pt_BR`), `og:type` (`website`), `og:image` (resolved against `https://dungeoneer.app`), and `twitter:card` (`summary_large_image`) are present.
- [ ] **Given** a request to `/opengraph-image` **When** the route handler executes **Then** it returns HTTP 200 with `Content-Type: image/png` and dimensions `1200x630` containing the Dungeoneer logo from `public/logo.png`.
- [ ] **Given** the frontend test suite and production build **When** `npm test` and `npm run build` run **Then** all tests pass and the build succeeds without errors.

## Defensive Security & Validation Considerations

### Input Validation
- N/A — `opengraph-image.tsx` and `layout.tsx` `metadata` accept no user input; logo path is resolved statically via `path.join(process.cwd(), "public", "logo.png")`.

### Secret Isolation
- No secrets, tokens, or credentials are used. `NEXT_PUBLIC_APP_URL` (if provided) is a public origin with fallback `"https://dungeoneer.app"`.

### Authorization & Authentication Impact
- N/A — OpenGraph metadata and `/opengraph-image` are intentionally public so social crawlers can fetch link previews without authentication.

### Other Security Risks
- No dynamic file path interpolation; avoids path traversal.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Root `metadata` in `app/layout.tsx` | Unit (Vitest) | `metadataBase.href` is `https://dungeoneer.app/`, `openGraph.locale` is `pt_BR`, `twitter.card` is `summary_large_image` |
| TP-02 | `opengraph-image.tsx` exports & image response | Unit (Vitest) | Exports `size` `{ width: 1200, height: 630 }`, `contentType: "image/png"`, and returns a valid `Response` with `image/png` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Missing `NEXT_PUBLIC_APP_URL` env var | Unit (Vitest) | `metadataBase` falls back cleanly to `https://dungeoneer.app/` |

### Test Commands
- **Run tests:** `npm test` (inside `dungeoneer-frontend/`)
- **Build check:** `npm run build` (inside `dungeoneer-frontend/`)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| `process.cwd()` differs in standalone Docker vs local dev | Low | Med | Test `npm run build` and verify `public/logo.png` resolution via `path.join(process.cwd(), "public", "logo.png")` |
| `ImageResponse` CSS subset unsupported property | Low | Med | Use only Satori-supported flexbox/inline styles in `opengraph-image.tsx` |

## Specification Changes & Delta Stubs

### `specs/frontend-web-app-delta.md`
- **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
- **Summary of Updates:** Document `metadataBase` (`https://dungeoneer.app`), OpenGraph/Twitter metadata configuration in `app/layout.tsx`, and the `1200x630` Dark Fantasy `app/opengraph-image.tsx` banner.

## References

- [frontend-web-app.md](../../specs/frontend-web-app.md)
- [navbar.tsx](../../../dungeoneer-frontend/components/navbar.tsx)
- [layout.tsx](../../../dungeoneer-frontend/app/layout.tsx)
