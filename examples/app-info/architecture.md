---
title: Snippet Vault — Architecture
status: partial
source: [src/, package.json]
last-reviewed: 2026-07-01
---

# Architecture

## Components

Snippet Vault has three main components:

| Component | Role | Technology |
|-----------|------|------------|
| SPA (front end) | Browser UI — list, search, create, tag snippets | Vanilla JS + highlight.js |
| REST API (back end) | HTTP server exposing CRUD endpoints for snippets | Node.js + Express |
| Database | Persistent store for all snippet data | SQLite (single file) |

The SPA and API are served from the same Node process. Static files (HTML, JS, CSS) are served
from the API's `public/` directory. The SPA calls the API at relative paths (`/snippets`, etc.),
so no CORS configuration is needed for the default single-origin setup.

## Data Flow (high level)

User action in the browser → SPA calls REST endpoint → Express handler reads/writes SQLite →
JSON response returned → SPA updates the UI.

## TODO

- Data-flow diagram (Mermaid sequence or component diagram) is missing — add once data-model is
  confirmed. Block on `data-model.md` being upgraded from `todo` to `verified`.
- Confirm whether the `public/` static-file approach is correct or if a separate dev server is
  used in development.

## Related Documents

- [Tech Stack](tech-stack.md)
- [Data Model](data-model.md)
- [Deployment](deployment.md)
