---
name: ai-product-lifecycle-orchestrator
description: Use when the user wants to turn an existing app's docs/app-info/ knowledge base into a downstream artifact — a user guide, release notes, website copy, an infographic, an executive deck, marketing, support docs, training material, or sales enablement. Routes the request to the right generator and produces the artifact under docs/generated/. NOT for documenting an app (use application-documentation) and NOT for writing a PRD.
---

# AI Product Lifecycle Orchestrator

## What This Does

This skill is the **output layer** of a two-skill pipeline:

```
docs/app-info/          (knowledge layer)   ← produced by the application-documentation skill
      │
      ▼
Orchestrator            (routing layer)     ← THIS skill: pick docs, pick generator
      │
      ▼
docs/generated/<artifact>/  (output layer)  ← downstream artifacts written here
```

The `application-documentation` skill produces a structured knowledge base at `docs/app-info/`. This skill reads that knowledge base and routes a user request ("write a user guide", "make an infographic") to the right generator, which produces the requested artifact.

**Core rule:** This skill never invents application facts. Every claim in a generated artifact must trace back to a `verified` source document in `docs/app-info/`. When a needed fact is absent or its source document is `todo`/`partial`, the artifact notes the gap as a `## TODO` rather than filling it in. Honoring doc `status` is what makes generated artifacts trustworthy — the whole point of a knowledge-grounded pipeline.

---

## Request → Generator Routing Table

Match the user's request against this table to choose the generator. Each generator lives at `references/generators/<name>.md`.

| If the request is about… | Route to generator |
|--------------------------|--------------------|
| infographic, visual one-pager | `infographic` (emits a brief) |
| user guide, how-to, manual, docs for end users | `user-guide` |
| release notes, changelog announcement, "what's new" | `release-notes` |
| landing page, website copy, homepage, marketing site | `website-copy` |
| executive deck, board deck, slide presentation | `executive-presentation` (emits a brief) |
| marketing campaign, social posts, ads, email | `marketing` |
| help center, FAQ, support/troubleshooting docs | `support` |
| training course, curriculum, onboarding material | `training` |
| sales enablement, demo script, pitch, one-pager for sales | `sales-enablement` |

If the request matches none of the above or is ambiguous, ask the user which artifact they want before routing.

> **Why a table?** A small, explicit mapping means the routing decision is auditable and deterministic. If a new artifact type is needed, add a row here and create the corresponding `references/generators/<name>.md` — no other file changes are needed to wire it up.

---

## 5-Step Generation Flow

Every artifact produced by this skill follows these five steps in order. The steps are a contract — later tasks (generators, quality checklist, eval) depend on these exact names and sequence.

### Step 1 — Locate the knowledge base

Look for `docs/app-info/` in the project root.

- If the directory is absent: tell the user to run the `application-documentation` skill first to produce the knowledge base, then stop. Nothing can proceed without it.
- If it exists: confirm `MANIFEST.md` and `INDEX.md` are present (both are emitted by the doc skill). If either is missing, warn the user — the pipeline will degrade to manual doc selection.

### Step 2 — Select candidate docs

Read `docs/app-info/MANIFEST.md` and match the requested artifact type against its `Used For` column. The matching rows identify the candidate document set for this generation run.

Do **not** hardcode a file-to-artifact mapping here. `MANIFEST.md` is the source of truth for that routing; it was produced by the doc skill and reflects what actually exists. Reading it at runtime means the orchestrator stays correct even if the doc set evolves.

For the full selection algorithm (multi-artifact requests, tie-breaking, optional vs. required docs) see `references/document-selection.md`.

### Step 3 — Apply the trust gate

Read `docs/app-info/INDEX.md` (the status table) and each candidate document's frontmatter `status` field.

- **Keep** documents with `status: verified`.
- **Drop** documents with `status: todo` or `status: partial`. Record each dropped document and the reason (its status) for the provenance report in Step 5.

This is a free quality gate: generated artifacts never quote unverified stubs. MANIFEST answers *what feeds what*; the trust gate answers *what's trustworthy right now*. Two tables, two jobs, no overlap.

### Step 4 — Generate

Open `references/generators/<generator>.md` (using the generator name from the routing table above) and follow its instructions, using only the `verified` documents retained after Step 3.

Before writing any output:

1. Run `references/quality-checklist.md` — verify that the planned artifact meets the checklist criteria against the verified docs.
2. Write the artifact to `docs/generated/<artifact>/` (the generator file specifies the exact filename and subfolder).

Two generators — `infographic` and `executive-presentation` — emit a *brief* (a structured Markdown brief for a designer or presentation tool) rather than a final document. All other generators emit final Markdown.

### Step 5 — Report provenance

After writing the artifact, print a provenance summary:

- **Docs used** — list each verified doc referenced, with its status.
- **Docs skipped** — list each candidate dropped by the trust gate, with its status and the fact(s) it would have contributed.
- **Gaps** — list every `## TODO` left in the artifact, explaining what fact was missing or unverified. These are action items for the user to fill in once the doc skill documents those areas.

> **Why provenance?** Users and reviewers need to know what the artifact is based on and where the holes are. A plain list of TODOs with context is more useful than a confident-sounding artifact with silent omissions.

---

## Quick-Reference: Generator Files

All generator references live under `references/generators/`. This table is for navigation only — the routing table above governs which one to open.

| Generator file | Artifact type | Output format |
|---|---|---|
| `references/generators/infographic.md` | Infographic, visual one-pager | Brief (Markdown) |
| `references/generators/user-guide.md` | User guide, how-to, manual | Final Markdown |
| `references/generators/release-notes.md` | Release notes, "what's new" | Final Markdown |
| `references/generators/website-copy.md` | Website / landing page copy | Final Markdown |
| `references/generators/executive-presentation.md` | Executive deck, slide deck | Brief (Markdown) |
| `references/generators/marketing.md` | Marketing campaign, social, ads | Final Markdown |
| `references/generators/support.md` | Help center, FAQ, troubleshooting | Final Markdown |
| `references/generators/training.md` | Training course, onboarding | Final Markdown |
| `references/generators/sales-enablement.md` | Sales one-pager, demo script, pitch | Final Markdown |

---

## Related Files

| File | Role |
|------|------|
| `references/document-selection.md` | Full selection algorithm — how to map request to candidate docs via MANIFEST |
| `references/quality-checklist.md` | Pre-write checklist run before every artifact |
| `references/generators/<name>.md` | Generator-specific instructions (one file per artifact type) |
| `examples/` | End-to-end worked example (user guide generated from a sample knowledge base) |
| `docs/app-info/MANIFEST.md` | Runtime routing table — which doc feeds which artifact |
| `docs/app-info/INDEX.md` | Runtime trust table — which docs are verified vs. todo/partial |
