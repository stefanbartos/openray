# Domain Model

Conceptual model, independent of storage technology. Field names follow the
API representation (camelCase). Every entity also has the
[common fields](#common-fields).

## Tenancy and scope

```
Instance (tenant)
 ├── Users, User Groups, Organizations, Roles      (instance scope)
 ├── Global site                                   (instance-wide content: global vocabularies, structures)
 └── Site *
      ├── Content structures
      ├── Structured content folders → Structured content
      ├── Document folders → Documents
      ├── Taxonomy vocabularies → Categories
      └── Keywords
```

- **Instance** — isolated tenant. No data is shared across instances. Resolved
  per request from the host name (`virtualHost`) or, in dev, a header.
- **Site** — container of content. Has members (users, user groups,
  organizations) and site-scoped role assignments.
- **Global site** — one per instance; content placed here is readable from all
  sites (subject to permissions). Mirrors Liferay's "Global" site.

## Common fields

| Field | Type | Notes |
|---|---|---|
| `id` | long | Server-generated, unique per instance |
| `externalReferenceCode` | string | Client-supplied or generated (UUID). Unique per entity type and scope. Endpoints exist to read/upsert by ERC |
| `dateCreated`, `dateModified` | timestamp (ISO 8601, UTC) | |
| `creator` | Creator summary | `id`, `name`, `externalReferenceCode` |
| `siteId` | long | For site-scoped entities |
| `actions` | map | HATEOAS links the caller is permitted to perform (see API conventions) |

Localized fields come in pairs: `title` (in the request language) and
`title_i18n` (map `languageTag → value`), as in Liferay.

## Identity

### User (`UserAccount`)
`alternateName` (screen name, unique), `emailAddress` (unique), `givenName`,
`familyName`, `additionalName`, `jobTitle`, `birthDate`, `status`
(`active`/`inactive`), `languageId`, `customFields`, `image` (optional).
Relations: sites (membership), user groups, organizations, roles.

### User group
`name`, `description`. Members are users.

### Organization
`name`, `parentOrganization`, `comment`, `customFields`. Hierarchical; users are
members. Organization roles apply within the organization subtree.

### Role
`name`, `name_i18n`, `description`, `roleType` (`regular` | `site` |
`organization`), `system` (bool, built-in roles cannot be deleted).
Built-in: `Administrator`, `Guest`, `User`, `Owner`, `Site Administrator`,
`Site Owner`, `Site Member`, `Organization Administrator`, `Organization Owner`,
`Organization User`. See [security.md](security.md).

## Content

### Content structure (`ContentStructure`)
Schema for structured content.

| Field | Notes |
|---|---|
| `name`, `name_i18n`, `description_i18n` | |
| `key` | Stable string key, unique per site |
| `contentStructureFields[]` | Ordered field definitions |
| `availableLanguages` | |

#### Content structure fields
Each field: `name` (stable), `label_i18n`, `dataType`, `inputControl`,
`required`, `repeatable`, `localizable`, `predefinedValue`, `options[]` (for
select/radio/checkbox), `nestedContentStructureFields[]` (fieldsets).

Supported `dataType` values (MVP):

| dataType | Value shape |
|---|---|
| `string` (text, textarea) | string |
| `html` (rich text) | string (HTML, sanitized on write) |
| `integer`, `decimal` | number |
| `boolean` | boolean |
| `date`, `dateTime` | ISO 8601 string |
| `select`, `radio`, `checkbox-multiple` | option value(s) |
| `document` | reference to a Document (`id` / ERC), returned with `contentUrl` |
| `image` | as `document` + `description` (alt text) |
| `structuredContent` | reference to another structured content (link field) |
| `geolocation` | `{latitude, longitude}` |
| `url` | string |
| `fieldset` | group of nested fields (repeatable) |

Changing a structure must not corrupt existing content: removing a field hides
its stored values; changing a field's `dataType` is rejected if content exists.

### Structured content (`StructuredContent`)
An instance of a content structure.

| Field | Notes |
|---|---|
| `contentStructureId` | Required, immutable |
| `structuredContentFolderId` | 0 = root |
| `key` | Article ID, unique per site, stable across versions |
| `title`, `title_i18n`, `description_i18n` | |
| `friendlyUrlPath`, `friendlyUrlPath_i18n` | Unique per site and language |
| `contentFields[]` | Values matching the structure (`name`, `contentFieldValue`, `contentFieldValue_i18n`, `nestedContentFields`) |
| `availableLanguages` | Languages that have a translation |
| `datePublished`, `dateExpired`, `reviewDate` | Scheduling |
| `neverExpire` | |
| `priority` | number, for ordering |
| `keywords[]`, `taxonomyCategoryIds[]` | Categorization |
| `relatedContents[]` | P2 |
| `version`, `status` | See below |
| `viewableBy` | `Anyone` / `Members` / `Owner` — initial permission preset on create |

**Versioning & status** — summary; the full rules are in
[content-lifecycle.md](content-lifecycle.md).
- Versions `1.0`, `1.1`, …; updating a published (approved, scheduled or
  expired) version creates a new version, updating a draft overwrites it.
- Statuses: `draft`, `pending`, `approved`, `scheduled`, `expired`, `denied`.
- Reads return the **latest displayable** (approved, published, non-expired)
  version; older versions via the versions endpoint with `UPDATE` permission.
- Publishing with `datePublished` in the future yields `scheduled`; a job
  transitions it to `approved` at that time. Same for `dateExpired` → `expired`.
- Without a workflow (MVP) publishing goes straight to `approved`.

### Structured content folder
`name`, `description`, `parentStructuredContentFolderId`, `viewableBy`.
Hierarchical. Deleting a non-empty folder is rejected (or moves to recycle bin — see open questions).

### Document
| Field | Notes |
|---|---|
| `title`, `description` | |
| `fileName`, `fileExtension`, `encodingFormat` (MIME), `sizeInBytes` | |
| `documentFolderId` | 0 = root |
| `contentUrl` | Download URL (permission-checked) |
| `contentValue` | Base64, only when explicitly requested via `nestedFields` |
| `keywords[]`, `taxonomyCategoryIds[]` | |
| `documentType` | Optional metadata set (Liferay "Document Type") — P2 |
| `version` | Every binary upload creates a version; previous versions retrievable |
| `adaptedImages[]` | P2 (Adaptive Media) |

Binaries live in object storage; metadata in the database. Uploads use
`multipart/form-data` with a `document` JSON part and a `file` part.

### Document folder
`name`, `description`, `parentDocumentFolderId`, `viewableBy`.

## Taxonomy

### Taxonomy vocabulary
`name_i18n`, `description_i18n`, `siteId` (global site = instance-wide),
`assetTypes[]` (which content types/structures may use it, `required` flag,
`multiValued` flag), `visibilityType` (`public` / `internal`).

### Taxonomy category
`name_i18n`, `description_i18n`, `parentTaxonomyCategory`,
`taxonomyVocabularyId`, `numberOfTaxonomyCategories`. Hierarchical within
a vocabulary.

### Keyword
`name`, unique per site (case-insensitive). Created implicitly when assigned.

## Cross-cutting

- **Custom fields** (`customFields[]`, Liferay "Expando") on users,
  organizations, sites, documents and structured content: typed name/value
  pairs defined per entity type per instance. P1.
- **Soft delete / recycle bin** — see open questions.
- **Audit info**: creator and modifier on every write; full audit log is P3.
