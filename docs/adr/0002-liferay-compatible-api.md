# ADR 0002 — Liferay-compatible API surface

- Status: Proposed
- Date: 2026-11-26

## Context

The goal is a CMS "almost identical" to Liferay CE. Without a UI, identity
with Liferay is defined by the API: resource names, URLs, parameters, payload
shapes and permission behaviour.

## Decision

OpenRay's REST APIs follow Liferay 7.4 CE Headless APIs
(`headless-delivery`, `headless-admin-user`, `headless-admin-taxonomy`,
`headless-admin-content`, `headless-batch-engine`) for the resources in scope:

- Same base paths (`/o/{api}/v1.0`), resource paths and HTTP methods.
- Same JSON field names and shapes for the fields OpenRay supports.
- Same query parameters (`page`, `pageSize`, `filter`, `sort`, `search`,
  `fields`, `nestedFields`, `restrictFields`, `flatten`).
- Same `actions` (HATEOAS) and `Page` envelope.

Differences are allowed only when deliberate and documented in
`docs/api/resources.md`, e.g. unsupported fields, better error details.

OpenRay's OpenAPI specs are **written by us**, using Liferay's published
behaviour as the reference. Liferay source code is not copied.

## Consequences

- Existing Liferay headless clients (and Liferay's GraphQL clients, later) can
  move to OpenRay with little change.
- We inherit some Liferay API quirks; we accept them for compatibility.
- A reference Liferay 7.4 CE instance (Docker `liferay/portal`) is needed for
  verifying behaviour and for compatibility tests.
- Licensing of reusing API shapes must be confirmed (see open questions).

## Alternatives considered

- **Own API design inspired by Liferay** — cleaner, but loses the main
  differentiator (drop-in for existing clients).
