---
title: Snippet Vault User Guide
generated-by: user-guide generator
generator-ref: references/generators/user-guide.md
kb-source: examples/app-info/
generated-on: 2026-07-02
---

# Snippet Vault User Guide

## Introduction

Snippet Vault is a personal code-snippet manager: a lightweight web application that lets
developers save, tag, search, and copy reusable code in one place. It is designed for individual
developers who accumulate useful code across projects and want a faster retrieval method than
scattered gists, text files, or browser bookmarks. Developers routinely re-write or re-search for
snippets they have already solved — Snippet Vault gives a single, searchable, tagged home for that
code so retrieval takes seconds rather than minutes.

## Getting Started

Snippet Vault runs as a self-hosted, single-container web application. No accounts, sign-ups, or
external services are required; it stores all snippets in a local SQLite database.

To open Snippet Vault, navigate to `http://localhost:3000` in any modern browser. This is the
default address when running locally.

## TODO — Interface Layout and Navigation

`ui-layout.md` was not verified (status: `todo`) and was excluded by the trust gate. Once that
document is complete and verified, this section will describe the application's full interface
layout — panel names, navigation structure, and where each feature lives in the UI. Any step in
this guide that references a UI element (e.g. top navigation, sidebar) draws that name from
`user-flows.md` (verified); broader orientation about the interface must wait for `ui-layout.md`.

## Save a New Snippet

1. Open Snippet Vault in a browser (`http://localhost:3000` by default).
2. Click **New Snippet** in the top navigation.
3. Enter a **Title** (required) and select a **Language** from the dropdown.
4. Paste or type the code into the editor pane.
5. Optionally add a **Description** and one or more **Tags** (comma-separated).
6. Click **Save**. The snippet appears in the list immediately.

## Find and Copy a Snippet

1. Type a keyword into the **Search** bar at the top of the list view.
2. The list filters in real time against title, body, and description.
3. Optionally click a **Tag pill** to further narrow results.
4. Click the snippet row to open the detail view with syntax-highlighted code.
5. Click **Copy** — the code is in the clipboard, ready to paste.

## Manage Tags

1. Navigate to the **Tags** panel (sidebar or `/tags` route).
2. View all tags and the snippet count for each.
3. Click a tag to rename it — the rename propagates to all snippets bearing that tag.
4. Click the trash icon to delete a tag. Deletion removes the tag from all snippets but does not
   delete the snippets themselves.

## Feature Reference

The table below covers every user-facing capability confirmed in the current release. A
"Where to find it" column is not included because `ui-layout.md` was not verified; see the
[TODO — Interface Layout and Navigation](#todo--interface-layout-and-navigation) section above for
the expected gap.

| Feature | What it does |
|---------|--------------|
| Save snippet | Store any piece of reusable code with a title, language tag, and optional description so you can retrieve it later. |
| Tag | Attach one or more free-text tags to a snippet to group and filter your library; tags are auto-suggested from your existing set. |
| Full-text search | Search snippet titles, bodies, and descriptions in real time — results update instantly with no indexing delay. |
| One-click copy | Copy the snippet body to your clipboard with a single button; falls back to `document.execCommand('copy')` on browsers that do not support the Clipboard API. |
| Syntax highlight | View code with language-appropriate coloring in the snippet viewer; the language is detected from the language field set when saving the snippet. |
| REST API | Access and manage snippets programmatically via `GET /snippets`, `POST /snippets`, `PUT /snippets/:id`, and `DELETE /snippets/:id`. |

## Troubleshooting

| Problem | Likely Cause | Resolution |
|---------|--------------|------------|
| Cannot access Snippet Vault from another machine on the network | Server binds to `localhost` by default | Set `HOST=0.0.0.0` before starting: `HOST=0.0.0.0 npm start`. Then access via your machine's LAN IP (e.g. `http://192.168.1.10:3000`). There is no authentication — only do this on a trusted network. |
| Searched for a keyword known to be in a snippet but got no results | Running v0.1, where full-text search was not yet available | Upgrade to v0.2; full-text search over snippet body and description was added in that release. |
| The Copy button does nothing | The Clipboard API requires a secure context (HTTPS or `localhost`); it is blocked over plain HTTP on a LAN IP | (1) Access Snippet Vault via `localhost` on the same machine; (2) put Snippet Vault behind a reverse proxy with a TLS certificate; (3) the `document.execCommand('copy')` fallback is not reliable in all modern browsers — options 1 or 2 are preferred for reliability. |

---

**Provenance**
- Used: `00-overview.md` (verified), `features.md` (verified), `user-flows.md` (verified), `faq-troubleshooting.md` (verified)
- Skipped: `ui-layout.md` (todo)
- Gaps: 1 `## TODO` (UI/navigation detail, source `ui-layout.md` unavailable)
