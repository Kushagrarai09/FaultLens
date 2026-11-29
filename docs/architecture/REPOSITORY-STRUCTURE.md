# FaultLens repository structure

FaultLens is maintained as a modular monorepo. Keep deployable applications in `apps/`, shared libraries in `packages/` only when code is genuinely shared, and cross-cutting engineering documentation in `docs/`.

## Applications

### `apps/api` — NestJS backend
- `src/auth`: authentication, access-token guards, roles, workspace membership.
- `src/runs`: run ingestion, generation orchestration, validation and run history.
- `src/analytics`: run/token/latency aggregation.
- `src/evaluations`: prompt evaluation execution and comparison.
- `src/alerts`: reliability rules and on-demand evaluation.
- `src/database`: PostgreSQL pool and query boundary.
- `src/config`: validated runtime configuration.
- `src/health`: liveness/readiness and dependency checks.
- `src/observability`: structured request logging, timeout and safe error handling.
- `src/security`: request rate limiting.
- `migrations`: ordered, checksum-tracked SQL migrations.
- `scripts`: migration and explicitly opt-in development seed tooling.
- `test`: API and PostgreSQL-backed integration suites.

### `apps/web` — Next.js application
- `src/app`: route pages and same-origin API proxy routes.
- `src/components`: cross-page UI and session components.
- `src/lib`: server-side API proxy/session helpers.
- `e2e`: Playwright browser journeys. These currently mock API routes.

## Repository-level files
- `.github/workflows`: CI and security checks.
- `docs/architecture`: architecture and repository structure.
- `docs/setup`: local development and troubleshooting.
- `docs/deployment`: deployment and operational runbooks.
- `docs/roadmap`: phased implementation status.
- `docker-compose.yml`: local service orchestration.
- Root `package.json`, `pnpm-workspace.yaml` and `pnpm-lock.yaml`: workspace scripts and dependency graph.

## Rules
1. Do not add a worker package until a real asynchronous workload and queue lifecycle are implemented. Generation, evaluation and alert evaluation are synchronous in the current MVP.
2. Keep domain logic in the API feature modules; avoid one oversized service or controller.
3. Keep browser tests separate from API unit and PostgreSQL integration tests.
4. Keep secrets out of Git. Update `.env.example` with variable names and safe placeholders only.
5. Move files only with imports, aliases, build configuration, Docker contexts and tests updated in the same change.
6. Keep the MVP honest: unknown pricing remains unavailable, and mocked browser tests are not evidence of live provider/database behavior.
