---
title: Generator — Website Copy
status: verified
last-reviewed: 2026-07-02
---

# Generator: website-copy

Produces a landing-page copy document from the knowledge base. Follows the canonical shape defined
in `references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow in
`SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `00-overview.md` | App name, tagline, value proposition, and purpose — feeds the hero section | **required** |
| `features.md` | Feature inventory — provides the capability list for the feature highlights section | **required** |
| `users.md` | Audience segments and their goals — feeds the "who it's for" section | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is not explicitly
listed here because it is selected globally by MANIFEST (`Used For: All uses`); if it clears the
trust gate it may be used for term definitions, but the landing page is not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/website-copy/landing.md`.

The output is a self-contained Markdown file structured as landing-page copy sections. It must not
contain internal references to `docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **Hero** — Headline (app name + one-line value proposition) and a two-to-three sentence
   sub-headline that states the core problem solved and the outcome delivered. (Source:
   `00-overview.md` required. If absent or not verified: `## TODO — Hero section requires a
   verified 00-overview.md`.)

2. **Feature Highlights** — A three-to-six item grid or bulleted list. Each item: feature name,
   one-sentence benefit statement (the *why*, not just the mechanic). (Source: `features.md`
   required. If absent or not verified: `## TODO — Feature Highlights section requires a verified
   features.md`.)

3. **Who It's For** — One short paragraph or persona bullets describing the target audience and the
   jobs-to-be-done they bring to the app. (Source: `users.md` optional. If absent or not verified:
   `## TODO — Who It's For section requires a verified users.md`.)

4. **Call to Action (CTA)** — A closing paragraph and a placeholder button label (e.g. "Get
   started →"). The CTA text is derived from the value proposition in `00-overview.md`. (Source:
   `00-overview.md` required. If `00-overview.md` is not verified, this section is also a
   `## TODO`.)

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- App name, tagline, and value proposition → `00-overview.md` only.
- Feature names and benefit statements → `features.md` only.
- Audience descriptions and persona details → `users.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`00-overview.md`, `features.md`):**

- If **`00-overview.md`** is not verified (`todo` or `partial` or missing): the landing page is not
  viable. Without a value proposition there is no hero and no CTA. Do not attempt to generate
  content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # [App name] — Landing Page

  ## TODO — Landing page not viable: 00-overview.md is not verified

  `00-overview.md` must be `status: verified` before website copy can be generated.
  Run the `application-documentation` skill and fill in 00-overview.md, then retry.

  Sections that would appear here when 00-overview.md is available:
  - Hero
  - Feature Highlights
  - Who It's For
  - Call to Action
  ```

  Record in provenance: Skipped: `00-overview.md (todo|partial|missing|no status)`.

- If **`features.md`** is not verified: the Feature Highlights section cannot be generated. Emit
  it as:

  ```markdown
  ## Feature Highlights

  ## TODO — Feature Highlights requires a verified features.md.
  ```

  If `00-overview.md` IS verified, continue generating the Hero and CTA sections. The landing page
  is still partially viable.

**Optional docs (`users.md`):**

- `users.md` not verified → emit `## TODO` for the Who It's For section; continue generating all
  other sections from remaining verified docs.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes at least
   `00-overview.md`. If it does not: emit the `## TODO` skeleton under **Status handling** above,
   print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `00-overview.md`: app name, tagline, value proposition, core problem solved, and intended
     outcome.
   - From `features.md` (if verified): feature names and user-facing benefit descriptions.
   - From `users.md` (if verified): audience segments, roles, and jobs-to-be-done.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/website-copy/` if it does not exist. Write the artifact to
   `docs/generated/website-copy/landing.md`.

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
