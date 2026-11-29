# FaultLens

**AI observability and prompt evaluation for developers building AI-powered applications.**

FaultLens is a self-hostable MVP that helps developers inspect AI request reliability, model latency, token usage, prompt-version performance, and operational thresholds.

> **Status: prototype / MVP — not production-ready.** Review the release checklist and verify CI/runtime behavior before exposing the service publicly. The repository contains tests and automation, but code presence alone does not prove every integration works.

## Product capabilities

- **AI run history:** Persist operational metadata such as provider/model, outcome, duration, available token counts and sanitized error codes.
- **Ollama integration:** Generate with a configured local model and capture request metadata. Raw generation prompts and returned text are not written to AI-run history.
- **Observability dashboard:** Explore recent runs, status, latency and token usage.
- **Analytics:** Inspect run totals, success/failure rates, latency percentiles and known token usage.
- **Prompt evaluation:** Manage prompt templates and immutable versions, reusable datasets and comparison runs.
- **Reliability rules:** Configure failure-rate, P95-latency and failed-run thresholds and evaluate them on demand.
- **Authentication and workspaces:** Login/session flows and API workspace authorization are included in the consolidated feature snapshot; verify access controls before production use.

### Deliberate MVP limitations

- Generation, prompt evaluation and alert evaluation are synchronous. The placeholder worker was removed; there is no queue, scheduled evaluation, retry/dead-letter handling or notification delivery.
- Prompt evaluation uses a word-overlap heuristic, not semantic correctness or an LLM judge.
- Cost is unavailable when verified provider/model pricing and usage are missing. Unknown cost is not zero.
- The API rate limiter is in-memory and suitable only for a single instance.
- Playwright browser tests mock API routes; PostgreSQL integration tests run separately. Live Ollama and real cookie/session security need separate verification.

## Technology stack

| Layer | Technology |
|---|---|
| Web application | Next.js, React, TypeScript |
| Backend API | NestJS, TypeScript |
| Database | PostgreSQL |
| Local model provider | Ollama |
| Monorepo | pnpm workspaces |
| Local infrastructure | Docker Compose |
| Testing | Vitest, Supertest, Playwright |
| CI | GitHub Actions |

## Repository layout

```text
FaultLens/
├── apps/
│   ├── api/                      # NestJS API
│   │   ├── src/
│   │   │   ├── auth/              # Authentication and workspace access
│   │   │   ├── runs/              # AI runs and Ollama generation
│   │   │   ├── analytics/         # Reliability and usage analytics
│   │   │   ├── evaluations/       # Prompt evaluation workflows
│   │   │   ├── alerts/            # On-demand reliability rules
│   │   │   ├── database/          # PostgreSQL access
│   │   │   ├── config/            # Runtime configuration
│   │   │   ├── health/            # Liveness/readiness
│   │   │   ├── observability/     # Logs, timeouts and safe errors
│   │   │   └── security/          # API rate limiting
│   │   ├── migrations/            # Ordered SQL migrations
│   │   ├── scripts/               # Migration and dev seed scripts
│   │   └── test/                  # API and DB integration tests
│   └── web/                       # Next.js web app
│       ├── src/app/               # Pages and same-origin API routes
│       ├── src/components/        # Shared UI/session components
│       ├── src/lib/               # API proxy helpers
│       └── e2e/                   # Playwright browser journeys
├── docs/
│   ├── architecture/              # Architecture and structure
│   ├── setup/                     # Local development
│   ├── deployment/                # Release checks
│   └── roadmap/                   # Product phases
├── .github/workflows/             # CI and security workflows
├── docker-compose.yml
├── .env.example
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

Detailed structure: [docs/architecture/REPOSITORY-STRUCTURE.md](docs/architecture/REPOSITORY-STRUCTURE.md).

## Prerequisites

- Node.js 22
- pnpm 10.34.7
- Docker Desktop with Docker Compose
- Ollama (Compose provides a local service; download a model to use generation)

## Quick start — Windows PowerShell

Run from the repository root:

```powershell
pnpm install --no-frozen-lockfile
Copy-Item .env.example .env
docker compose up --build
```

Open the services:

| Service | URL |
|---|---|
| Web dashboard | http://localhost:3000 |
| NestJS API | http://localhost:3001 |
| PostgreSQL | localhost:5432 |
| Ollama | http://localhost:11434 |

The API Compose command applies numbered migrations before starting the server. Keep local credentials local; never commit `.env` or real secrets.

For complete setup and environment notes, see [docs/setup/LOCAL-DEVELOPMENT.md](docs/setup/LOCAL-DEVELOPMENT.md) and [apps/api/README.md](apps/api/README.md).

## Useful commands

```powershell
# API
pnpm --filter api test
pnpm --filter api test:hardening
pnpm --filter api lint
pnpm --filter api build

# Web
pnpm --filter web lint
pnpm --filter web build

# Browser tests (Playwright stubs API endpoints)
pnpm --filter web exec playwright install chromium
pnpm --filter web test:e2e

# Local services
docker compose ps
docker compose logs -f api
docker compose logs -f web
docker compose down
```

### PostgreSQL integration tests

Use only a disposable database with a name containing `test`, `testing` or `integration`. The integration suite resets test tables.

```powershell
$env:TEST_DATABASE_URL = "postgresql://faultlens:YOUR_TEST_PASSWORD@localhost:5432/faultlens_test"
$env:DATABASE_URL = $env:TEST_DATABASE_URL
$env:AUTH_TOKEN_SECRET = "integration-only-secret-do-not-use-outside-tests-32chars"
pnpm --filter api db:test:migrate
pnpm --filter api test:integration
pnpm --filter api test:e2e
```

Never point `TEST_DATABASE_URL` at a development or production database.

## Architecture

FaultLens is a **modular monolith**. The Next.js app communicates with the NestJS API through same-origin server-side route proxies. The API owns authentication, workspace authorization, run metadata, persistence, evaluation and reliability logic. PostgreSQL stores durable metadata and evaluation records; Ollama provides local model generation.

See [architecture notes](docs/architecture/REPOSITORY-STRUCTURE.md) and the [roadmap](docs/roadmap/README.md).

## Security and privacy notes

- Review authentication, cookie flags, CSRF strategy and workspace isolation before any shared/public deployment.
- Replace in-memory rate limiting with a shared store before running multiple API replicas.
- Use a secret manager and TLS/reverse-proxy configuration in hosted environments.
- Run backups and test restores; document migration recovery.
- Prompt templates and dataset examples are intentionally stored for evaluation. Raw prompts and generated responses are not stored in AI-run history.
- Use synthetic content during development and avoid sending secrets to model providers.

## Release readiness

FaultLens is not production-ready until required checks have passed and operational/security controls have been reviewed. See [docs/deployment/RELEASE-CHECKLIST.md](docs/deployment/RELEASE-CHECKLIST.md) and [Phase 7](docs/roadmap/PHASE-7.md).

## Roadmap

- [Roadmap overview](docs/roadmap/AI-OBSERVABILITY-ROADMAP.md)
- [Phase index](docs/roadmap/README.md)
- [Release checklist](docs/deployment/RELEASE-CHECKLIST.md)

## Contributing

Keep changes focused and tested. Update docs when behavior or implementation status changes. Do not add a placeholder worker or mark mocked/incomplete integration as production-verified.

## License

No open-source license is currently declared. Do not assume the code is licensed for reuse until a license is added by the repository owner.
