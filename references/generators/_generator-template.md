---
title: Generator Template — Required Shape
status: verified
last-reviewed: 2026-07-02
---

# Generator Template

This is a **meta-file** — it documents the required shape every generator must follow. It is not
itself a generator and produces no artifacts. Every other generator in this directory copies this shape.

---

## Purpose

Every file in `references/generators/` (except this one) describes how to produce one specific
artifact type. They are opened by the orchestrator in **Step 4** of the 5-step flow in `SKILL.md`
after candidate selection (`references/document-selection.md`) and trust-gating are complete.

Keeping generators in separate files means Claude reads only the file it needs (progressive
disclosure) and new artifact types can be added without touching `SKILL.md` or other generators.

---

## Required Shape

Each generator file must carry **all five headings below**, formatted exactly as shown
(bold heading word, em-dash, description on the same line). All generators verify this with:

```bash
grep -E "^\*\*(Consumes|Emits|Structure|Grounding|Status)" references/generators/<name>.md | wc -l
# expected: 5
```

---

### The Five Required Headings

**Consumes** — The `docs/app-info/` documents this generator reads, listed by role. Mark each as
`(required)` or `(optional)`. Required documents are gate conditions: if one is absent or not
`verified`, the generator cannot produce a viable artifact and must emit a `## TODO` skeleton
instead. Optional documents enrich the artifact but their absence does not block generation. Only
name files from the canonical fixed set:

> `00-overview.md`, `architecture.md`, `tech-stack.md`, `data-model.md`, `features.md`,
> `users.md`, `user-flows.md`, `ui-layout.md`, `business-rules.md`, `integrations.md`,
> `configuration.md`, `deployment.md`, `security.md`, `roadmap.md`, `changelog.md`,
> `faq-troubleshooting.md`, `glossary.md`

Note: by the time a generator runs, `references/document-selection.md` has already narrowed the
candidate set via MANIFEST and applied the trust gate. The **Consumes** list here states what the
generator *expects* from that trusted set — it is the generator's own contract, not a re-statement
of MANIFEST.

**Emits** — The artifact this generator produces. State: final Markdown document **or** content
brief (two generators — `infographic` and `executive-presentation` — emit briefs; all others emit
final documents). Also state the exact output path:
`docs/generated/<artifact-subfolder>/<filename>.md`.

**Structure** — The section skeleton of the produced artifact, in order. Each section should name
its source document(s) so the generator knows which verified doc backs which section. Sections
whose source doc may be absent should note that they become `## TODO` if the doc is not verified.

**Grounding** — The non-fabrication rule, stated for this generator. Every factual claim in the
artifact must trace to a document listed in **Consumes** with `status: verified`. If a fact is
needed but not available in any verified Consumed doc: write `## TODO — [fact needed] not found in
[doc name]` in the artifact body. Never infer, assume, or borrow from outside the knowledge base.

**Status handling** — What to do when a Consumed doc is `todo` or `partial`. For required docs:
halt viable generation; emit a `## TODO` skeleton (a structure-only artifact with no factual
claims) and explain which required doc is missing. For optional docs: skip them; mark the
dependent artifact sections `## TODO` with a note; continue generating from the remaining verified
docs. Always record skipped docs in the provenance report (Used / Skipped / Gaps fields).

---

## Skeleton to Copy

Paste this into a new generator file and fill in each `<placeholder>`:

```markdown
---
title: Generator — <artifact type>
status: verified
last-reviewed: <date>
---

# Generator: <artifact type>

**Consumes** — <list each doc with (required) or (optional) annotation>

**Emits** — <final Markdown | content brief>. Output path: `docs/generated/<artifact>/<file>.md`.

**Structure** — <ordered section list; note which doc backs each section>

**Grounding** — Every factual claim maps to a Consumed doc with `status: verified`. If a needed
fact is absent: write `## TODO — [fact] not found in [doc]`. Never invent application facts.

**Status handling** — <state what happens for each required doc when it is todo/partial; state
the fallback for optional docs; note that skipped docs appear in the provenance Skipped list>

---

## Generation Steps

1. Confirm the trusted set (verified docs from Step 3) covers the required Consumed docs above.
   If a required doc is missing or not verified → emit the `## TODO` skeleton; stop here.
2. Read each verified Consumed doc and extract the facts needed for each artifact section.
3. Draft the artifact following the **Structure** above. For each section, cite only facts from
   verified Consumed docs. Mark any missing fact as `## TODO`.
4. Run `references/quality-checklist.md`. Fix any failures before proceeding.
5. Write the artifact to the output path in **Emits**.
6. Print the provenance report:

   ```markdown
   **Provenance**
   - Used: <doc> (verified), …
   - Skipped: <doc> (todo|partial|missing|no status), …
   - Gaps: <N> `## TODO` block(s) — <brief note per gap>
   ```
```

---

## Relationship to Other Files

| File | Role relative to this template |
|------|-------------------------------|
| `SKILL.md` | Opens the generator in Step 4; defines routing table and 5-step flow |
| `references/document-selection.md` | Runs Steps 2–3 (MANIFEST candidate selection + trust gate) before the generator opens |
| `references/quality-checklist.md` | Run inside generator Step 4 above before emitting |
| `examples/` | End-to-end worked example showing the template applied to a real knowledge base |
