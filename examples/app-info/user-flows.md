---
title: Snippet Vault — User Flows
status: verified
source: [src/routes/, README.md]
last-reviewed: 2026-07-01
---

# User Flows

Key journeys a user takes through Snippet Vault, confirmed against the UI and source routes.

## Flow 1: Save a new snippet

1. Open Snippet Vault in a browser (`http://localhost:3000` by default).
2. Click **New Snippet** in the top navigation.
3. Enter a **Title** (required) and select a **Language** from the dropdown.
4. Paste or type the code into the editor pane.
5. Optionally add a **Description** and one or more **Tags** (comma-separated).
6. Click **Save**. The snippet appears in the list immediately.

## Flow 2: Find and copy a snippet

1. Type a keyword into the **Search** bar at the top of the list view.
2. The list filters in real time against title, body, and description.
3. Optionally click a **Tag pill** to further narrow results.
4. Click the snippet row to open the detail view with syntax-highlighted code.
5. Click **Copy** — the code is in the clipboard, ready to paste.

## Flow 3: Manage tags

1. Navigate to the **Tags** panel (sidebar or `/tags` route).
2. View all tags and the snippet count for each.
3. Click a tag to rename it — the rename propagates to all snippets bearing that tag.
4. Click the trash icon to delete a tag. Deletion removes the tag from all snippets but does not
   delete the snippets themselves.

## Related Documents

- [Features](features.md)
- [UI Layout](ui-layout.md)
