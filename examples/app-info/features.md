---
title: Snippet Vault — Features
status: verified
source: [README.md, src/routes/, src/components/]
last-reviewed: 2026-07-01
---

# Features

User-facing capabilities confirmed against the running app and source. One row per feature.

| Feature | What it does | Notes |
|---------|--------------|-------|
| Save snippet | Store code with a title, language tag, and optional description | Persisted to SQLite via REST API |
| Tag | Attach one or more free-text tags to a snippet | Multiple tags per snippet; tags are auto-suggested from existing set |
| Full-text search | Search snippet titles, bodies, and descriptions in real time | Client-side filter on fetched snippets; no indexing lag |
| One-click copy | Copy the snippet body to clipboard with a single button | Uses Clipboard API; falls back to `execCommand` on older browsers |
| Syntax highlight | Display code with language-appropriate coloring in the viewer | Powered by highlight.js; language detected from the language field |
| REST API | Programmatic CRUD access to snippets over HTTP | Endpoints: `GET /snippets`, `POST /snippets`, `PUT /snippets/:id`, `DELETE /snippets/:id` |

## Related Documents

- [User Flows](user-flows.md)
- [Data Model](data-model.md)
- [Changelog](changelog.md)
