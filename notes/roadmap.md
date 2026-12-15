# Roadmap

> Last updated: 2026-12-15  
> Status: Phases 0–4 shipped (MVP scope).

Full roadmap lives in the repo: `ROADMAP.md` and the app `/roadmap` page.

## Vision
Help people get consistently better results from AI by giving them ready-to-use prompts, real sample data, and a fast way to test—without requiring prompt-engineering expertise.

## Milestones
- **M0 — MVP (2026-12-14):** ✅ shipped (catalog, sample data, engine links, docs, tests).
- **M1 — Better discovery (2026-12-15):** ✅ shipped (25 prompts/11 categories, tag+difficulty+sort filters, quality checklist, model notes, feedback).
- **M2 — Build your own (2026-12-15):** ✅ shipped (builder, favorites/localStorage, collections, exports).
- **M3 — Community (2026-12-15):** ✅ shipped (local demo: submissions + moderation queue + ratings/comments).
- **M4 — Workflow power (2026-12-15):** ✅ shipped (API, lint, exports, local privacy-respecting analytics).

## Phase 0 — MVP (shipped 2026-12-14)
- [x] Curated prompt catalog, sample I/O, engine links, copy/search/filter, docs/tests.

## Phase 1 — Discoverability & quality (shipped 2026-12-15)
- [x] Tag/difficulty filters & sorting; improved search
- [x] Prompt enrichment (when to use/not use, expected output, variations)
- [x] Quality checklist + model notes per prompt
- [x] Catalog expanded to 25 prompts across 11 categories
- [x] Feedback widget (helpful + comment)

## Phase 2 — Personalization & workflow (shipped 2026-12-15, MVP)
- [x] Prompt builder (fills `{placeholders}`)
- [x] Favorites (localStorage) + export/clear
- [x] Collections (workflow playlists)
- [x] Exports (Markdown/JSON per prompt, all-prompts JSON)
- Note: account-backed sync deferred.

## Phase 3 — Community & collaboration (shipped 2026-12-15, local demo)
- [x] Community submission form
- [x] Moderation queue (approve/reject/pending)
- [x] Ratings (1-5) + feedback comments
- [x] Shareable links/exports
- Note: production would add auth + DB.

## Phase 4 — Power features & integrations (shipped 2026-12-15, MVP)
- [x] API (`/api/prompts`, `/api/prompts/<id>`, `/api/stats`)
- [x] Lint/quality endpoint (`/api/lint/<id>`)
- [x] Exports (MD/JSON)
- [x] Local privacy-respecting event log
- Note: browser extension/Slack/IDE/full i18n are follow-ons.

## Principles
Practical over flashy; show don't tell; engine-agnostic; honest about limits; simple first; trust through quality.
