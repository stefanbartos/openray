# Liferay Verification List

Assumptions about Liferay 7.4 CE behaviour that the OpenRay specs rely on.
Each must be checked against a real Liferay instance before the matching spec
is finalized. When checked, set **Result** and fix the spec if it differs.

## Reference instance

```sh
docker run -it -p 8080:8080 liferay/portal:7.4.3.132-ga132   # or the latest 7.4 GA tag
```

- API Explorer: `http://localhost:8080/o/api`
- OpenAPI documents: `http://localhost:8080/o/{api}/v1.0/openapi.json`
- Use Basic auth with the default admin account for checks (dev only).
- Save the OpenAPI documents of `headless-delivery`, `headless-admin-user`,
  `headless-admin-taxonomy`, `headless-admin-content` and
  `headless-batch-engine` for reference. They are used for comparison only;
  OpenRay's specs are written separately (ADR 0002, open question 3).

## Items

Status: ☐ open · ✔ confirmed · ✘ differs (spec updated)

### Content lifecycle

| ID | Assumption | How to check | Status | Result |
|---|---|---|---|---|
| V-01 | Structured content versions are `1.0`, `1.1`, … | Create, update twice, list versions in DB/UI | ☐ | |
| V-02 | Updating an approved/scheduled/expired article creates a new version; updating a draft/pending one overwrites it | Update in each status, compare `version` | ☐ | |
| V-03 | Whether headless API can save a draft, and how (field, parameter, endpoint) | Inspect `StructuredContent` schema and POST options in OpenAPI | ☐ | |
| V-04 | `GET /structured-contents/{id}` returns latest approved version even for editors when a newer draft exists | Create approved + newer draft, read as admin | ☐ | |
| V-05 | Filtering by `status` is possible and for whom | Try `filter=status eq 2` / named statuses as admin and guest | ☐ | |
| V-06 | Expiring an article expires all approved versions (`journal.article.expire.all.versions`) | Two approved versions, expire, read | ☐ | |
| V-07 | Missing translation falls back to default language; response `Content-Language` header | Read with `Accept-Language` of a missing language | ☐ | |
| V-08 | Required vocabularies are enforced on headless create/update | Mark vocabulary required for structure, create without category | ☐ | |
| V-09 | Reference to a deleted document/content in a content field returns null / empty | Delete referenced doc, read content | ☐ | |
| V-10 | Document metadata-only update creates a new version | PATCH title, check version | ☐ | |

### Filtering and sorting

| ID | Assumption | How to check | Status | Result |
|---|---|---|---|---|
| V-11 | `in` operator support in `filter` | `filter=id in (1,2)` | ☐ | |
| V-12 | String `eq` / `contains` case sensitivity | `title eq 'hello'` vs `'Hello'` | ☐ | |
| V-13 | Filterable/sortable fields per resource | Try each field from `api/filtering.md`; unknown field error format | ☐ | |
| V-14 | Syntax for filtering on content field values | Liferay docs + trial | ☐ | |
| — | Date literal format (quoted vs unquoted) | `dateModified gt 2026-01-01T00:00:00Z` | ☐ | |
| — | Default sort of collections; null ordering | List without `sort` | ☐ | |
| — | Error body shape for invalid filter | Send malformed filter | ☐ | |

### Permissions

| ID | Assumption | How to check | Status | Result |
|---|---|---|---|---|
| V-15 | `Document` has separate `DOWNLOAD` action | Permissions endpoint of a document | ☐ | |
| V-16 | Site Administrator cannot assign Site Owner / Site Administrator | Try as site admin | ☐ | |
| V-17 | Default `viewableBy` is `Anyone` | Create without it, read as guest | ☐ | |
| V-18 | Assigning a new keyword creates it implicitly without tag-add permission | As editor without tag permission | ☐ | |
| V-19 | OAuth 2 scope names for headless APIs | OAuth 2 admin app scope list | ☐ | |
| — | Response is `404` vs `403` when lacking `VIEW` | Read restricted content as guest | ☐ | |
| — | Shape of `GET/PUT …/permissions` payload | OpenAPI + call | ☐ | |

### Endpoints and payloads (from [api/resources.md](api/resources.md))

| ID | Assumption | How to check | Status | Result |
|---|---|---|---|---|
| V-20 | Path for reading structured content by friendly URL | OpenAPI `headless-delivery` | ☐ | |
| V-21 | Document binary URL (`contentUrl`) form and auth | Read a document, follow `contentUrl` | ☐ | |
| V-22 | Content structures: admin-content vs delivery paths; by-key vs by-ERC | OpenAPI | ☐ | |
| V-23 | `siteId` path segment accepts site key / friendly URL | Call with key instead of ID | ☐ | |
| V-24 | Error body (`status`, `title`, `type`) shape | Trigger 400/404/409 | ☐ | |
| V-25 | `actions` map contents per resource and role | Read as admin vs guest | ☐ | |
| V-26 | `X-Accept-All-Languages` and `*_i18n` behaviour on read and write | Read/write with header | ☐ | |
| V-27 | Upsert by ERC semantics (`PUT` creates if missing) | PUT unknown ERC | ☐ | |
| V-28 | Batch engine payloads and class names | OpenAPI `headless-batch-engine` | ☐ | |
