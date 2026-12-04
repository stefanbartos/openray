# API Resource Catalogue

The planned endpoints, by phase. Paths are relative to the API base paths in
[conventions.md](conventions.md). Each one gets a precise definition in the
OpenAPI file of its API (`api/openapi/*.yaml`, to be created) before it is
implemented.

Status legend: ☐ planned · ◐ spec written · ● implemented

> **On hold:** the REST API is not generated or implemented yet. Every
> endpoint stays ☐ planned. Writing the OpenAPI files and implementing
> endpoints starts only when this note is removed.

## headless-admin-user (Phase 0)

| Status | Method | Path | Notes |
|---|---|---|---|
| ☐ | GET | `/my-user-account` | Current user |
| ☐ | GET | `/my-user-account/sites` | Sites the user belongs to |
| ☐ | GET, POST | `/user-accounts` | |
| ☐ | GET, PUT, PATCH, DELETE | `/user-accounts/{userAccountId}` | |
| ☐ | GET, PUT | `/user-accounts/by-external-reference-code/{erc}` | |
| ☐ | GET | `/sites/{siteId}/user-accounts` | Site members |
| ☐ | GET, POST | `/sites` | Create site (admin) |
| ☐ | GET, PATCH, DELETE | `/sites/{siteId}` | |
| ☐ | GET, POST | `/user-groups` | |
| ☐ | GET, PUT, PATCH, DELETE | `/user-groups/{userGroupId}` | |
| ☐ | POST, DELETE | `/user-groups/{userGroupId}/user-accounts` | Members |
| ☐ | GET, POST | `/organizations` | |
| ☐ | GET, PATCH, DELETE | `/organizations/{organizationId}` | |
| ☐ | GET | `/organizations/{organizationId}/child-organizations` | |
| ☐ | POST, DELETE | `/organizations/{organizationId}/user-accounts/by-email-address/{email}` | |
| ☐ | GET, POST | `/roles` | |
| ☐ | GET, PATCH, DELETE | `/roles/{roleId}` | |
| ☐ | POST, DELETE | `/roles/{roleId}/association/user-account/{userAccountId}` | Regular role |
| ☐ | POST, DELETE | `/roles/{roleId}/association/user-account/{userAccountId}/site/{siteId}` | Site role |
| ☐ | POST, DELETE | `/roles/{roleId}/association/user-account/{userAccountId}/organization/{organizationId}` | Organization role |

## headless-admin-content / headless-delivery — structures (Phase 1)

| Status | Method | Path | Notes |
|---|---|---|---|
| ☐ | GET, POST | `/sites/{siteId}/content-structures` | |
| ☐ | GET, PUT, DELETE | `/content-structures/{contentStructureId}` | Delete rejected if content exists |
| ☐ | GET, PUT | `/sites/{siteId}/content-structures/by-key/{key}` | Or by ERC — confirm |

## headless-delivery — structured content (Phase 1)

| Status | Method | Path | Notes |
|---|---|---|---|
| ☐ | GET, POST | `/sites/{siteId}/structured-contents` | `flatten`, `filter`, `search`, `sort` |
| ☐ | GET, POST | `/structured-content-folders/{folderId}/structured-contents` | |
| ☐ | GET | `/content-structures/{contentStructureId}/structured-contents` | |
| ☐ | GET, PUT, PATCH, DELETE | `/structured-contents/{structuredContentId}` | |
| ☐ | GET | `/sites/{siteId}/structured-contents/by-key/{key}` | |
| ☐ | GET | `/sites/{siteId}/structured-contents/by-uuid/{uuid}` | |
| ☐ | GET, PUT, DELETE | `/sites/{siteId}/structured-contents/by-external-reference-code/{erc}` | |
| ☐ | GET | `/sites/{siteId}/structured-contents/by-friendly-url-path/{path}` | Verify Liferay path |
| ☐ | GET | `/structured-contents/{id}/versions` | P1 late |
| ☐ | GET, PUT | `/structured-contents/{id}/permissions` | |
| ☐ | GET, POST | `/sites/{siteId}/structured-content-folders` | |
| ☐ | GET, POST | `/structured-content-folders/{folderId}/structured-content-folders` | |
| ☐ | GET, PUT, PATCH, DELETE | `/structured-content-folders/{folderId}` | |

## headless-delivery — documents (Phase 1)

| Status | Method | Path | Notes |
|---|---|---|---|
| ☐ | GET, POST | `/sites/{siteId}/documents` | POST is multipart |
| ☐ | GET, POST | `/document-folders/{folderId}/documents` | |
| ☐ | GET, PUT, PATCH, DELETE | `/documents/{documentId}` | PUT/PATCH multipart (new version if file present) |
| ☐ | GET, PUT, DELETE | `/sites/{siteId}/documents/by-external-reference-code/{erc}` | |
| ☐ | GET | `/documents/{documentId}/content` (or `contentUrl`) | Binary download; verify Liferay's URL |
| ☐ | GET, PUT | `/documents/{documentId}/permissions` | |
| ☐ | GET, POST | `/sites/{siteId}/document-folders` | |
| ☐ | GET, POST | `/document-folders/{folderId}/document-folders` | |
| ☐ | GET, PUT, PATCH, DELETE | `/document-folders/{folderId}` | |

## headless-admin-taxonomy (Phase 1)

| Status | Method | Path | Notes |
|---|---|---|---|
| ☐ | GET, POST | `/sites/{siteId}/taxonomy-vocabularies` | |
| ☐ | GET, PUT, PATCH, DELETE | `/taxonomy-vocabularies/{vocabularyId}` | |
| ☐ | GET, POST | `/taxonomy-vocabularies/{vocabularyId}/taxonomy-categories` | Top-level categories |
| ☐ | GET, POST | `/taxonomy-categories/{categoryId}/taxonomy-categories` | Children |
| ☐ | GET, PUT, PATCH, DELETE | `/taxonomy-categories/{categoryId}` | |
| ☐ | GET, POST | `/sites/{siteId}/keywords` | |
| ☐ | GET, PUT, DELETE | `/keywords/{keywordId}` | |

## headless-batch-engine (Phase 1 late)

| Status | Method | Path | Notes |
|---|---|---|---|
| ☐ | POST | `/import-task/{className}` | Async JSON import, returns task |
| ☐ | GET | `/import-task/{taskId}` | Status |
| ☐ | POST | `/export-task/{className}/{contentType}` | |
| ☐ | GET | `/export-task/{taskId}/content` | |

Items marked "verify" must be checked against a running Liferay 7.4 CE before
the OpenAPI spec is written.
