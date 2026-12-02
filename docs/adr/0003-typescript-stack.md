# ADR 0003 — TypeScript on Node.js

- Status: Accepted, amended by [ADR 0004](0004-multi-database-support.md)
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
| Database | ~~PostgreSQL 17+~~ | **Superseded by ADR 0004:** PostgreSQL, MySQL, SQL Server, Oracle |
| Query layer | ~~Kysely~~ | **Superseded by ADR 0004:** MikroORM 7 with its Kysely integration |
| Migrations | ~~Kysely migrator~~ | **Superseded by ADR 0004:** MikroORM migrations per dialect |
| Filter parser | Chevrotain (or Peggy) grammar for the OData subset | Compiles to query-builder expressions |
| Auth | JWT validation with `jose` against an external IdP's JWKS (Keycloak for dev) | Resolves open question 4 as "external IdP"; built-in OAuth server not planned |
| Binary storage | S3 API via `@aws-sdk/client-s3`; MinIO for dev | |
| Background jobs | ~~pg-boss~~ | **Superseded by ADR 0004:** own job table, portable across databases |
| Multipart uploads | `@fastify/multipart`, streamed to storage | |
| Logging | pino (built into Fastify) | |
| Tests | Vitest; Testcontainers for the databases (ADR 0004), MinIO and Keycloak; API tests via Fastify `inject` | Plus compatibility tests against a Liferay 7.4 container |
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
  numbers are exact only up to 2^53. IDs are kept below
  `Number.MAX_SAFE_INTEGER` and handled as `number` in code (allocation:
  see ADR 0004).
- Fastify + JSON Schema gives request validation and fast response
  serialization for free, from the same spec clients see.
- Less familiar to Java/Liferay developers who might contribute; accepted.
