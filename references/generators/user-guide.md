---
title: Generator — User Guide
status: verified
last-reviewed: 2026-07-02
---

# Generator: user-guide

Produces a complete end-user guide from the knowledge base. Follows the canonical shape defined in
`references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow in
`SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `features.md` | Feature inventory — what the app does, capability by capability | **required** |
| `user-flows.md` | Step-by-step flows — how users accomplish tasks | **required** |
| `00-overview.md` | App name, tagline, purpose, audience — feeds the Introduction | optional |
| `ui-layout.md` | Screen/panel layout, navigation structure — enriches step-by-step sections | optional |
| `faq-troubleshooting.md` | Known problems and resolutions — feeds the Troubleshooting section | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is not explicitly
listed here because it is selected globally by MANIFEST (`Used For: All uses`); if it clears the
trust gate it may be used for term definitions, but the guide is not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/user-guide/user-guide.md`.

The output is a self-contained Markdown file readable by end users without access to the
knowledge base. It must not contain internal references to `docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **Title** — Application name and guide subtitle (source: `00-overview.md`; if absent/not
   verified: use a `## TODO` placeholder for the app name).

2. **Introduction** — One paragraph: what the app is, who it is for, what goal this guide
   helps achieve (source: `00-overview.md`; if absent/not verified: `## TODO — Introduction
   requires a verified 00-overview.md`).

3. **Getting Started** — Prerequisites, first-run setup, and how to reach the main entry point
   (source: `user-flows.md` — first-run or onboarding flow; optionally enriched by `ui-layout.md`
   for navigation landmarks. If `ui-layout.md` is not verified: emit steps without UI references
   and mark layout-specific details as `## TODO`).

4. **[One section per key user flow]** — One `##` section per major flow extracted from
   `user-flows.md`. Each section title is the flow name. Content is a numbered step list. Where a
   step refers to a named UI element and `ui-layout.md` is verified, include the element name;
   otherwise omit and note as `## TODO`. (Source: `user-flows.md` required; `ui-layout.md`
   optional.)

5. **Feature Reference** — A Markdown table listing each feature: Name | What it does | Where to
   find it. The "What it does" column explains the *why* (the user benefit), not just the mechanic.
   (Source: `features.md` required. "Where to find it" column → `## TODO` per row if `ui-layout.md`
   is not verified.)

6. **Troubleshooting** — A Markdown table: Problem | Likely cause | Resolution. One row per issue
   extracted from `faq-troubleshooting.md`. (Source: `faq-troubleshooting.md` optional. If absent
   or not verified: `## TODO — Troubleshooting section requires a verified faq-troubleshooting.md`.)

7. **Appendix: Glossary** (optional) — Key terms and definitions drawn from `glossary.md` if
   verified. Omit the section entirely if `glossary.md` is not verified; do not note a `## TODO`
   since glossary absence is a minor enrichment gap, not a viability gap.

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- App capabilities → `features.md` only.
- Task steps → `user-flows.md` only.
- UI element names → `ui-layout.md` only (and only when verified).
- App purpose / audience → `00-overview.md` only (and only when verified).
- Known issues and resolutions → `faq-troubleshooting.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`features.md`, `user-flows.md`):**

- If **`user-flows.md`** is not verified (`todo` or `partial` or missing): the guide is not
  viable. A user guide without step-by-step flows is structurally empty. Do not attempt to
  generate content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # [App name] User Guide

  ## TODO — Guide not viable: user-flows.md is not verified

  `user-flows.md` must be `status: verified` before this guide can be generated.
  Run the `application-documentation` skill and fill in user-flows.md, then retry.

  Sections that would appear here when user-flows.md is available:
  - Getting Started
  - [Key user flows — one section each]
  - Feature Reference
  - Troubleshooting
  ```

  Record in provenance: Skipped: `user-flows.md (todo|partial|missing|no status)`.

- If **`features.md`** is not verified: the Feature Reference table (section 5) cannot be
  generated. Emit the section as:

  ```markdown
  ## Feature Reference

  ## TODO — Feature Reference requires a verified features.md.
  ```

  If `user-flows.md` IS verified, continue generating all other sections. The guide is still
  viable without the feature table.

**Optional docs (`00-overview.md`, `ui-layout.md`, `faq-troubleshooting.md`):**

- `00-overview.md` not verified → emit `## TODO` placeholders in the Introduction and Title;
  generate all other sections from remaining verified docs.
- `ui-layout.md` not verified → omit all references to specific UI element names in step sections;
  mark "Where to find it" cells in the Feature Reference table as `## TODO`; continue otherwise.
- `faq-troubleshooting.md` not verified → emit `## TODO` for the Troubleshooting section;
  continue otherwise.

A verified `glossary.md` may be appended as a consistency appendix; if it is `todo` or absent, omit
it silently — no Skipped entry, since it is a consistency enhancement, not a content source.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes at least
   `user-flows.md`. If it does not: emit the `## TODO` skeleton under **Status handling** above,
   print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `features.md`: feature names, descriptions, and user benefit for each.
   - From `user-flows.md`: flow names and numbered steps for each key flow.
   - From `00-overview.md` (if verified): app name, tagline, audience, and purpose.
   - From `ui-layout.md` (if verified): screen/panel names and navigation landmarks.
   - From `faq-troubleshooting.md` (if verified): problem/cause/resolution triples.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/user-guide/` if it does not exist. Write the artifact to
   `docs/generated/user-guide/user-guide.md`.

6. **Provenance.** Print the provenance block immediately after the artifact:

   ```markdown
   **Provenance**
   - Used: <doc> (verified), …
   - Skipped: <doc> (todo|partial|missing|no status), …
   - Gaps: <N> `## TODO` block(s) — <brief note per gap>
   ```

   Every verified Consumed doc actually read appears in **Used**. Every candidate dropped by the
   trust gate or found missing appears in **Skipped**. Every `## TODO` left in the artifact is
   counted and explained in **Gaps**.
