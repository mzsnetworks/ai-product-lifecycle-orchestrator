---
title: Generator — Executive Presentation Brief
status: verified
last-reviewed: 2026-07-02
---

# Generator: executive-presentation

Produces a **content brief** (slide-by-slide outline) for an executive presentation from the
knowledge base. Follows the canonical shape defined in
`references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow in
`SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust gate.

**This generator does not produce a rendered slide deck.** It emits a structured content brief
that a human presenter or slide-generation tool uses to build the final deck. Each slide entry
in the brief specifies a heading, 3–5 bullets, and a speaker note — all from verified docs —
but slide design and rendering are out of scope for a Markdown generator.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `00-overview.md` | App name, purpose, audience, and problem statement — anchors the deck | **required** |
| `architecture.md` | System components and data flow — feeds the "How it works" slide | optional |
| `features.md` | Feature inventory and user-facing capabilities — feeds the Traction/Features slide | optional |
| `roadmap.md` | Planned milestones and upcoming work — feeds the Roadmap slide | optional |

No other `docs/app-info/` documents are consumed by this generator.

---

**Emits** — Content brief (slide-by-slide outline for a presenter or deck-generation tool to
render). Output path: `docs/generated/executive-presentation/brief.md`.

The output is a Markdown brief, not a slide deck file. Each slide entry describes one slide:
heading, bullet content, and a speaker note. A renderer — human or tool — converts the brief
into the final presentation format (PowerPoint, Google Slides, PDF, etc.).

---

**Structure** — Ordered slide skeleton of the produced brief. Each slide names its source
document(s):

1. **Slide 1 — Title** — App name and one-sentence positioning statement.
   - Bullets (3): app name; tagline or positioning phrase; presenter / date placeholder.
   - Speaker note: Set context for the audience — who the app is built for and why this
     meeting is happening.
   - Source: `00-overview.md` required. If not verified: `## TODO — Title slide requires a
     verified 00-overview.md`.

2. **Slide 2 — Problem** — The gap or pain point the app addresses.
   - Bullets (3–5): statement of the problem; who experiences it; current workarounds or costs;
     why existing solutions fall short.
   - Speaker note: Frame the urgency. Quantify the problem if `00-overview.md` supplies a stat.
   - Source: `00-overview.md` required. If the problem statement is absent from
     `00-overview.md`: mark the affected bullets `## TODO — problem statement not found in
     00-overview.md`.

3. **Slide 3 — Solution / Overview** — What the app is and how it solves the problem.
   - Bullets (3–5): one-sentence solution statement; key differentiator or approach; primary
     audience; scope (what it does and does not do).
   - Speaker note: Connect the solution directly back to the problem stated on Slide 2.
   - Source: `00-overview.md` required.

4. **Slide 4 — How It Works** — Architecture or system walkthrough (optional slide).
   - Bullets (3–5): key components; data flow or processing steps; integration points.
   - Speaker note: Keep technical depth calibrated to the audience. For a non-technical exec
     audience, favour outcomes over implementation details.
   - Source: `architecture.md` optional. If absent or not verified:

     ```markdown
     ## TODO — Slide 4 (How It Works) requires a verified architecture.md
     ```

5. **Slide 5 — Traction / Features** — What the app can do today (optional slide).
   - Bullets (3–5): top user-facing features; concrete capability count or scope statement;
     any usage or adoption signals if present in `features.md`.
   - Speaker note: Lead with user benefit, not feature names. Quantify where `features.md`
     supplies numbers.
   - Source: `features.md` optional. If absent or not verified:

     ```markdown
     ## TODO — Slide 5 (Traction / Features) requires a verified features.md
     ```

6. **Slide 6 — Roadmap** — What is planned next (optional slide).
   - Bullets (3–5): next milestone; planned capabilities; timeline or horizon if present in
     `roadmap.md`.
   - Speaker note: Acknowledge any uncertainty in timing. Do not promise dates that are not in
     `roadmap.md`.
   - Source: `roadmap.md` optional. If absent or not verified:

     ```markdown
     ## TODO — Slide 6 (Roadmap) requires a verified roadmap.md
     ```

