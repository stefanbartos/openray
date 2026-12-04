# Permission Matrix

Concrete resources, actions, default grants and the permission each endpoint
requires. Extends the model in [security.md](security.md). Items tagged
`V-nn` must be confirmed — see [liferay-verification.md](liferay-verification.md).

## Resources and actions

Two kinds of resources, as in Liferay:

- **Service resources** hold collection-level actions ("may add things here").
  They exist per instance or per site.
- **Model resources** are individual entities.

### Service resources

| Resource | Scope | Actions |
|---|---|---|
| `openray.instance` | instance | `ADD_SITE`, `ADD_USER`, `ADD_USER_GROUP`, `ADD_ORGANIZATION`, `ADD_ROLE`, `VIEW_USERS`, `MANAGE_OAUTH_APPS` |
| `openray.content` | site | `ADD_STRUCTURED_CONTENT`, `ADD_FOLDER`, `ADD_STRUCTURE`, `PERMISSIONS` |
| `openray.document` | site | `ADD_DOCUMENT`, `ADD_FOLDER`, `PERMISSIONS` |
| `openray.taxonomy` | site | `ADD_VOCABULARY`, `ADD_KEYWORD`, `PERMISSIONS` |

### Model resources

| Resource | Actions |
|---|---|
| `Site` | `VIEW`, `UPDATE`, `DELETE`, `ASSIGN_MEMBERS`, `ASSIGN_SITE_ROLES`, `PERMISSIONS` |
| `UserAccount` | `VIEW`, `UPDATE`, `DELETE`, `PERMISSIONS` |
| `UserGroup` | `VIEW`, `UPDATE`, `DELETE`, `ASSIGN_MEMBERS`, `PERMISSIONS` |
| `Organization` | `VIEW`, `UPDATE`, `DELETE`, `ASSIGN_MEMBERS`, `ADD_ORGANIZATION`, `PERMISSIONS` |
| `Role` | `VIEW`, `UPDATE`, `DELETE`, `ASSIGN_MEMBERS`, `DEFINE_PERMISSIONS`, `PERMISSIONS` |
| `ContentStructure` | `VIEW`, `UPDATE`, `DELETE`, `PERMISSIONS` |
| `StructuredContentFolder` | `VIEW`, `UPDATE`, `DELETE`, `ADD_STRUCTURED_CONTENT`, `ADD_SUBFOLDER`, `PERMISSIONS` |
| `StructuredContent` | `VIEW`, `UPDATE`, `DELETE`, `EXPIRE`, `PERMISSIONS` |
| `DocumentFolder` | `VIEW`, `UPDATE`, `DELETE`, `ADD_DOCUMENT`, `ADD_SUBFOLDER`, `PERMISSIONS` |
| `Document` | `VIEW`, `DOWNLOAD`, `UPDATE`, `DELETE`, `PERMISSIONS` (`V-15`) |
| `TaxonomyVocabulary` | `VIEW`, `UPDATE`, `DELETE`, `ADD_CATEGORY`, `PERMISSIONS` |
| `TaxonomyCategory` | `VIEW`, `UPDATE`, `DELETE`, `ADD_CATEGORY`, `PERMISSIONS` |
| `Keyword` | `VIEW`, `UPDATE`, `DELETE` |

`VIEW` on `Document` returns metadata; `DOWNLOAD` is needed for the binary.

## Default grants

Applied when an instance or site is created. Administrators can change them
through the role permission API. `—` = nothing by default.

### Type-wide grants

| Role | Grants |
|---|---|
| `Administrator` | Everything (bypass) |
| `Guest` | `VIEW` on public `TaxonomyVocabulary`/`TaxonomyCategory`/`Keyword` in all sites. Content and documents only through individual grants (`viewableBy: Anyone`) |
| `User` | `VIEW` and `UPDATE` on own `UserAccount` (implicit, via `my-user-account`). `VIEW` on sites they are member of |
| `Site Member` (site) | `VIEW` on `Site`; `VIEW` on all vocabularies/categories/keywords of the site; `VIEW` on `ContentStructure` |
| `Site Administrator` (site) | All actions on all site service and model resources, `ASSIGN_MEMBERS`, `ASSIGN_SITE_ROLES` (except to `Site Owner`/`Site Administrator`) (`V-16`) |
| `Site Owner` (site) | As `Site Administrator`, plus assigning `Site Administrator`/`Site Owner`, plus `DELETE` on `Site` |
| `Organization Administrator` (org) | All actions on the organization, its sub-organizations and their users |
| `Organization Owner` (org) | As `Organization Administrator`, plus assigning org admin/owner roles |
| `Organization User` (org) | `VIEW` on the organization |
| `Owner` (implicit) | `VIEW`, `UPDATE`, `DELETE`, `PERMISSIONS`, and type-specific actions (`EXPIRE`, `DOWNLOAD`, `ADD_*` on own folders) on entities they created |

