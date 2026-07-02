---
title: Snippet Vault — Users
status: verified
source: [README.md]
last-reviewed: 2026-07-01
---

# Users

Target users and personas. Snippet Vault is single-user by design — no accounts, no sharing.

## Persona 1: Solo Developer

| Attribute | Detail |
|-----------|--------|
| Who | Individual developer running Snippet Vault on their own machine |
| Goal | Quickly save and retrieve personal code solutions without leaving the editor flow |
| Pain point | Snippets live across browser bookmarks, gists, and chat logs — slow to find |
| How they use it | Saves patterns and one-liners as they work; searches by keyword or tag when needed |
| Technical comfort | High — comfortable self-hosting a Docker container |

## Persona 2: Small Team (shared instance)

| Attribute | Detail |
|-----------|--------|
| Who | A team of 2–5 developers sharing a single Snippet Vault instance on a LAN |
| Goal | Build a shared library of team-agreed patterns (linting configs, SQL templates, CI snippets) |
| Pain point | Team knowledge lives in individual heads or scattered wikis |
| How they use it | One member maintains the instance; others read and copy from shared snippets via the REST API or browser |
| Technical comfort | High — at least one member manages the deployment |

## Out of Scope

Multi-tenant accounts, fine-grained permissions, and public sharing are not current features.
See [Roadmap](roadmap.md) for planned direction.

## Related Documents

- [Features](features.md)
- [User Flows](user-flows.md)
