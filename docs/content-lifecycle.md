# Content Lifecycle

Rules for versions, statuses, scheduling, expiration and translations of
**structured content**, and the simpler rules for **documents**. Items tagged
`V-nn` are assumptions about Liferay behaviour that must be confirmed — see
[liferay-verification.md](liferay-verification.md).

## Identity across versions

A structured content item has one stable `id` (Liferay's resource primary
key), one stable `key` (article ID) and one stable `externalReferenceCode`
across all its versions. API paths always use these stable identifiers; a
version is addressed as `/structured-contents/{id}/versions/{version}` (P1 late).

## Statuses

| Status | Meaning | Visible on delivery reads? |
|---|---|---|
| `draft` | Saved, not submitted | No |
| `pending` | Submitted for workflow approval (Phase 2; unused in MVP) | No |
| `approved` | Published | Yes, if `datePublished ≤ now` and not expired |
| `scheduled` | Approved, `datePublished` in the future | No, until the scheduler approves it |
| `expired` | Was approved, `dateExpired` passed or expired manually | No |
| `denied` | Rejected in workflow (Phase 2) | No |

```mermaid
stateDiagram-v2
    [*] --> draft: create as draft
    [*] --> approved: create (publish, datePublished ≤ now)
    [*] --> scheduled: create (publish, datePublished > now)
    draft --> draft: update as draft (same version)
    draft --> approved: publish
    draft --> scheduled: publish with future datePublished
    scheduled --> approved: scheduler at datePublished
    approved --> expired: scheduler at dateExpired, or expire action
    approved --> draft: update as draft (new version)
    approved --> approved: update and publish (new version)
    expired --> approved: update and publish (new version)
```

## Versions

- Versions are numbered `1.0`, `1.1`, `1.2`, … (minor step 0.1). (`V-01`)
- **When a new version is created** (`V-02`):
  - The latest version is `approved`, `scheduled` or `expired` → an update
    creates a **new** version.
  - The latest version is `draft` or `pending` → an update **overwrites** that
    version in place; its number does not change.
- Each version stores its own title, description, friendly URL, content
  fields, translations, `datePublished`, `dateExpired`, `reviewDate`,
  keywords and categories.
- Folder, `priority` and permissions belong to the item, not the version.
  Moving to another folder never creates a version.
- Versions are never edited after they are superseded. Deleting the item
  deletes all versions. Deleting single versions and "restore version"
  (copy an old version into a new one) are Phase 2.

### Saving as draft vs. publishing

Liferay's headless API publishes on create/update when no workflow is
configured. How a client saves a **draft** through the API is unverified
(`V-03`). If Liferay offers a mechanism, OpenRay copies it; otherwise OpenRay
adds one documented extension and records it in
[api/resources.md](api/resources.md).

## Which version a read returns

"Displayable" = status `approved`, `datePublished ≤ now`, not expired.

| Caller | `GET /structured-contents/{id}` and collection reads |
|---|---|
| Has `VIEW` only | Latest displayable version. None → `404` |
| Has `UPDATE` | Same as above by default (`V-04`) |
| Any | Specific version via the versions endpoint, requires `UPDATE` |

Collection endpoints return one row per item (never per version), using the
same rule. Filtering on `status` (e.g. listing drafts) requires `UPDATE` on
the item or the site-level add permission; other callers' status filters are
ignored or rejected (`V-05`).

## Scheduling and expiration

- `datePublished` (display date) defaults to "now" when omitted.
- Publishing with `datePublished` in the future → `scheduled`. A background
  job (portable job table, ADR 0004) runs every minute and approves due items.
  Delivery precision is therefore ≤ 1 minute; reads additionally check
  `datePublished ≤ now` so a late job never exposes content early.
- `dateExpired` set (and `neverExpire` false) → the scheduler expires the item
  at that time. Reads also check it directly.
- **Expiring an item expires all its approved versions**, so an older approved
  version is not shown instead (Liferay default
  `journal.article.expire.all.versions=true`, `V-06`).
- `reviewDate` is informational only (no automatic action); filterable.
- All dates are stored and compared in UTC.

## Translations

- Every item has a **default language** (`defaultLanguageId`), the site
  default at creation unless given. The default translation must always
  exist and cannot be removed.
- Translations live inside a version. Adding, changing or removing a
  translation is an update and follows the version rules above.
- `availableLanguages` lists languages with a title in that version.
- Reading with `Accept-Language` for a language that has no translation
  returns the default language translation (`V-07`). The response sets
  `Content-Language` to the language actually returned.
- Localizable content fields fall back field by field to the default language;
  non-localizable fields (structure field `localizable: false`) have one value.
- Friendly URLs are per language and unique per site and language. Changing a
  friendly URL keeps the old one resolvable (redirect history) — Phase 2.

## Validation on publish

Publishing (`approved` or `scheduled`) requires:
- all `required` structure fields filled in the default language;
- referenced documents and structured contents exist, are in the same site or
  the global site, and the caller can `VIEW` them;
- categories belong to vocabularies allowed for this structure, and
  vocabularies marked `required` for it have at least one category
  (`V-08`);
- unique `friendlyUrlPath` per language.

Drafts skip the required-field and required-vocabulary checks but still
validate types.

## References to other items

- Content fields of type `document`, `image` and `structuredContent` store the
  referenced item's `id`.
- When the referenced item is deleted, the reference becomes dangling. Reads
  return `null` for that field value; no cascade (`V-09`).
- When the reader cannot `VIEW` the referenced item, the field value is
  returned as `null` too (no information leak).

## Documents

Simpler than structured content (`V-10`):
- No draft/scheduling/expiration in MVP: documents are `approved` on upload.
- Versions `1.0`, `1.1`, … — every update that changes the binary **or**
  metadata creates a new version. Major versions (`2.0`) are not supported in MVP.
- Reads return the latest version; older versions are available through
  `/documents/{id}/versions` (P1 late) with `UPDATE` permission.
- Deleting a document deletes all versions and binaries (binary deletion
  happens asynchronously in a job).
- Check-out / check-in locking is out of scope.

## Events

Every lifecycle change (`created`, `updated`, `published`, `scheduled`,
`expired`, `deleted`) is written to an internal event table in the same
transaction, for webhooks and search indexing (Phase 2 consumers).
