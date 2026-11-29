# FaultLens AI Observability & Evaluation Roadmap

## Current product state

FaultLens is a modular-monolith MVP for AI-run metadata, local Ollama generation, analytics, prompt-version evaluation, and on-demand reliability rules.

The active implementation lives in:
- `apps/api`: NestJS REST API, PostgreSQL persistence, auth/workspaces, Ollama provider calls, evaluation and reliability logic.
- `apps/web`: Next.js dashboard, session/authentication UI, analytics/evaluation/alerts pages, and same-origin API routes.
- `docs/`: architecture, local setup, release checks and phase history.

## Implemented capability areas (require current verification)

1. Run ingestion and persisted run history.
2. Ollama generation with bounded upstream request timeouts and metadata-only history.
3. Analytics for run volume, outcomes, latency percentiles and available token usage.
4. Prompt templates, immutable versions, evaluation datasets and synchronous version comparisons.
5. Reliability rules for failure rate, P95 latency and failed-run counts, evaluated on demand.
6. Authentication and workspace-scoped access paths.
7. Migration helpers, PostgreSQL integration tests, Playwright UI tests and GitHub Actions workflows.

## Deliberate MVP boundaries

- Generation, evaluation and alert evaluation are synchronous. The placeholder worker has been removed; there is no queue worker, scheduled alert evaluator, retry/dead-letter flow or notification delivery.
- Browser tests mock API routes. They validate UI behavior but do not verify real database/provider behavior or the cookie security boundary.
- Cost is unknown/unavailable when verified provider/model pricing is not configured; unknown must not be represented as zero.
- Rate limiting is in-memory and single-instance only.
- CI has to complete on the consolidated branch before claiming the pipeline passes. Live Ollama, full browser/database end-to-end, cookie/session security and production deployment checks remain separate verification items.
- FaultLens is not production-ready until security, operations, recovery and deployment controls have been reviewed and verified.

## Next engineering priorities

### P0 — Consolidation and reproducibility
- [ ] Review the consolidation pull request and merge the full feature snapshot into `main`.
- [ ] Reconcile the pnpm workspace and lockfile; prove a fresh frozen install.
- [ ] Run API unit/hardening/lint/build and web lint/build.
- [ ] Run PostgreSQL migrations and integration tests against a disposable database.
- [ ] Run Playwright and inspect all CI job results.

### P1 — Security and runtime verification
- [ ] Verify login/logout, cookie flags, CSRF protections and expired-session handling.
- [ ] Test workspace isolation at API boundaries, not only in the UI.
- [ ] Perform live Ollama success/failure/timeout tests.
- [ ] Replace in-memory rate limiting before multi-instance deployment.
- [ ] Establish secret management, audit logs, TLS/proxy/CORS configuration, backup/restore and migration recovery procedures.

### P2 — Product improvements
- [ ] Add verified/versioned pricing metadata before displaying cost.
- [ ] Improve evaluation scoring with explicit rubrics and human-review workflows; do not present word-overlap as semantic correctness.
- [ ] Add trace correlation and OpenTelemetry instrumentation.
- [ ] Consider a queue only when asynchronous evaluation/reporting is needed and retry/idempotency/operational handling can be implemented end-to-end.
- [ ] Add scheduled alert evaluation and notification delivery only with persistence, deduplication and delivery observability.

## Engineering rules

- Prefer a modular monolith; do not split into microservices prematurely.
- Keep domain logic within focused API modules and shared UI in reusable components.
- Every capability needs tests, documentation and a reproducible verification path.
- Keep raw prompts and completions out of run history by default.
- Treat unknown measurements as unknown, not zero.
- Update this document and the root README whenever product scope or verification status changes.
