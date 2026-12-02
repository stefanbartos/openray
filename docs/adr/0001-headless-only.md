# ADR 0001 — Headless only, no UI

- Status: Accepted
- Date: 2026-11-26

## Context

Liferay Portal combines a content repository, a permission system, a page
rendering engine, an admin UI and a plugin runtime. Most new projects consume
content through APIs and build their own frontends.

## Decision

OpenRay exposes all functionality through HTTP APIs only. It ships no admin
UI, no page/layout rendering, no portlets, themes or fragments.

## Consequences

- Much smaller scope; effort goes into the domain model, permissions and API quality.
- Every administrative task (creating structures, managing roles, …) must be
  possible through the API — the API is complete, not just "delivery".
- Content editors need a separate UI. Options: a later separate project,
  a third-party admin built on the OpenAPI specs, or API clients/scripts.
- OpenAPI documentation is a first-class deliverable.
