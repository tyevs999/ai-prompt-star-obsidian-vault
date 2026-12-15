# v2 production-ready update (2026-12-15)

## What changed
- Migrated submissions/feedback/ratings/events from JSON files to SQLite (`data/app.db`).
- Added auth: register/login/logout/account, hashed passwords, server-side sessions.
- First registered user becomes admin; `/submissions` moderation is admin-only.
- CSRF protection on form POSTs; input length limits.
- Added tech-stack conversion (6 options) on prompt detail + builder + generator.
- Added error handling (400/401/403/404/429/500) and `/healthz`.
- Added security headers + basic in-process rate limiting.
- Added Dockerfile, .env.example, deployment/product/process/real-world test docs.

## Verification
- `pytest`: 18 passed.
- Manual smoke: register/login/moderation/submit/stack pages/healthz all OK.
- Real-world test report: `docs/REAL_WORLD_TESTS.md` (includes per-engine link generation and endpoint reachability).

## Repos
- App: https://github.com/tyevs999/ai-prompt-star
- Vault: https://github.com/tyevs999/ai-prompt-star-obsidian-vault
