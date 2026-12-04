# Scope and Roadmap

Liferay concepts mapped to OpenRay, grouped into phases. Anything not listed is
out of scope until explicitly added.

> **Status: specification only.** Generation and implementation of the REST
> API is on hold. No OpenAPI files, generated types or code are produced
> until the specs in `docs/` are agreed and this note is removed.

## Phase 0 — Foundation

| Capability | Liferay equivalent | Notes |
|---|---|---|
| Instances (tenants) | Virtual instance / Company | Resolved from host name or header |
| Sites | Site (Group) | Site has key, name, friendly URL, available languages |
| Users | User | Create, update, deactivate; email/screen name unique per instance |
| User groups | User Group | Group of users, can be assigned roles / site membership |
| Organizations | Organization | Hierarchical; members; may own a site (P1) |
| Roles | Regular / Site / Organization roles | Built-in roles + custom roles |
| Permissions | ResourcePermission, ResourceAction | See [security.md](security.md) |
| Authentication | OAuth 2 / Basic | OAuth 2 client credentials + authorization code; Basic for dev only |
| Localization | `*_i18n` fields, `Accept-Language` | Per-site available languages |
| Databases | Liferay-supported databases | PostgreSQL, MySQL, SQL Server, Oracle (ADR 0004) |
| External reference codes | `externalReferenceCode` | On every top-level entity, unique per scope |

## Phase 1 — Content (MVP)

| Capability | Liferay equivalent | Notes |
|---|---|---|
| Content structures | Web Content Structure (Data Definition) | Field types listed in [domain-model.md](domain-model.md#content-structure-fields) |
| Structured content | Web Content Article (`StructuredContent`) | Versions, workflow status, scheduling, expiration |
| Structured content folders | Web Content Folder | Hierarchical |
| Documents | Documents and Media `Document` | Binary upload, versions, metadata |
| Document folders | `DocumentFolder` | Hierarchical, per site |
| Taxonomy vocabularies | `TaxonomyVocabulary` | Site or global (instance) scope |
| Taxonomy categories | `TaxonomyCategory` | Hierarchical |
| Keywords (tags) | `Keyword` | Free tags per site |
| Search & filtering | `search`, `filter` (OData), `sort` | Portable database search built in; OpenSearch/Elasticsearch connector optional |
| Batch import/export | Headless Batch Engine | JSON import/export tasks (P1 late) |

**MVP definition of done:** a client can authenticate, create a site, define a
structure, create/translate/publish/version structured content, upload
documents, categorize content, and read everything back through
Liferay-shaped delivery endpoints with permissions enforced.

## Phase 2 — Extended

| Capability | Liferay equivalent |
|---|---|
| Custom objects | Liferay Objects (`/o/c/{plural}` generated APIs) |
| Workflow | Single-approver workflow (Kaleo subset) |
| Search facets | `aggregationTerms` (requires the search engine connector) |
| GraphQL | `/o/graphql` over the same resources |
| Navigation menus | `NavigationMenu` (data only) |
| Related content, comments, ratings | `relatedContents`, `Comment`, `Rating` |
| Webhooks / events | Not in Liferay CE core; useful for headless |
| Image variants | Adaptive Media |

## Phase 3 — Later / maybe

- Staging and publications (change lists).
- Audit log.
- Blogs, knowledge base, message boards.
- Import tool from a Liferay database or LAR/export.

## Explicitly out of scope

Admin UI, page rendering, layouts, fragments, themes, portlets, OSGi module
system, Liferay plugin compatibility.
