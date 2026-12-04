# OpenRay

Headless CMS modelled on Liferay Portal CE. API only — no UI.

## Read first

- `docs/vision.md` — goals and non-goals
- `docs/scope.md` — what is in which phase
- `docs/domain-model.md` — entities and rules
- `docs/security.md` — authentication and permission model
- `docs/api/conventions.md` — rules every endpoint must follow
- `docs/api/resources.md` — endpoint catalogue and status
- `docs/adr/` — decisions; `docs/open-questions.md` — undecided items

## Current status

**REST API generation is on hold.** The project is in the specification
phase. Do not create OpenAPI files in `api/openapi/`, generate types, or
scaffold routes, handlers or other code until this note is removed. Work on
the documents in `docs/` only.

## Rules

- Spec first: update the OpenAPI spec and `docs/api/resources.md` before
  implementing an endpoint.
- Follow Liferay Headless API paths and payloads (ADR 0002). Document any
  deliberate difference in `docs/api/resources.md`.
- Never copy Liferay source code. Use public API behaviour and documentation only.
- Every endpoint: permission check, tenant (instance) isolation, tests.
- Don't add UI, rendering or anything listed as out of scope in `docs/scope.md`.

## Stack

TypeScript (strict, ESM) on Node.js LTS, pnpm, Fastify 5, Kysely (no ORM),
S3/MinIO, Vitest + Testcontainers. Details and code layout:
`docs/adr/0003-typescript-stack.md` and `docs/adr/0004-multi-database-support.md`.

**Must run on PostgreSQL, MySQL, SQL Server and Oracle.** Follow the portable
schema rules in ADR 0004: no DB-specific SQL outside `platform/db/dialect/`,
names ≤ 30 chars without reserved words, `''` = `NULL`, UTC timestamps,
normalized columns for case-insensitive uniqueness, no JSON queries in SQL.
Integration tests must pass on all four databases.

- Route schemas come from `api/openapi/*.yaml`; never hand-write a schema
  that duplicates the spec.
- Modules in `src/modules/*` use each other only through exported services.
- Every collection query applies the permission filter in SQL.
