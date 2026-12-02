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

### Data access: Kysely, no ORM

OpenRay does not need ORM features (entity tracking, lazy loading, cascades):
requests read rows and return JSON, or validate and write rows. It needs
dialect-correct SQL, portable migrations and drivers.

- **Queries:** Kysely everywhere (CRUD, OData filters, permission subqueries,
  paging). Dialects: built-in `PostgresDialect`, `MysqlDialect`,
  `MssqlDialect` (via `tedious` + `tarn`); Oracle via the community package
  `kysely-oracledb` (see spike below).
- **Schema and migrations:** a small in-house portable schema layer in
  `platform/db/schema/`. Tables, columns and indexes are defined once in
  TypeScript using only the portable types below; the layer renders
  dialect-specific DDL (via Kysely's schema builder plus a per-dialect type
  map). Migrations are TypeScript files using this layer, run by Kysely's
  `Migrator`. Same approach as Liferay's portable SQL scripts.

  | Portable type | PostgreSQL | MySQL | SQL Server | Oracle |
  |---|---|---|---|---|
  | `id` / `long` | `bigint` | `bigint` | `bigint` | `NUMBER(19)` |
  | `int` | `integer` | `int` | `int` | `NUMBER(10)` |
  | `boolean` | `boolean` | `tinyint(1)` | `bit` | `NUMBER(1)` |
  | `decimal(p,s)` | `numeric` | `decimal` | `decimal` | `NUMBER(p,s)` |
  | `string(n)`, n ≤ 1000 chars | `varchar(n)` | `varchar(n)` utf8mb4 | `nvarchar(n)` | `VARCHAR2(n CHAR)` |
  | `text` (long) | `text` | `longtext` | `nvarchar(max)` | `CLOB` |
  | `timestamp` (UTC, ms) | `timestamp(3)` | `datetime(3)` | `datetime2(3)` | `TIMESTAMP(3)` |

- **Dialect-specific SQL** (job claiming, ID block allocation, anything the
  query builder cannot express portably) lives behind functions in
  `platform/db/dialect/` with one implementation and one test per database.
  No raw SQL elsewhere.

#### Spike before scaffolding (1–2 days)

Run one test suite against all four databases in Testcontainers covering:
migrations through the schema layer, CRUD, paging with `ORDER BY`, counter-based
ID allocation, CLOB read/write, skip-locked job claiming, and `''`/`NULL`
handling.

- If `kysely-oracledb` passes → adopt as above.
- If it fails and cannot be fixed with a small patch or wrapper → fallback:
  MikroORM 7's first-party Oracle driver through its Kysely integration, used
  only as a driver/dialect provider; queries stay in Kysely, no entity model.

### Portable schema rules

| Topic | Rule | Reason |
|---|---|---|
| IDs | Allocated by OpenRay from a `counter` table in blocks (like Liferay's Counter), stored as 64-bit integers, kept below 2^53 | MySQL has no sequences; avoids identity-column differences |
| Names | Tables and columns ≤ 30 characters, snake_case, no reserved words (`user`, `order`, `key`, `level`, `size`, `comment`, `date`, `type`, `group`…) — e.g. `user_account`, `sort_order` | Lowest common denominator; reserved words differ per DB |
| Empty strings | `''` is stored as `NULL`; the API never distinguishes them | Oracle treats `''` as `NULL` |
| Booleans | Mapped by the ORM (Oracle 19c has no SQL `BOOLEAN`, stored as `NUMBER(1)`) | |
| Strings | ≤ 1000 characters → `string(n)`; longer → `text` (see type map) | Oracle `VARCHAR2` 4000-byte limit with 4-byte UTF-8; Unicode everywhere |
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
- Oracle support depends on a community Kysely dialect; the spike decides
  whether that is acceptable, with MikroORM's driver as the fallback.
- We own the portable schema layer (small, because the type set is restricted).
- SQL Server and Oracle images are free for development and CI
  (SQL Server Developer/Express, Oracle Database Free); production licences
  are the operator's responsibility.
