---
title: Generator — Training Curriculum
status: verified
last-reviewed: 2026-07-02
---

# Generator: training

Produces a training curriculum document from the knowledge base. Follows the canonical shape
defined in `references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow
in `SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust
gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `features.md` | Feature inventory — anchors learning objectives and module scope | **required** |
| `user-flows.md` | Step-by-step flows — provides the procedure content for one module per flow | **required** |
| `architecture.md` | System architecture — enriches technical modules with context for advanced learners | optional |
| `tech-stack.md` | Technology choices — enriches technical modules for developer-track learners | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is selected globally
by MANIFEST (`Used For: All uses`); if it clears the trust gate it is referenced in the Glossary
Refs section; the curriculum is not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/training/curriculum.md`.

The output is a self-contained Markdown file structured as a training curriculum. It must not
contain internal references to `docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **Learning Objectives** — A bulleted list of what a learner will be able to do after completing
   the curriculum. Each objective is derived from a feature or flow and stated as an outcome
   ("By the end of this curriculum, you will be able to…"). (Source: `features.md` required;
   `user-flows.md` required. If either is not verified, the section is partially blocked — see
   **Status handling**.)

2. **Modules** — One `##` section per key user flow extracted from `user-flows.md`. Each module:
   - Module title (flow name)
   - Short description of what the learner practices
   - Numbered step list drawn from the flow steps
   - Feature callout box: the features used in this flow (source: `features.md`)
   - Technical context sub-section (source: `architecture.md` or `tech-stack.md` if verified;
     if neither is verified: `## TODO — Technical context requires a verified architecture.md
     or tech-stack.md`)

   (Source: `user-flows.md` required; `features.md` required; `architecture.md` optional;
   `tech-stack.md` optional.)

3. **Exercises** — One practical exercise per module. Each exercise presents a scenario, a task,
   and the expected outcome. Scenarios are grounded in the flow steps and features already
   documented. (Source: `user-flows.md` required; `features.md` required.)

4. **Glossary Refs** — A short table: Term | Definition | Source doc. Terms are drawn from
   `glossary.md` if verified and are limited to terms that appear in the curriculum. (Source:
   `glossary.md` optional via MANIFEST global selection. If `glossary.md` is not verified: omit
   this section entirely — glossary absence is a minor enrichment gap, not a viability gap.)

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- Feature names, descriptions, and scope → `features.md` only.
- Flow names and numbered steps → `user-flows.md` only.
- Architecture concepts used in technical modules → `architecture.md` only (and only when
  verified).
- Technology names used in technical modules → `tech-stack.md` only (and only when verified).
- Term definitions in Glossary Refs → `glossary.md` only (and only when verified via MANIFEST).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`features.md`, `user-flows.md`):**

- If **`user-flows.md`** is not verified (`todo` or `partial` or missing): the curriculum is not
  viable. Modules are built one-per-flow; without flows there is no module content. Do not attempt
  to generate content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # Training Curriculum

  ## TODO — Curriculum not viable: user-flows.md is not verified

  `user-flows.md` must be `status: verified` before a training curriculum can be generated.
  Run the `application-documentation` skill and fill in user-flows.md, then retry.

  Sections that would appear here when user-flows.md is available:
  - Learning Objectives
  - Modules (one per flow)
  - Exercises
  - Glossary Refs
  ```

  Record in provenance: Skipped: `user-flows.md (todo|partial|missing|no status)`.

- If **`features.md`** is not verified: Learning Objectives (feature-derived), Feature Callout
  sections inside Modules, and Exercises cannot be generated. Emit each affected section as:

  ```markdown
  ## TODO — [section name] requires a verified features.md.
  ```

  If `user-flows.md` IS verified, continue generating Module step lists and Exercises based on
  flow steps alone. The curriculum is still partially viable.

**Optional docs (`architecture.md`, `tech-stack.md`):**

- `architecture.md` not verified → emit `## TODO` for the Technical Context sub-section inside
  each module; continue otherwise.
- `tech-stack.md` not verified → omit technology-specific detail from Technical Context; if
  `architecture.md` IS verified, use it alone; if neither is verified, the sub-section is
  `## TODO`.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes at least
   `user-flows.md`. If it does not: emit the `## TODO` skeleton under **Status handling** above,
   print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `features.md` (if verified): feature names, descriptions, and user benefits.
   - From `user-flows.md`: all named flows with their numbered steps.
   - From `architecture.md` (if verified): key architectural concepts relevant to the flows.
   - From `tech-stack.md` (if verified): technology names and their roles.
   - From `glossary.md` (if verified via MANIFEST): terms that appear in the curriculum.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/training/` if it does not exist. Write the artifact to
   `docs/generated/training/curriculum.md`.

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
