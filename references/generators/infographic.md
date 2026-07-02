---
title: Generator — Infographic Brief
status: verified
last-reviewed: 2026-07-02
---

# Generator: infographic

Produces a **content brief** for a visual infographic from the knowledge base. Follows the
canonical shape defined in `references/generators/_generator-template.md`. Opens in **Step 4** of
the 5-step flow in `SKILL.md`, after `references/document-selection.md` has run MANIFEST selection
and the trust gate.

**This generator does not produce a rendered image.** It emits a structured content brief that
a human designer or image-generation tool uses to create the final visual. The brief specifies
every panel's headline, fact, source citation, and visual suggestion — but rendering is out of
scope for a Markdown generator.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `user-flows.md` | Key task flows and user journeys — primary source for panel facts | **required** |
| `features.md` | Feature inventory and user-facing capabilities — supplies panel data points | **required** |
| `architecture.md` | System components and data flow — enriches "How it works" panels | optional |
| `ui-layout.md` | Screen/panel layout and navigation — can inform visual suggestions | optional |

No other `docs/app-info/` documents are consumed by this generator.

---

**Emits** — Content brief (structured spec for a designer or image-generation tool to render).
Output path: `docs/generated/infographic/brief.md`.

The output is a Markdown brief, not a rendered image. Each panel in the brief includes a
headline, a single data point or fact (with its verified source doc cited), and a visual
suggestion describing layout, icon, or chart type. A renderer — human or tool — converts the
brief into the final visual.

---

**Structure** — Ordered section skeleton of the produced brief. Each section names its source
document(s):

1. **Brief Header** — Title of the infographic and a one-line thesis summarising the story it
   tells. (Source: `00-overview.md` if available; otherwise derived from `features.md` app
   description. If neither is verified: `## TODO — title/thesis requires a verified source doc`.)

2. **Panel 1 — [What it is]** — Headline introducing the app or concept. Fact: the app's core
   purpose in one sentence. Visual suggestion: hero graphic or icon set. (Source: `features.md`
   required; optionally enriched by `ui-layout.md` for a representative screenshot description.)

3. **Panel 2 — [Who it helps / Key flows]** — Headline naming the primary users or use case.
   Fact: the most important user flow or the number of steps to complete the primary task.
   Visual suggestion: numbered flow diagram or step-count badge. (Source: `user-flows.md`
   required.)

4. **Panel 3 — [What you can do]** — Headline naming the top capabilities. Fact: a concrete
   capability count or a short list of the 3–5 most user-visible features. Visual suggestion:
   icon grid or feature cards. (Source: `features.md` required.)

5. **Panel 4 — [How it works] (optional)** — Headline describing the system or data flow.
   Fact: key architectural components and how they connect. Visual suggestion: layered diagram
   or flowchart. (Source: `architecture.md` optional. If absent or not verified:
   `## TODO — Panel 4 requires a verified architecture.md`.)

6. **Footer Stat** — A single striking data point or metric that anchors the visual (e.g.
   "3 steps to complete X", "5 core modules"). (Source: `user-flows.md` or `features.md`;
   whichever yields the most concrete number. If neither supplies a concrete stat:
   `## TODO — footer stat not found in user-flows.md or features.md`.)

Panels 3–5 may be replaced or reordered if the verified docs suggest a stronger narrative.
The brief must contain 3–5 panels total. Panel 4 is produced only if `architecture.md` is
verified.

---

**Grounding** — Every factual claim in the brief traces to a Consumed document with
`status: verified`. This means:

- App purpose and core concept → `features.md` only.
- User flows, step counts, primary tasks → `user-flows.md` only.
- Feature names and capability counts → `features.md` only.
- System components and data flow → `architecture.md` only (and only when verified).
- UI element names for visual suggestions → `ui-layout.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that panel's fact line.
Never infer, estimate, or borrow from outside the knowledge base. Visual suggestions are
descriptive guidance, not facts, and may be generic (e.g. "icon grid") without a source doc;
only the headline and fact fields require grounding.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`user-flows.md`, `features.md`):**

- If **either `user-flows.md` or `features.md`** is not verified (`todo` or `partial` or
  missing): the infographic brief is not viable. Panels 2–3 (and the footer stat) have no
  grounded facts to display. Do not attempt to generate content. Emit the `## TODO` skeleton
  below and stop:

  ```markdown
  # Infographic Brief

  ## TODO — Brief not viable: required source doc(s) not verified

  The following required documents must be `status: verified` before this brief can be generated:

  - `user-flows.md` — [verified | TODO: not verified]
  - `features.md` — [verified | TODO: not verified]

  Run the `application-documentation` skill and fill in the missing docs, then retry.

  Panels that would appear here when required docs are available:
  - Panel 1 — What it is
  - Panel 2 — Who it helps / Key flows
  - Panel 3 — What you can do
  - Panel 4 — How it works (if architecture.md verified)
  - Footer Stat
  ```

  Record in provenance: Skipped: `user-flows.md (todo|partial|missing|no status)` and/or
  `features.md (todo|partial|missing|no status)` as applicable.

**Optional docs (`architecture.md`, `ui-layout.md`):**

- `architecture.md` not verified → omit Panel 4; mark it
  `## TODO — Panel 4 (How it works) requires a verified architecture.md`; continue generating
  all other panels from remaining verified docs.
- `ui-layout.md` not verified → omit UI element names from visual suggestions; use generic
  descriptions (e.g. "main screen" instead of a named panel); continue otherwise. Do not emit
  a `## TODO` for this — generic visual suggestions are sufficient.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes both
   `user-flows.md` and `features.md`. If either is absent or not verified: emit the `## TODO`
   skeleton under **Status handling** above, print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `features.md`: app core purpose, top 3–5 user-visible features, capability count.
   - From `user-flows.md`: primary user flow name, numbered steps, step count or other concrete
     stat suitable for the footer.
   - From `architecture.md` (if verified): key system components and how they connect.
   - From `ui-layout.md` (if verified): named screens or panels that can inform visual suggestions.

3. **Draft the brief.** Follow the **Structure** section above in order. For each panel, populate:
   - **Headline** — a short, punchy label for the panel (5–8 words).
   - **Fact** — the single grounded data point, with source doc cited in parentheses.
   - **Visual suggestion** — a brief description of the visual treatment (chart type, icon count,
     layout style). Generic descriptions are allowed here; only the Fact must be grounded.
   For missing facts, mark as `## TODO` per the **Grounding** and **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/infographic/` if it does not exist. Write the brief to
   `docs/generated/infographic/brief.md`.

6. **Provenance.** Print the provenance block immediately after the brief:

   ```markdown
   **Provenance**
   - Used: <doc> (verified), …
   - Skipped: <doc> (todo|partial|missing|no status), …
   - Gaps: <N> `## TODO` block(s) — <brief note per gap>
   ```

   Every verified Consumed doc actually read appears in **Used**. Every candidate dropped by the
   trust gate or found missing appears in **Skipped**. Every `## TODO` left in the brief is
   counted and explained in **Gaps**.
