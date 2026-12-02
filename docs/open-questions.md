# Open Questions

Decisions needed before or during Phase 0. Move each answered item into an ADR.

| # | Question | Options | Leaning |
|---|---|---|---|
| 1 | ~~Implementation stack~~ | **Decided: TypeScript — [ADR 0003](adr/0003-typescript-stack.md)** | |
| 2 | Strict Liferay API compatibility? (ADR 0002) | Strict for in-scope resources · "inspired by" | Strict |
| 3 | Licensing check for API shapes | Liferay CE is LGPL-2.1; reimplementing a public API contract without copying code is generally considered acceptable — confirm with legal | Confirm |
| 4 | Authorization server | Built-in OAuth 2 server · external IdP (Keycloak) only · both | External IdP only (proposed in ADR 0003) — confirm |
| 5 | ~~Database~~ | **Decided: PostgreSQL, MySQL, SQL Server, Oracle — [ADR 0004](adr/0004-multi-database-support.md)** | |
| 6 | Binary storage | Filesystem · S3-compatible | S3-compatible, MinIO for dev (ADR 0003) |
| 7 | ~~Search in MVP~~ | **Decided in ADR 0004:** portable `LIKE` search built in, OpenSearch optional from Phase 1 | |
| 8 | Recycle bin | Hard delete · soft delete with restore | Soft delete, restore API in Phase 2 |
| 9 | Workflow in MVP | None (publish = approved) · simple approval | None |
| 10 | ~~`contentFields` storage~~ | **Decided in ADR 0004:** JSON text per version + `content_field_value` index table | |
| 11 | Tenant resolution | Host name · header · path prefix | Host name, header in dev |
| 12 | Which Liferay version is the reference | 7.4 GA latest · 2025.Qx | 7.4 CE latest GA |
| 13 | GraphQL | Phase 2 · never | Phase 2 |
| 14 | Delete folder with content | Reject · cascade | Reject (409) |
