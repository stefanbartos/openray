# Filtering, Search and Sorting

Precise definition of the `filter`, `search` and `sort` parameters described
in [conventions.md](conventions.md). Items tagged `V-nn` must be confirmed
against Liferay — see [liferay-verification.md](../liferay-verification.md).

## `filter` — OData subset

### Grammar

```ebnf
filter      = orExpr ;
orExpr      = andExpr { "or" andExpr } ;
andExpr     = notExpr { "and" notExpr } ;
notExpr     = [ "not" ] primary ;
primary     = "(" orExpr ")" | comparison | function | lambda ;
comparison  = field op literal ;
op          = "eq" | "ne" | "gt" | "ge" | "lt" | "le" ;
function    = ( "contains" | "startswith" ) "(" field "," string ")" ;
lambda      = field "/any(" var ":" lambdaBody ")" ;
lambdaBody  = var op literal
            | var "/" field op literal { ( "and" | "or" ) var "/" field op literal } ;
field       = identifier { "/" identifier } ;
literal     = string | number | boolean | "null" | dateTime | date ;
string      = "'" { char | "''" } "'" ;          (* '' escapes a quote *)
number      = [ "-" ] digit { digit } [ "." digit { digit } ] ;
boolean     = "true" | "false" ;
dateTime    = YYYY-MM-DDThh:mm:ss[.sss]Z ;         (* unquoted, UTC *)
date        = YYYY-MM-DD ;                         (* unquoted *)
```

- Keywords and function names are case-insensitive; field names are
  case-sensitive.
- Precedence: `not` > `and` > `or`.
- Not supported (→ `400`): arithmetic, `in` operator (`V-11`), `endswith`,
  `$`-prefixed system options, functions other than those listed.

### Semantics

| Construct | Meaning |
|---|---|
| `field eq null` / `ne null` | Is / is not null |
| String `eq`, `ne`, `contains`, `startswith` | **Case-insensitive**, compared against the normalized column (ADR 0004) (`V-12`) |
| String `gt`/`lt`… | Not supported → `400` |
| Localized fields (`title`, `description`) | Compared in the request language (`Accept-Language`, else site default) |
| Dates | `dateTime` compares exactly; `date` means the whole UTC day for `eq`, start of day for others |
| `collection/any(x: x eq v)` | At least one element matches |

### Limits

| Limit | Value | Error |
|---|---|---|
| Filter length | 4096 characters | `400` |
| Nesting depth | 10 | `400` |
| Number of comparisons | 50 | `400` |

Parse errors return `400` with `errorDetails[].message` including the
character position.

### Filterable and sortable fields

`F` = filterable, `S` = sortable. Anything else → `400`. (`V-13`: compare with
Liferay's entity models.)

**StructuredContent**

| Field | F | S | Notes |
|---|---|---|---|
| `id` | F | | |
| `externalReferenceCode` | F | | |
| `key` | F | | |
| `title` | F | S | Localized |
| `friendlyUrlPath` | F | | Localized |
| `contentStructureId` | F | | |
| `structuredContentFolderId` | F | | |
| `creatorId` | F | | |
| `dateCreated`, `dateModified`, `datePublished` | F | S | |
| `dateExpired`, `reviewDate` | F | S | |
| `priority` | F | S | |
| `status` | F | | Only for callers with `UPDATE`, see [content-lifecycle.md](../content-lifecycle.md) |
| `keywords` | F (`any`) | | |
| `taxonomyCategoryIds` | F (`any`) | | |
| `contentFields` | F (`any`) | S | See below |

**Document**

| Field | F | S |
|---|---|---|
| `id`, `externalReferenceCode`, `creatorId`, `documentFolderId` | F | |
| `title`, `fileName` | F | S |
| `fileExtension`, `encodingFormat` | F | |
| `sizeInBytes` | F | S |
| `dateCreated`, `dateModified` | F | S |
| `keywords`, `taxonomyCategoryIds` | F (`any`) | |

**Folders** (`StructuredContentFolder`, `DocumentFolder`): `id`,
`externalReferenceCode`, `name` (F, S), `parentFolderId`, `creatorId`,
`dateCreated`, `dateModified` (F, S).

**TaxonomyCategory**: `id`, `externalReferenceCode`, `name` (F, S),
`parentTaxonomyCategoryId`, `dateCreated`, `dateModified` (F, S).

**TaxonomyVocabulary**: `id`, `externalReferenceCode`, `name` (F, S),
`dateCreated`, `dateModified` (F, S).

**Keyword**: `name` (F, S), `dateCreated` (F, S).

**UserAccount**: `id`, `externalReferenceCode`, `alternateName`,
`emailAddress`, `givenName`, `familyName` (F, S), `status`, `roleIds` (F,
`any`), `userGroupIds` (F, `any`), `organizationIds` (F, `any`),
`dateCreated`, `dateModified` (F, S).

### Content fields

Filtering on values of structured content fields (`V-14` — confirm Liferay's
syntax; OpenRay adopts it if it exists):

```
contentFields/any(f: f/name eq 'city' and f/value eq 'Prague')
contentFields/any(f: f/name eq 'price' and f/value ge 100)
contentFields/any(f: f/name eq 'address/city' and f/value eq 'Brno')   (nested fieldset path)
```

- Requires `contentStructureId eq …` in the same filter (field names are only
  meaningful within one structure); otherwise `400`.
- The value type comes from the structure field's `dataType`; a literal of
  the wrong type → `400`.
- Localizable fields compare in the request language.
- Only fields of types `string`, `integer`, `decimal`, `boolean`, `date`,
  `dateTime`, `select`, `radio`, `checkbox-multiple` and reference IDs are
  indexed; `html` fields are searchable via `search` only.
- Sorting: `sort=contentFields/price:asc` (requires `contentStructureId`
  filter).

Implemented as `EXISTS` subqueries on the `content_field_value` table.

## `search`

| Mode | Behaviour |
|---|---|
| Built-in (database) | Input split on whitespace into terms (max 10). Every term must occur (AND) as a case-insensitive substring in the item's `search_text` (title, description, text content fields, keywords, category names, file name), in the request language plus language-neutral values |
| Search engine (optional) | Full-text with stemming and relevance, same fields |

- Without an explicit `sort`, search results are ordered by relevance (search
  engine) or by `dateModified desc` (built-in).
- `search` and `filter` can be combined (AND).
- Results are always permission-filtered before paging.

## `sort`

- Syntax: `sort=field:asc,field2:desc`; direction optional, default `asc`.
- Max 3 sort fields; unsortable field → `400`.
- Localized fields sort by the request-language value.
- `null` values sort **last** in both directions on every database.
- OpenRay always appends `id:asc` as a tie-breaker so paging is stable on all
  databases.
- Default sort when none given: `dateModified:desc` for content and
  documents, `name:asc` for folders, categories and keywords.

## Permission filtering

The permission filter (see [security.md](../security.md)) is ANDed with the
user's filter in SQL, so `totalCount`, `lastPage` and pages only reflect
items the caller can `VIEW`.
