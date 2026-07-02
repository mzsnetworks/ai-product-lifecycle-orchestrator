---
title: Generator — Support Help Document
status: verified
last-reviewed: 2026-07-02
---

# Generator: support

Produces a support help document (FAQ, troubleshooting table, and how-to snippets) from the
knowledge base. Follows the canonical shape defined in
`references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow in
`SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `faq-troubleshooting.md` | Known questions, issues, causes, and resolutions — primary source | **required** |
| `features.md` | Feature inventory — enriches how-to snippets with feature context | optional |
| `user-flows.md` | Step-by-step flows — used to generate accurate how-to procedure snippets | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is not explicitly
listed here because it is selected globally by MANIFEST (`Used For: All uses`); if it clears the
trust gate it may be used for term definitions, but the help document is not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/support/help.md`.

The output is a self-contained Markdown file readable by end users and support agents without
access to the knowledge base. It must not contain internal references to `docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **FAQ** — A question-and-answer list. Each entry: bold question, answer paragraph beneath it.
   Source entries drawn from the FAQ portion of `faq-troubleshooting.md`. (Source:
   `faq-troubleshooting.md` required. This section must have content for the document to be
   viable.)

2. **Troubleshooting** — A Markdown table with columns: Problem | Likely Cause | Fix. One row per
   issue extracted from `faq-troubleshooting.md`. The Fix column must describe a concrete
   resolution; if only a cause is documented without a fix, note the cell as
   `## TODO — fix not documented`. (Source: `faq-troubleshooting.md` required.)

3. **How-To Snippets** — Short numbered-step procedures for the most common tasks a support user
   asks about. One procedure per common task, derived from `user-flows.md` and cross-referenced
   with `features.md` for feature names. (Source: `user-flows.md` optional; `features.md`
   optional. If both are absent or not verified: `## TODO — How-To Snippets require at least one
   verified user-flows.md or features.md`. If only one is verified, generate what is possible from
   that source alone.)

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- Questions, causes, and resolutions → `faq-troubleshooting.md` only.
- Feature names used in how-to snippets → `features.md` only (and only when verified).
- Procedure steps in how-to snippets → `user-flows.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`faq-troubleshooting.md`):**

- If **`faq-troubleshooting.md`** is not verified (`todo` or `partial` or missing): the help
  document is not viable. FAQ and Troubleshooting are the core of this artifact and cannot be
  fabricated. Do not attempt to generate content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # Support Help

  ## TODO — Help document not viable: faq-troubleshooting.md is not verified

  `faq-troubleshooting.md` must be `status: verified` before the support document can be generated.
  Run the `application-documentation` skill and fill in faq-troubleshooting.md, then retry.

  Sections that would appear here when faq-troubleshooting.md is available:
  - FAQ
  - Troubleshooting
  - How-To Snippets
  ```

  Record in provenance: Skipped: `faq-troubleshooting.md (todo|partial|missing|no status)`.

**Optional docs (`features.md`, `user-flows.md`):**

- `features.md` not verified → omit feature-name context from How-To Snippets; generate snippet
  steps from `user-flows.md` alone if verified; mark feature-name references as `## TODO` where
  needed.
- `user-flows.md` not verified → omit numbered-step procedures from How-To Snippets; if
  `features.md` IS verified, generate brief feature-based how-to notes; otherwise emit:
  `## TODO — How-To Snippets require at least one verified user-flows.md or features.md`.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes
   `faq-troubleshooting.md`. If it does not: emit the `## TODO` skeleton under **Status handling**
   above, print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `faq-troubleshooting.md`: all FAQ question-answer pairs and all troubleshooting triples
     (problem, cause, resolution).
   - From `features.md` (if verified): feature names and short descriptions for how-to context.
   - From `user-flows.md` (if verified): named flows and their numbered steps for how-to snippets.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/support/` if it does not exist. Write the artifact to
   `docs/generated/support/help.md`.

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
