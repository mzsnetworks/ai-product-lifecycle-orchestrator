---
title: Generator — Marketing Campaign
status: verified
last-reviewed: 2026-07-02
---

# Generator: marketing

Produces a short-form marketing campaign document (positioning line, social posts, email, and key
benefits) from the knowledge base. Follows the canonical shape defined in
`references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow in
`SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `00-overview.md` | App name, tagline, value proposition, and purpose — anchors every copy piece | **required** |
| `features.md` | Feature inventory and user benefits — feeds key benefits and social proof points | **required** |
| `users.md` | Audience segments and pain points — shapes tone, persona targeting, and email copy | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is not explicitly
listed here because it is selected globally by MANIFEST (`Used For: All uses`); if it clears the
trust gate it may be used for term definitions, but the campaign document is not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/marketing/campaign.md`.

The output is a self-contained Markdown file containing all campaign copy assets. It must not
contain internal references to `docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **Positioning Line** — One sentence: "[App name] is the [category] that [unique benefit] for
   [audience]." Drawn directly from the value proposition in `00-overview.md`. (Source:
   `00-overview.md` required. If absent or not verified: `## TODO — Positioning Line requires a
   verified 00-overview.md`.)

2. **Social Posts** — Three short-form posts (each ≤ 280 characters), one per distinct benefit
   angle. Each post must cite a specific feature or value claim grounded in the Consumed docs.
   Label each post with its suggested platform tone (e.g. "Twitter/X", "LinkedIn", "General").
   (Source: `00-overview.md` required; `features.md` required; `users.md` optional for audience
   targeting. If `features.md` is not verified: `## TODO — Social Posts cannot be grounded without
   a verified features.md`.)

3. **Short Email** — Subject line + body (≤ 150 words). Opens with the problem the reader has,
   pivots to the app as the solution, and closes with a CTA. Audience framing drawn from
   `users.md` if verified; otherwise use the generic audience description from `00-overview.md`.
   (Source: `00-overview.md` required; `features.md` required; `users.md` optional.)

4. **Key Benefits** — A Markdown table: Benefit | Supporting Feature | Audience Segment. One row
   per top benefit extracted from `features.md`. The Audience Segment column is populated from
   `users.md` if verified; otherwise marked `## TODO` per row. (Source: `features.md` required;
   `users.md` optional.)

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- App name, tagline, and value proposition → `00-overview.md` only.
- Feature names and benefit claims → `features.md` only.
- Audience segments, pain points, and persona language → `users.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`00-overview.md`, `features.md`):**

- If **`00-overview.md`** is not verified (`todo` or `partial` or missing): the campaign is not
  viable. Without a value proposition there is no positioning and no credible copy. Do not attempt
  to generate content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # [App name] — Marketing Campaign

  ## TODO — Campaign not viable: 00-overview.md is not verified

  `00-overview.md` must be `status: verified` before marketing copy can be generated.
  Run the `application-documentation` skill and fill in 00-overview.md, then retry.

  Sections that would appear here when 00-overview.md is available:
  - Positioning Line
  - Social Posts
  - Short Email
  - Key Benefits
  ```

  Record in provenance: Skipped: `00-overview.md (todo|partial|missing|no status)`.

- If **`features.md`** is not verified: Social Posts, Short Email, and Key Benefits cannot be
  grounded. Emit only the Positioning Line (if `00-overview.md` is verified) and mark the
  remaining sections as `## TODO`:

  ```markdown
  ## Social Posts

  ## TODO — Social Posts require a verified features.md.

  ## Short Email

  ## TODO — Short Email requires a verified features.md.

  ## Key Benefits

  ## TODO — Key Benefits requires a verified features.md.
  ```

  If `00-overview.md` IS verified, continue generating the Positioning Line. Record
  `features.md (todo|partial|missing|no status)` in provenance Skipped.

**Optional docs (`users.md`):**

- `users.md` not verified → use generic audience language from `00-overview.md` in the email;
  mark "Audience Segment" cells in the Key Benefits table as `## TODO`; continue generating all
  other sections.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes at least
   `00-overview.md`. If it does not: emit the `## TODO` skeleton under **Status handling** above,
   print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `00-overview.md`: app name, tagline, value proposition, and purpose statement.
   - From `features.md` (if verified): feature names and user-facing benefit descriptions.
   - From `users.md` (if verified): audience segments, pain points, and role names.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/marketing/` if it does not exist. Write the artifact to
   `docs/generated/marketing/campaign.md`.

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
