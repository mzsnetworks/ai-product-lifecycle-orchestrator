---
title: Pre-Emit Quality Checklist
status: verified
last-reviewed: 2026-07-02
---

# Pre-Emit Quality Checklist

Run this checklist before writing any artifact to `docs/generated/`. Every item must pass. A
generator should not emit output until all items are checked. This is the shared quality gate
referenced in `SKILL.md` Step 4 and in each generator's final step.

---

## Checklist

Before writing any artifact to `docs/generated/`, confirm:

- [ ] **Non-fabrication** — Every factual claim in the artifact traces to a `verified` doc in
      `docs/app-info/`. No claim has been invented, inferred, or borrowed from outside the
      knowledge base.

- [ ] **Status gate** — No `todo` or `partial` doc content was quoted as established fact.
      Documents dropped by the trust gate (Step 3) contributed nothing to the artifact's
      assertive claims.

- [ ] **Gap surfacing** — Every fact the artifact needed but the knowledge base lacked is
      marked as a visible `## TODO` in the artifact body, with a note explaining which doc or
      field is missing. Nothing was silently omitted or silently invented.

- [ ] **Markdown output** — The artifact is valid Markdown. Tables are used where they aid
      comparison or navigation. Mermaid diagrams are used where they communicate structure or
      flow better than prose.

- [ ] **WHY, not just WHAT** — Where the artifact describes a behavior, rule, or decision, it
      explains the reason or rationale, not just the surface fact. Generic "what" statements
      without context have been revised or flagged.

- [ ] **Glossary consistency doc** — A verified `glossary.md` may be appended as a consistency
      appendix; if it is `todo` or absent, omit it silently — no Skipped entry, since it is a
      consistency enhancement, not a content source.

- [ ] **Provenance report ready** — A provenance block using the canonical format below is
      prepared and will be printed immediately after the artifact:

      ```markdown
      **Provenance**
      - Used: <file> (verified), …
      - Skipped: <file> (todo|partial|missing|no status), …
      - Gaps: <N> `## TODO` block(s) — <brief note per gap>
      ```

      Every document read during generation appears in **Used**. Every candidate dropped by
      the trust gate or missing on disk appears in **Skipped**. Every `## TODO` left in the
      artifact is counted and explained in **Gaps**.

- [ ] **Output path** — The artifact will be written under `docs/generated/<artifact>/`
      (the exact subfolder specified by the generator). The directory exists or has been
      created before writing.

---

## Constraint-to-Checklist Coverage Map

The table below maps each global constraint (from `SKILL.md` and `CLAUDE.md`) to the checklist
item that enforces it. If you add a new global constraint, add a row here and a matching
checklist item above.

| Global Constraint | Enforced by Checklist Item |
|-------------------|---------------------------|
| Never invent application facts | Non-fabrication |
| `todo`/`partial` docs must not be quoted as fact | Status gate |
| Missing facts become `## TODO`, not invented content | Gap surfacing |
| Markdown only; tables/Mermaid where they help | Markdown output |
| Explain WHY, not just WHAT | WHY, not just WHAT |
| Provenance report (Used / Skipped / Gaps) must be emitted | Provenance report ready |
| Output written to `docs/generated/<artifact>/` | Output path |

---

## When a Check Fails

| Failure | Action |
|---------|--------|
| A claim has no source in `docs/app-info/` | Remove the claim or convert it to a `## TODO` |
| A `todo`/`partial` doc was read and quoted | Remove the citation; add a `## TODO` noting the gap |
| A needed fact is absent from the KB | Add a `## TODO` in the artifact; do not fill it in |
| Output is not Markdown | Convert before emitting |
| Rationale is missing for a key statement | Add a brief "why" sentence or clause |
| Provenance block is incomplete | Complete the Used/Skipped/Gaps lists before emitting |
| Output directory does not exist | Create it; then write the artifact |

Do not emit a partial or failing artifact. Surface the issue to the user first.
