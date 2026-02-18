# Content model — Startup Website (Services & Diffusion)

This document describes the editable content in `web/src/content/` and how it is used on the site.

## Frontmatter conventions (all collections)

All markdown entries in `web/src/content/*` follow these fields:

- `title` (string) — page/post title
- `date` (YYYY-MM-DD) — publication/event date (used for sorting)
- `tags` (list of strings) — controlled vocabulary per site (see below)
- `summary` (string) — 1–2 lines used in cards/previews
- `draft` (boolean) — `true` means do not show in production lists
- `featured` (boolean, optional) — highlight on the home page

**Rules**
- Use ISO dates.
- Prefer 1–3 tags per entry.
- Slugs should be derived from the file name: `YYYY-MM-DD-short-kebab-title.md`.
- Keep `summary` plain text (no markdown).

## Collections

### `insights/`
Blog posts used for diffusion and SEO. Home shows latest 3–5.

### `services/`
Service offerings; each entry becomes a card/section.

### `case-studies/`
Curated stories demonstrating capability (can start as placeholders).

## Tags vocabulary

Use the following canonical tags (avoid ad-hoc tags unless you *intend* to expand the vocabulary):

- `announcement`
- `case-study`
- `insight`
- `method`
- `event`


## Additional rules
**Social integration (MVP)**
- Every insight post should have share links (X/LinkedIn/Bluesky) and strong OpenGraph metadata.
- Optionally embed a small number of posts/timelines, but do not rely on them for core content.
