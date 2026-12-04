# Security and Permissions

## Authentication

| Method | Use | Phase |
|---|---|---|
| OAuth 2.0 — client credentials | Server-to-server integrations | 0 |
| OAuth 2.0 — authorization code + PKCE | User-facing apps acting as a user | 0 |
| HTTP Basic | Local development and tests only; disabled by default | 0 |
| Guest (no credentials) | Public delivery reads | 0 |

- OpenRay can act as its own OAuth 2 authorization server **or** accept JWTs
  from an external IdP (Keycloak, Entra ID, …). Decision pending — see
  [open questions](open-questions.md).
- OAuth applications have **scopes** that limit which APIs and HTTP methods a
  token may use (Liferay-style: e.g. `Liferay.Headless.Delivery.everything.read`).
  Effective access = token scopes ∩ user permissions.
- A client-credentials app acts as a configured service user.

## Authorization model

Mirrors Liferay's model in simplified form.

### Concepts

- **Resource** — a type of thing that can be protected, e.g.
  `StructuredContent`, `Document`, `DocumentFolder`, `ContentStructure`,
  `TaxonomyVocabulary`, `Site`, `User`, `Role`. There are also **model
  resources** (individual entities) and **portlet-equivalent "service"
  resources** for collection-level actions (e.g. `com.openray.content`
  for `ADD_STRUCTURED_CONTENT`).
- **Action** — `VIEW`, `UPDATE`, `DELETE`, `PERMISSIONS`, plus type-specific
  actions (`ADD_STRUCTURED_CONTENT`, `ADD_DOCUMENT`, `ADD_SUBFOLDER`,
  `ADD_CATEGORY`, `ASSIGN_MEMBERS`, …).
- **Role** — a set of granted (resource, action, scope) triples.
- **Permission scope**
  - `instance` — applies to all resources of that type in the instance
    (regular roles).
  - `site` — applies to all resources of that type in a given site
    (site roles, or a regular role granted for one site).
  - `individual` — applies to one entity (set per entity, e.g. on create via
    `viewableBy` or later via the permissions endpoint).

### Role types

| Type | Assigned to | Evaluated |
|---|---|---|
| Regular | users, user groups | Instance-wide |
| Site | site members (user, user group, organization) | Within that site |
| Organization | organization members | Within the organization subtree and its site |

### Built-in roles

| Role | Behaviour |
|---|---|
| `Administrator` | Everything in the instance; bypasses checks |
| `Guest` | Unauthenticated callers |
| `User` | Every authenticated user |
| `Owner` | Implicit, the creator of an entity |
| `Site Administrator` / `Site Owner` | Manage a site and its content |
| `Site Member` | Implicit for every member of a site |
| `Organization Administrator` / `Owner` / `User` | Organization equivalents |

### Permission check algorithm

`hasPermission(user, resource, action)`:

1. Instance `Administrator` → allow.
2. Collect the user's roles: regular roles (direct + via user groups), `User`
   or `Guest`, `Owner` if the user created the entity, site roles for the
   entity's site (direct, via user group, via organization), organization roles.
3. Allow if any role grants `action` on the resource at `instance` scope, at
   `site` scope for the entity's site, or at `individual` scope for the entity.
4. **Folder inheritance:** none by default (Liferay does not inherit folder
   permissions for view). To see an item, the caller needs `VIEW` on the item;
   listing a folder only returns items the caller can view.
5. Otherwise deny.

Permission checks on collections are done in the query (filtering), not by
post-filtering pages, so `totalCount` and pagination stay correct.

### `viewableBy` presets on create

| Value | Effect |
|---|---|
| `Anyone` | Guest + Site Member get `VIEW` |
| `Members` | Site Member gets `VIEW` |
| `Owner` | Only owner (and admins) |

Concrete resources, actions, default grants and the permission required by
each endpoint: [permission-matrix.md](permission-matrix.md).

### Permissions API

Each permissioned entity exposes
`GET/PUT .../{id}/permissions` taking/returning
`[{ roleName, actionIds[] }]` — same shape as Liferay.

## Other requirements

- All input validated against OpenAPI schema; HTML fields sanitized.
- Uploads: size limit per instance, MIME sniffing, optional antivirus hook.
- Rate limiting per OAuth client (P2).
- No secrets in logs; tokens never logged.
- Tenant isolation enforced in the data-access layer (every query filtered by
  instance), with tests proving cross-tenant reads fail.
