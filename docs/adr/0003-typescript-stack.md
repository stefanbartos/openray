# ADR 0003 — TypeScript on Node.js

- Status: Accepted
- Date: 2026-12-02

## Context

OpenRay needs a server stack for an API-only CMS: contract-first REST APIs
(ADR 0002), permission checks inside SQL queries, an OData filter subset,
versioned structured content in PostgreSQL, multi-tenancy, binary storage and
background jobs. Java + Spring Boot and TypeScript were considered; the team
chose TypeScript.

## Decision

| Concern | Choice | Notes |
|---|---|---|
| Runtime | Node.js (current LTS) | |
| Language | TypeScript, `strict` mode | ESM modules |
| Package manager | pnpm | Single package to start; split into workspace packages only if needed |
| HTTP | Fastify 5 | Native JSON Schema validation and serialization map directly onto OpenAPI schemas; no decorator magic |
| API contract | OpenAPI 3.1 YAML in `api/openapi/` | Source of truth. `openapi-typescript` generates TS types; route schemas are loaded from the spec so validation and docs cannot drift |
| Database | PostgreSQL 17+ | JSONB for content fields, full-text search for MVP |
| Query layer | Kysely | Type-safe SQL builder; suits dynamic OData filters, permission subqueries and JSONB. ORMs (Prisma, TypeORM) rejected for these reasons |
| Migrations | Kysely migrator, SQL-first | |
| Filter parser | Chevrotain (or Peggy) grammar for the OData subset | Compiles to Kysely expressions |
| Auth | JWT validation with `jose` against an external IdP's JWKS (Keycloak for dev) | Resolves open question 4 as "external IdP"; built-in OAuth server not planned |
| Binary storage | S3 API via `@aws-sdk/client-s3`; MinIO for dev | |
| Background jobs | pg-boss (PostgreSQL-backed queue) | Scheduled publish/expire, batch import/export; no Redis needed |
| Multipart uploads | `@fastify/multipart`, streamed to storage | |
| Logging | pino (built into Fastify) | |
| Tests | Vitest; Testcontainers for PostgreSQL, MinIO and Keycloak; API tests via Fastify `inject` | Plus compatibility tests against a Liferay 7.4 container |
| Lint/format | ESLint + Prettier; dependency-cruiser to enforce module boundaries | |

### Code layout (modular monolith)

```
src/
  modules/
    instance/      tenants, sites
    identity/      users, user groups, organizations, roles
    permission/    resource actions, role permissions, checks, SQL filters
    content/       structures, structured content, folders
    document/      documents, folders, storage
    taxonomy/      vocabularies, categories, keywords
    batch/         import/export tasks
  platform/        http, db, auth, odata, i18n, errors, jobs
api/openapi/       one YAML per Liferay API (headless-delivery, ...)
```

Modules talk to each other only through their exported service interface,
never through each other's tables.

## Consequences

- **64-bit IDs.** Liferay uses `long` IDs serialized as JSON numbers; JS
  numbers are exact only up to 2^53. IDs come from PostgreSQL `bigint`
  sequences, are kept below `Number.MAX_SAFE_INTEGER`, and are handled as
  `number` in code. A sequence outgrowing that range is not a realistic concern.
- Fastify + JSON Schema gives request validation and fast response
  serialization for free, from the same spec clients see.
- Kysely keeps SQL explicit; developers must be comfortable with SQL.
- Less familiar to Java/Liferay developers who might contribute; accepted.
