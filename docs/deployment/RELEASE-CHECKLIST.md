# FaultLens release checklist

FaultLens is a prototype/MVP and is not production-ready until each applicable item is reviewed and verified.

## Build and CI
- [ ] Frozen pnpm lockfile install succeeds on a fresh checkout.
- [ ] API unit, hardening, lint and build jobs pass.
- [ ] Web lint and production build pass.
- [ ] PostgreSQL migration validation and integration tests pass.
- [ ] Playwright browser tests pass.
- [ ] Dependency audit and secret scanning pass.

## Runtime and security
- [ ] Live PostgreSQL migration and restart behavior verified.
- [ ] Live Ollama success, timeout, unavailable and malformed-response paths verified.
- [ ] Authentication, cookie flags, CSRF strategy and workspace isolation independently reviewed.
- [ ] Rate limiting moved to shared storage before multiple API replicas.
- [ ] Production secrets manager, TLS/reverse proxy, explicit CORS and audit strategy configured.
- [ ] Backups restored successfully and migration rollback/recovery documented.
- [ ] Container images scanned and deployment observability configured.

## Product scope
- [ ] UI and documentation describe synchronous generation/evaluation/alert evaluation.
- [ ] No queue/worker is advertised until implemented and operated.
- [ ] Unknown provider/model pricing remains unavailable rather than zero.
- [ ] Prompt/dataset retention and privacy behavior are disclosed.
- [ ] Public exposure approved only after required security and runtime checks.
