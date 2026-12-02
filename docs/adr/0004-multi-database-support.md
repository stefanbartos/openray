# ADR 0004 — Support PostgreSQL, MySQL, SQL Server and Oracle

- Status: Accepted
- Date: 2026-12-02
- Amends: [ADR 0003](0003-typescript-stack.md) (database, query layer, jobs, IDs)

## Context

OpenRay must run on the databases enterprises already operate, as Liferay
does. ADR 0003 assumed PostgreSQL only (JSONB, PostgreSQL full-text search,
pg-boss, sequences). None of those are portable.

## Decision

### Supported databases

| Database | Minimum version | Node driver |
|---|---|---|
| PostgreSQL | 15 | `pg` |
| MySQL | 8.4 LTS | `mysql2` |
| Microsoft SQL Server | 2019 | `tedious` |
| Oracle Database | 19c | `oracledb` (thin mode, no Oracle client install) |

MariaDB is not supported for now (cheap to add later). The database is chosen
by configuration (`OPENRAY_DB_TYPE` + connection settings); one OpenRay
deployment uses one database.

### Data access: MikroORM 7 instead of plain Kysely

MikroORM 7 has first-party drivers for all four databases (including Oracle,
since 7.0), generates **dialect-specific migrations from one entity model**
(schema diffing), and exposes a Kysely integration for hand-written queries.
Kysely alone has no first-party Oracle dialect (only the community package
`kysely-oracledb`) and no cross-dialect migration generation, so we would have
to hand-write and maintain DDL four times.

- **Entities and migrations:** MikroORM entities (defined with `defineEntity`
  or decorators, decided at scaffolding), migrations generated per dialect into
  `migrations/{postgresql,mysql,mssql,oracle}/` and committed.
- **Simple CRUD:** MikroORM `EntityManager` / repositories.
- **Dynamic queries** (OData filters, permission subqueries, paging): MikroORM
  QueryBuilder or its Kysely integration. No raw SQL strings outside the
  `platform/db` module; any dialect-specific SQL lives behind a function in
  `platform/db/dialect/` with an implementation and a test per database.

### Portable schema rules

| Topic | Rule | Reason |
|---|---|---|
| IDs | Allocated by OpenRay from a `counter` table in blocks (like Liferay's Counter), stored as 64-bit integers, kept below 2^53 | MySQL has no sequences; avoids identity-column differences |
| Names | Tables and columns ≤ 30 characters, snake_case, no reserved words (`user`, `order`, `key`, `level`, `size`, `comment`, `date`, `type`, `group`…) — e.g. `user_account`, `sort_order` | Lowest common denominator; reserved words differ per DB |
| Empty strings | `''` is stored as `NULL`; the API never distinguishes them | Oracle treats `''` as `NULL` |
| Booleans | Mapped by the ORM (Oracle 19c has no SQL `BOOLEAN`, stored as `NUMBER(1)`) | |
| Strings | ≤ 4000 bytes → varchar (`NVARCHAR` on SQL Server, `utf8mb4` on MySQL); longer → CLOB/TEXT type | Oracle `VARCHAR2` limit; Unicode everywhere |
| Timestamps | Always UTC, millisecond precision, no time-zone column types | Types and time-zone behaviour differ |
| Case-insensitive uniqueness | Separate normalized (lower-cased) column with the unique index, e.g. `email_address_norm` | Collation behaviour differs (MySQL default is case-insensitive, others are not) |
| JSON | Stored as text/CLOB, never queried with DB JSON functions | JSON support and syntax differ; Oracle 19c has no JSON type |
| Isolation | `READ COMMITTED` on every database | MySQL defaults to `REPEATABLE READ` |
| Paging | Always with a deterministic `ORDER BY` (ending in the primary key) | Required by SQL Server and Oracle `OFFSET … FETCH`, and for stable pages |

### Structured content fields

`contentFields` of each version are stored as a JSON document (text) for
reading, **plus** an index table for filtering and sorting:

`content_field_value(version_id, field_path, language_id, string_value,
number_value, date_value)`

OData filters and sorting on content fields query this table, never the JSON.
This replaces "JSONB per version" (open question 10).

### Search

- Built-in: portable search on a lower-cased `search_text` column using
  `LIKE` — good enough for development and small installations.
- Production: OpenSearch/Elasticsearch connector, moved from Phase 2 into
  Phase 1 as an optional component.

### Background jobs

pg-boss is dropped. OpenRay uses its own small job queue on a `job` table:
workers claim jobs with row locking that skips locked rows
(`FOR UPDATE SKIP LOCKED` on PostgreSQL, MySQL 8 and Oracle;
`WITH (UPDLOCK, READPAST, ROWLOCK)` on SQL Server). This is one of the
dialect-specific functions in `platform/db/dialect/`.

### Testing

- Unit and API tests run against PostgreSQL locally by default
  (`OPENRAY_DB_TYPE` selects another).
- CI runs the full integration suite against all four databases with
  Testcontainers (`postgres`, `mysql`, `mcr.microsoft.com/mssql/server`,
  `gvenzl/oracle-free`). A change is not mergeable unless all four pass.

## Consequences

- Much wider adoption: works where only Oracle or SQL Server is allowed.
- Every feature costs more: schema changes must work on four databases and CI
  is slower (Oracle and SQL Server containers start in tens of seconds).
- We give up PostgreSQL-only features (JSONB queries, native full-text,
  advisory locks, `LISTEN/NOTIFY`).
- Depends on MikroORM's Oracle driver, which is new (2026). Mitigation: keep
  hand-written queries on the Kysely/QueryBuilder layer and dialect functions
  isolated so a driver problem can be worked around locally.
- SQL Server and Oracle images are free for development and CI
  (SQL Server Developer/Express, Oracle Database Free); production licences
  are the operator's responsibility.
