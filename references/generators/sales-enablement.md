---
title: Generator — Sales Enablement One-Pager
status: verified
last-reviewed: 2026-07-02
---

# Generator: sales-enablement

Produces a sales enablement one-pager (elevator pitch, pain-to-solution table, demo script, and
objection handling) from the knowledge base. Follows the canonical shape defined in
`references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow in
`SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `00-overview.md` | App name, tagline, value proposition, and purpose — anchors the pitch | **required** |
| `features.md` | Feature inventory and user benefits — feeds the pain→solution table and objections | **required** |
| `users.md` | Audience segments and pain points — enriches pain→solution table and objection handling | optional |
| `user-flows.md` | Step-by-step flows — provides a grounded script for the demo section | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is not explicitly
listed here because it is selected globally by MANIFEST (`Used For: All uses`); if it clears the
trust gate it may be used for term definitions, but the one-pager is not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/sales-enablement/one-pager.md`.

The output is a self-contained Markdown file readable by sales representatives without access to
the knowledge base. It must not contain internal references to `docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **Elevator Pitch** — Two-to-three sentences: what the app is, the core problem it solves, and
   the measurable outcome it delivers. Written at a level a non-technical buyer can grasp in under
   30 seconds. (Source: `00-overview.md` required. If absent or not verified: `## TODO — Elevator
   Pitch requires a verified 00-overview.md`.)

2. **Pain → Solution** — A Markdown table with columns: Customer Pain | How the App Solves It |
   Relevant Feature. Each row maps one audience pain point to a specific app capability. Pain
   points drawn from `users.md` if verified; if not verified, inferred from `00-overview.md`
   problem statement (limited to what `00-overview.md` explicitly states — no fabrication).
   Relevant Feature column drawn from `features.md`. (Source: `00-overview.md` required;
   `features.md` required; `users.md` optional. If `features.md` is not verified: `## TODO —
   Pain → Solution table requires a verified features.md`.)

3. **Demo Script** — A numbered talk-track aligned to a key user flow. Each step: sales rep action
   or narration, then what appears on screen. The script follows the flow steps from `user-flows.md`
   and names the features exercised at each step. (Source: `user-flows.md` optional; `features.md`
   required for feature naming. If `user-flows.md` is not verified: `## TODO — Demo Script requires
   a verified user-flows.md`. If `features.md` is not verified: feature names in the script are
   marked `## TODO`.)

4. **Objection Handling** — A Markdown table: Common Objection | Response. Objections are grounded
   in the documented feature set and known pain points. Responses counter each objection using only
   claims that can be traced to `features.md` or `00-overview.md`. (Source: `features.md` required;
   `00-overview.md` required; `users.md` optional for objection framing. If `features.md` is not
   verified: `## TODO — Objection Handling requires a verified features.md`.)

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- App name, tagline, value proposition, and problem statement → `00-overview.md` only.
- Feature names, capabilities, and benefits → `features.md` only.
- Audience pain points and segment names → `users.md` only (and only when verified).
- Demo flow steps and screen actions → `user-flows.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`00-overview.md`, `features.md`):**

- If **`00-overview.md`** is not verified (`todo` or `partial` or missing): the one-pager is not
  viable. Without a value proposition there is no credible pitch and no objection-handling
  foundation. Do not attempt to generate content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # Sales Enablement One-Pager

  ## TODO — One-pager not viable: 00-overview.md is not verified

  `00-overview.md` must be `status: verified` before the sales one-pager can be generated.
  Run the `application-documentation` skill and fill in 00-overview.md, then retry.

  Sections that would appear here when 00-overview.md is available:
  - Elevator Pitch
  - Pain → Solution
  - Demo Script
  - Objection Handling
  ```

  Record in provenance: Skipped: `00-overview.md (todo|partial|missing|no status)`.

- If **`features.md`** is not verified: Pain → Solution, Demo Script (feature names), and
  Objection Handling cannot be grounded. Emit only the Elevator Pitch (if `00-overview.md` is
  verified) and mark the remaining sections as `## TODO`:

  ```markdown
  ## Pain → Solution

  ## TODO — Pain → Solution requires a verified features.md.

  ## Demo Script

  ## TODO — Demo Script requires a verified features.md.

  ## Objection Handling

  ## TODO — Objection Handling requires a verified features.md.
  ```

  If `00-overview.md` IS verified, continue generating the Elevator Pitch. Record
  `features.md (todo|partial|missing|no status)` in provenance Skipped.

**Optional docs (`users.md`, `user-flows.md`):**

- `users.md` not verified → populate Pain → Solution pain-point column from `00-overview.md`
  problem statement only (no fabricated pain points); mark "Audience Segment" context in
  Objection Handling as `## TODO`; continue generating all other sections.
- `user-flows.md` not verified → emit `## TODO` for the Demo Script section; continue generating
  all other sections from remaining verified docs.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes at least
   `00-overview.md`. If it does not: emit the `## TODO` skeleton under **Status handling** above,
   print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `00-overview.md`: app name, tagline, value proposition, core problem solved, and
     intended outcome.
   - From `features.md` (if verified): feature names, capability descriptions, and user benefits.
   - From `users.md` (if verified): audience segments, role names, and documented pain points.
   - From `user-flows.md` (if verified): the key demo flow — its name, steps, and the features
     exercised at each step.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/sales-enablement/` if it does not exist. Write the artifact
   to `docs/generated/sales-enablement/one-pager.md`.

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
