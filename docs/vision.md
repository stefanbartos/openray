# OpenRay — Vision

## What it is

OpenRay is a **headless content management system** modelled on the concepts of
Liferay Portal Community Edition. It provides content, documents, taxonomy,
users and permissions **exclusively through APIs**. There is no admin UI, no
page rendering, no portlets and no themes.

## Why

- Liferay's content model (sites, structured content, documents & media,
  taxonomy, roles & permissions) is proven and well understood by teams that
  already use it.
- Liferay itself is heavy: a large OSGi runtime, a UI layer most headless
  consumers never use, slow startup and complex operations.
- OpenRay keeps the domain model and the API surface, and drops everything else.

## Goals

1. **Liferay-familiar API.** Resource names, URL shapes, query parameters and
   payloads follow Liferay's Headless APIs (`headless-delivery`,
   `headless-admin-user`, `headless-admin-taxonomy`) closely enough that
   existing clients need minimal or no changes. See
   [ADR 0002](adr/0002-liferay-compatible-api.md).
2. **API-first and contract-first.** Every endpoint is described in OpenAPI
   before it is implemented; the spec is the source of truth.
3. **Multi-tenant** from day one (Liferay "virtual instances").
4. **Fine-grained permissions** equivalent to Liferay's role/permission model.
5. **Simple to operate.** Single deployable, object storage, optional search
   engine.
6. **Runs on the customer's database:** PostgreSQL, MySQL, SQL Server or
   Oracle ([ADR 0004](adr/0004-multi-database-support.md)). Starts in seconds.

## Non-goals

- Admin or end-user UI of any kind (consumers build their own).
- Server-side page rendering, portlets, themes, fragments, page templates.
- Binary or code compatibility with Liferay modules/plugins.
- Data-level migration from a Liferay database (may come later as a separate tool).
- Reusing Liferay source code. OpenRay is a clean-room implementation of
  concepts and public API contracts.

## Audience

- Frontend teams building websites/apps on top of a headless CMS.
- Integrators who need a content and document repository with permissions.
- Teams migrating away from Liferay who want to keep their API clients.

## Related documents

- [Scope and roadmap](scope.md)
- [Domain model](domain-model.md)
- [Content lifecycle](content-lifecycle.md)
- [Security and permissions](security.md)
- [Permission matrix](permission-matrix.md)
- [API conventions](api/conventions.md)
- [API resource catalogue](api/resources.md)
- [Filtering, search and sorting](api/filtering.md)
- [Liferay verification list](liferay-verification.md)
- [Open questions](open-questions.md)
