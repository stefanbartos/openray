# API Conventions

These conventions apply to every endpoint. They follow Liferay's Headless API
conventions (see [ADR 0002](../adr/0002-liferay-compatible-api.md)).
Before implementing an endpoint, verify the exact path and payload against the
OpenAPI document published by a running Liferay 7.4 CE
(`/o/{api}/v1.0/openapi.json`) and record any deliberate differences in
[resources.md](resources.md).

## Base paths

```
/o/{api-name}/{version}/...
```

| API | Base path |
|---|---|
| Content delivery | `/o/headless-delivery/v1.0` |
| Users, roles, sites, organizations | `/o/headless-admin-user/v1.0` |
| Taxonomy | `/o/headless-admin-taxonomy/v1.0` |
| Content administration (structures) | `/o/headless-admin-content/v1.0` |
| Batch | `/o/headless-batch-engine/v1.0` |
| Custom objects (P2) | `/o/c/{pluralName}` |
| GraphQL (P2) | `/o/graphql` |

Each API publishes its OpenAPI document at `{base}/openapi.json` and
`{base}/openapi.yaml`.

## Formats

- JSON (`application/json`) request and response bodies. XML not supported.
- Timestamps: ISO 8601 in UTC (`2026-11-26T10:15:30Z`).
- IDs: 64-bit integers serialized as JSON numbers.
- Field names: camelCase. Localized maps use the suffix `_i18n`.

## Collections

Request parameters:

| Parameter | Example | Notes |
|---|---|---|
| `page` | `1` | 1-based. Default 1 |
| `pageSize` | `20` | Default 20, max 500 (configurable). `-1` not allowed |
| `search` | `?search=annual report` | Keyword search across indexed text |
| `filter` | `?filter=title eq 'Hello' and dateModified gt 2026-01-01T00:00:00Z` | OData `$filter` subset |
| `sort` | `?sort=dateModified:desc,title:asc` | Comma separated `field:asc|desc` |
| `fields` | `?fields=id,title,contentFields` | Sparse fieldsets (whitelist) |
| `restrictFields` | `?restrictFields=actions,creator` | Blacklist |
| `nestedFields` | `?nestedFields=embeddedTaxonomyCategory,contentValue` | Expand related data |
| `nestedFieldsDepth` | `2` | Max 5 |
| `flatten` | `?flatten=true` | Include items from all subfolders |
| `aggregationTerms` | `?aggregationTerms=taxonomyCategoryIds` | Facets (P2, search engine) |

Response:

```json
{
  "actions": { "create": { "href": "...", "method": "POST" } },
  "facets": [],
  "items": [ ... ],
  "lastPage": 5,
  "page": 1,
  "pageSize": 20,
  "totalCount": 93
}
```

### Filter grammar (MVP subset)

Full definition, limits and per-resource field lists:
[filtering.md](filtering.md).

- Comparison: `eq`, `ne`, `gt`, `ge`, `lt`, `le`
- Logical: `and`, `or`, `not`, parentheses
- Functions: `contains(field, 'x')`, `startswith(field, 'x')`
- Lambda on collections: `taxonomyCategoryIds/any(t:t eq 123)`,
  `keywords/any(k:k eq 'news')`
- Content fields of structured content (P1 late):
  `contentFields/any(f: f/name eq 'city' and f/contentFieldValue/data eq 'Prague')`
  — exact syntax TBD after checking Liferay behaviour.

Each resource documents which fields are filterable and sortable. Unknown
fields → `400`.

## Single resources

| Operation | Method | Path pattern |
|---|---|---|
| Read | `GET` | `/{resources}/{id}` |
| Read by ERC | `GET` | `/sites/{siteId}/{resources}/by-external-reference-code/{erc}` |
| Create | `POST` | collection path |
| Replace | `PUT` | `/{resources}/{id}` |
| Upsert by ERC | `PUT` | `.../by-external-reference-code/{erc}` |
| Partial update | `PATCH` | `/{resources}/{id}` (JSON merge semantics) |
| Delete | `DELETE` | `/{resources}/{id}` → `204` |
| Permissions | `GET`/`PUT` | `/{resources}/{id}/permissions` |

`{siteId}` path segments accept either the numeric ID or the site key
(Liferay accepts site key / friendly URL in place of the ID).

## Actions (HATEOAS)

Every item and collection response contains `actions`: a map of operation name
→ `{ "href", "method" }`, **only for operations the caller is allowed to do**.
Clients use it to show/hide capabilities without extra permission calls.

## Localization

- `Accept-Language: cs-CZ` selects the language of plain localized fields
  (`title`, …). Fallback: site default language.
- `X-Accept-All-Languages: true` → `*_i18n` maps contain all translations.
- On write, `Content-Language` header or `*_i18n` maps set translations.
  Writing only `title` updates the translation in `Content-Language`
  (default: site default language).
- Language tags are BCP 47 (`en-US`, `cs-CZ`).

## Errors

Status codes: `400` validation, `401` unauthenticated, `403` forbidden,
`404` not found (also used when the caller may not know the entity exists),
`409` conflict (duplicate ERC / key / friendly URL), `413` upload too large,
`415`, `422` semantic validation, `500`.

Body:

```json
{
  "status": "BAD_REQUEST",
  "title": "Field 'title' is required",
  "type": "ValidationException",
  "errorDetails": [ { "field": "title", "message": "is required" } ]
}
```

(Match Liferay's `Problem` shape; `errorDetails` is an OpenRay addition.)

## Versioning

The URL version (`v1.0`) changes only on breaking changes. Additive fields are
not breaking. Clients must ignore unknown fields.

## Concurrency

`PUT`/`PATCH` accept `If-Match` with the entity's `ETag` (derived from version);
mismatch → `412`. Optional in MVP, recommended for clients.
