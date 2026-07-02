---
title: Snippet Vault — Changelog
status: verified
source: [CHANGELOG.md, git log]
last-reviewed: 2026-07-01
---

# Changelog

Release history for Snippet Vault. Newest first.

## v0.2 — 2026-05-15

### Added
- Syntax highlighting via highlight.js — language detected from the snippet's language field.
- REST API endpoints for programmatic CRUD: `GET /snippets`, `POST /snippets`,
  `PUT /snippets/:id`, `DELETE /snippets/:id`.
- Tag management panel: rename and delete tags with propagation across all snippets.

### Changed
- Search now filters on snippet **body** in addition to title and description (full-text).
- Copy button moved to the snippet detail view for visibility.

### Fixed
- Tags with spaces caused broken filter URLs — spaces now encoded correctly.

---

## v0.1 — 2026-03-01

### Added
- Initial release: create, view, and delete snippets with a title and language field.
- Tag field (comma-separated) stored and displayed but not yet filterable.
- One-click copy to clipboard (Clipboard API).
- Basic keyword search on title only.
- SQLite persistence via a minimal REST API.

## Related Documents

- [Features](features.md)
- [Roadmap](roadmap.md)
