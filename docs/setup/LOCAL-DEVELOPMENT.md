# Local development

See the root README for prerequisites, environment setup, Docker Compose startup, test commands and service URLs.

## Quick start (PowerShell)

```powershell
pnpm install --no-frozen-lockfile
Copy-Item .env.example .env
docker compose up --build
```

Do not commit `.env`. Use `docker compose down -v` only when intentionally deleting local database/model volumes.

## Test database safety

PostgreSQL integration helpers are destructive to their configured test database. Set `TEST_DATABASE_URL` only to a disposable database with a name containing `test`, `testing` or `integration`. Never point it at a development or production database.

## Current verification boundaries

Playwright browser tests stub API requests. PostgreSQL integration tests run separately. Live Ollama generation and real cookie/session security checks need a separate manual verification pass.
