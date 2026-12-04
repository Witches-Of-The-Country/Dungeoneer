# Delta Spec: `frontend-web-app`

> **Change ID:** `add-opengraph-banner`
> **Target Canonical Spec:** `openspec/specs/frontend-web-app.md`
> **Change Type:** Modify

## Architectural Updates

### SEO & Social Link Previews (OpenGraph / Twitter)
- **Root Metadata (`app/layout.tsx`):**
  - `metadataBase`: `https://dungeoneer.app` (configurable via `NEXT_PUBLIC_APP_URL`, defaulting to `https://dungeoneer.app`).
  - `openGraph`: `type: "website"`, `locale: "pt_BR"`, `siteName: "Dungeoneer"`, `title`, `description`.
  - `twitter`: `card: "summary_large_image"`, `title`, `description`.
- **Generated OpenGraph Banner (`app/opengraph-image.tsx`):**
  - Next.js `ImageResponse` (`1200x630`, `image/png`) using the Dark Fantasy palette (`#1c1816`, `#26211e`, `#3e342e`, `#b84514`, `#d6c5b3`, `#8c7b6b`) and embedding `public/logo.png` (same logo as `Navbar`).