7. **Slide 7 — Ask / Next Steps** — What you are asking the audience to do.
   - Bullets (3–5): the specific ask (decision, resource, introduction, etc.); proposed next
     action; contact or follow-up path.
   - Speaker note: Be explicit. "We are asking for X by Y" is better than a vague invitation.
   - Source: This slide is intentionally not drawn from the knowledge base — it captures the
     presenter's ask, which is context-specific. Emit the bullets as fill-in placeholders:

     ```markdown
     - [Ask]: …
     - [Next action]: …
     - [Follow-up]: …
     ```

     Mark the entire slide `## TODO — Slide 7 bullets are presenter-specific; fill in before
     presenting` in the brief.

---

**Grounding** — Every factual claim in the brief traces to a Consumed document with
`status: verified`. This means:

- App name, purpose, audience, and problem statement → `00-overview.md` only.
- System components and data flow → `architecture.md` only (and only when verified).
- Feature names, capability counts, and user-facing capabilities → `features.md` only (and only
  when verified).
- Milestones, timelines, and upcoming work → `roadmap.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that slide's bullet list.
Speaker notes may include interpretive framing (e.g. "connect back to the problem") without a
source doc citation, because they are presenter guidance, not factual claims. All bullet-point
content must be grounded.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required doc (`00-overview.md`):**

- If **`00-overview.md`** is not verified (`todo` or `partial` or missing): the presentation
  brief is not viable. Slides 1–3 (title, problem, solution) have no grounded content to
  display. Do not attempt to generate content. Emit the `## TODO` skeleton below and stop:

  ```markdown
  # Executive Presentation Brief

  ## TODO — Brief not viable: 00-overview.md is not verified

  `00-overview.md` must be `status: verified` before this brief can be generated.
  Run the `application-documentation` skill and fill in 00-overview.md, then retry.

  Slides that would appear here when 00-overview.md is available:
  - Slide 1 — Title
  - Slide 2 — Problem
  - Slide 3 — Solution / Overview
  - Slide 4 — How It Works (if architecture.md verified)
  - Slide 5 — Traction / Features (if features.md verified)
  - Slide 6 — Roadmap (if roadmap.md verified)
  - Slide 7 — Ask / Next Steps
  ```

  Record in provenance: Skipped: `00-overview.md (todo|partial|missing|no status)`.

**Optional docs (`architecture.md`, `features.md`, `roadmap.md`):**

- `architecture.md` not verified → emit the Slide 4 `## TODO` block; continue generating all
  other slides from remaining verified docs.
- `features.md` not verified → emit the Slide 5 `## TODO` block; continue otherwise.
- `roadmap.md` not verified → emit the Slide 6 `## TODO` block; continue otherwise.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes
   `00-overview.md`. If it does not: emit the `## TODO` skeleton under **Status handling**
   above, print provenance, and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `00-overview.md`: app name, tagline, problem statement, solution framing, and primary
     audience.
   - From `architecture.md` (if verified): key system components, data flow or processing steps,
     and integration points.
   - From `features.md` (if verified): top user-facing features, capability count, and any
     adoption or usage signals.
   - From `roadmap.md` (if verified): next planned milestone, upcoming capabilities, and any
     timeline or horizon information.

3. **Draft the brief.** Follow the **Structure** section above in order. For each slide, populate:
   - **Heading** — the slide title exactly as listed in the Structure.
   - **Bullets** — 3–5 factual bullets drawn only from the extracted content above. Cite the
     source doc in a parenthetical on any bullet where the source is not obvious from context.
   - **Speaker note** — one or two sentences of presenter guidance. Speaker notes are not
     factual claims and do not require source citations; they may include framing, emphasis, or
     audience calibration notes.
   For missing facts, mark as `## TODO` per the **Grounding** and **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/executive-presentation/` if it does not exist. Write the
   brief to `docs/generated/executive-presentation/brief.md`.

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