### Individual grants on create (`viewableBy`)

| `viewableBy` | Content, documents, folders |
|---|---|
| `Anyone` (default for content and documents) | `Guest`: `VIEW` (+ `DOWNLOAD` for documents); `Site Member`: `VIEW` (+ `DOWNLOAD`) |
| `Members` | `Site Member`: `VIEW` (+ `DOWNLOAD`) |
| `Owner` | none (owner and admins only) |

Default `viewableBy` when omitted: `Anyone` (`V-17`).

## 404 vs. 403

- Caller lacks `VIEW` on a single entity → **`404`** (do not reveal existence).
- Caller has `VIEW` but lacks the requested action → **`403`**.
- Collections never return `403` for `VIEW`; they return only viewable items.
- Creating in a collection without the `ADD_*` permission → `403`.

## Endpoint → permission

`{site}` = site-scoped service resource of the site in the path; for create in
a folder, the folder's `ADD_*` action is required instead of the site one.

| Endpoint | Permission |
|---|---|
| `GET /sites/{siteId}/structured-contents` | Filtered by `VIEW` per item |
| `POST /sites/{siteId}/structured-contents` | `ADD_STRUCTURED_CONTENT` on `openray.content` {site}; `VIEW` on the structure |
| `POST /structured-content-folders/{id}/structured-contents` | `ADD_STRUCTURED_CONTENT` on the folder |
| `GET /structured-contents/{id}` | `VIEW` |
| `PUT`/`PATCH /structured-contents/{id}` | `UPDATE`; moving to another folder also needs `ADD_STRUCTURED_CONTENT` on the target |
| `DELETE /structured-contents/{id}` | `DELETE` |
| `PUT .../by-external-reference-code/{erc}` | `UPDATE` if it exists, else as `POST` |
| Expire action | `EXPIRE` |
| `GET`/`PUT .../{id}/permissions` | `PERMISSIONS` |
| `GET /structured-contents/{id}/versions` | `UPDATE` |
| `POST /sites/{siteId}/content-structures` | `ADD_STRUCTURE` on `openray.content` {site} |
| `PUT`/`DELETE /content-structures/{id}` | `UPDATE` / `DELETE` |
| `POST /sites/{siteId}/structured-content-folders` | `ADD_FOLDER` on `openray.content` {site} |
| `POST /structured-content-folders/{id}/structured-content-folders` | `ADD_SUBFOLDER` on the parent |
| `POST /sites/{siteId}/documents` | `ADD_DOCUMENT` on `openray.document` {site} |
| `POST /document-folders/{id}/documents` | `ADD_DOCUMENT` on the folder |
| `GET /documents/{id}` | `VIEW` |
| Document binary (`contentUrl`) | `DOWNLOAD` |
| `POST /sites/{siteId}/document-folders` | `ADD_FOLDER` on `openray.document` {site} |
| `POST /sites/{siteId}/taxonomy-vocabularies` | `ADD_VOCABULARY` on `openray.taxonomy` {site} |
| `POST /taxonomy-vocabularies/{id}/taxonomy-categories` | `ADD_CATEGORY` on the vocabulary |
| `POST /taxonomy-categories/{id}/taxonomy-categories` | `ADD_CATEGORY` on the parent category |
| `POST /sites/{siteId}/keywords` | `ADD_KEYWORD` on `openray.taxonomy` {site} |
| Assigning keywords/categories to an item | `UPDATE` on the item and `VIEW` on each category; new keywords are created implicitly without `ADD_KEYWORD` (`V-18`) |
| `POST /sites` | `ADD_SITE` on `openray.instance` |
| `PATCH`/`DELETE /sites/{siteId}` | `UPDATE` / `DELETE` on `Site` |
| `GET /sites/{siteId}/user-accounts` | `VIEW` on `Site` |
| `GET /user-accounts` | `VIEW_USERS` on `openray.instance`; otherwise only users the caller can `VIEW` |
| `POST /user-accounts` | `ADD_USER` |
| `GET`/`PATCH /my-user-account` | Authenticated (implicit) |
| `POST /roles` | `ADD_ROLE` |
| Role ↔ user association | `ASSIGN_MEMBERS` on the role; for site roles also `ASSIGN_SITE_ROLES` on the site |
| `PUT /roles/{id}` permissions | `DEFINE_PERMISSIONS` on the role |
| `POST /user-groups`, `/organizations` | `ADD_USER_GROUP`, `ADD_ORGANIZATION` |
| Batch import | Same permission as the equivalent single create/update, per item |

## OAuth scopes

Effective access = token scopes ∩ the permissions above. Scope names follow
Liferay (`Liferay.Headless.Delivery.everything.read`, `.write`, …) (`V-19`).
