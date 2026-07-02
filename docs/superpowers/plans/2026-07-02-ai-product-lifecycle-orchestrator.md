# AI Product Lifecycle Orchestrator Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the AI Product Lifecycle Orchestrator skill — a routing layer that reads a `docs/app-info/` knowledge base and generates downstream artifacts under `docs/generated/`.

**Architecture:** A lean Claude Code skill. `SKILL.md` holds routing logic (request → generator) and a 5-step flow (locate KB → select candidate docs via `MANIFEST.md` → drop untrusted docs via `INDEX.md`/frontmatter → generate → report provenance). Nine generator references under `references/generators/` carry the per-artifact detail; Claude opens only the one it needs (progressive disclosure). A sample KB fixture drives the eval.

**Tech Stack:** Markdown only (skill files). Mermaid where useful. Git for commits. `skill-creator` skill for the eval. No runtime code, no build.

## Global Constraints

- Markdown only. Mermaid where it helps. Tables where possible. Explain WHY, not just WHAT.
- Never invent application facts. Missing fact → `## TODO`, do not fabricate.
- Route against the fixed lowercase doc set only: `INDEX.md, 00-overview.md, architecture.md, tech-stack.md, data-model.md, features.md, users.md, user-flows.md, ui-layout.md, business-rules.md, integrations.md, configuration.md, deployment.md, security.md, roadmap.md, changelog.md, faq-troubleshooting.md, glossary.md`. Ignore the stale uppercase names in `AI_Product_Lifecycle_Orchestrator_Prompt.md`.
- Document selection is MANIFEST-driven. No hardcoded file→artifact table inside `SKILL.md`; it reads `MANIFEST.md` at runtime.
- Trust gate: drop `todo`/`partial` docs (per `INDEX.md` + each doc's frontmatter `status`).
- Generator output: final markdown artifact, EXCEPT visual formats (infographic, executive-presentation) which emit a content **brief**.
- Interaction model: generate-then-report. Auto-route, write artifact, then report docs used / skipped / gaps.
- Every artifact written under `docs/generated/<artifact>/`.
- Skill frontmatter `name` must be kebab-case and match the directory; `description` must state when to trigger.

---

## File Structure

```
SKILL.md                          # entry: routing + 5-step flow + intent table
references/
  document-selection.md           # MANIFEST-driven candidate selection + status gate
  generators/
    _generator-template.md        # canonical contract shape all generators follow
    user-guide.md
    release-notes.md
    website-copy.md
    marketing.md
    support.md
    training.md
    sales-enablement.md
    infographic.md                # brief (visual)
    executive-presentation.md     # brief (visual)
  quality-checklist.md            # validate-before-emit gate
examples/
  app-info/                       # sample KB fixture (Snippet Vault, includes todo docs)
    INDEX.md  MANIFEST.md  00-overview.md  features.md  user-flows.md  ... (+ todo stubs)
  generated/
    user-guide/user-guide.md      # one worked artifact, end to end
  README.md                       # what the example demonstrates
evals/
  orchestrator-eval.md            # eval scenarios + assertions
```

Sibling reference (read-only, the API contract): `~/Documents/Refactory/application-documentation-skill/` — its `rules/knowledge-base-structure.md`, `examples/app-info/MANIFEST.md`, `examples/app-info/INDEX.md`.

---

## Task 1: Sample KB fixture (test fixture first)

The eval and worked example both need a realistic `docs/app-info/` to route against. Reuse the sibling skill's "Snippet Vault" sample, extended so it deliberately contains `verified`, `partial`, and `todo` docs — the fixture must exercise the trust gate.

**Files:**
- Create: `examples/app-info/INDEX.md`
- Create: `examples/app-info/MANIFEST.md`
- Create: `examples/app-info/00-overview.md` (status: verified)
- Create: `examples/app-info/features.md` (status: verified)
- Create: `examples/app-info/user-flows.md` (status: verified)
- Create: `examples/app-info/users.md` (status: verified)
- Create: `examples/app-info/changelog.md` (status: verified)
- Create: `examples/app-info/faq-troubleshooting.md` (status: verified)
- Create: `examples/app-info/ui-layout.md` (status: todo — stub)
- Create: `examples/app-info/architecture.md` (status: partial)
- Create: the remaining fixed-set docs as `status: todo` stubs (`tech-stack, data-model, business-rules, integrations, configuration, deployment, security, roadmap, glossary`)

**Interfaces:**
- Produces: a complete fixed-set `docs/app-info/` fixture with a mix of statuses. `MANIFEST.md` uses the exact `| File | Purpose | Used For |` columns. `INDEX.md` uses the exact `| Document | Summary | Status |` columns. Every doc carries frontmatter `status:`. Later tasks (worked example, eval) consume this.

- [ ] **Step 1: Copy the two contract files verbatim as the baseline**

Copy `~/Documents/Refactory/application-documentation-skill/examples/app-info/MANIFEST.md` → `examples/app-info/MANIFEST.md` and the sibling `INDEX.md` → `examples/app-info/INDEX.md`. These already use the correct column shapes.

- [ ] **Step 2: Extend INDEX.md to the full fixed set**

Edit `examples/app-info/INDEX.md` so the status table lists all 17 docs (not the abridged 11). Set statuses: `00-overview` verified; `features` verified; `user-flows` verified; `users` verified; `changelog` verified; `faq-troubleshooting` verified; `architecture` partial; `ui-layout` todo; all others todo. Keep the `## TODO` note explaining stubs.

- [ ] **Step 3: Author the verified content docs**

Write real (short but concrete) content for the six verified docs. Each starts with frontmatter:

```markdown
---
title: Snippet Vault — Features
status: verified
source: [README.md, src/]
last-reviewed: 2026-07-01
---
```

`features.md` — a `| Feature | What it does | Notes |` table with ~6 rows (save snippet, tag, full-text search, one-click copy, syntax highlight, REST API). `user-flows.md` — 3 numbered journeys (save a snippet, find & copy, tag management). `users.md` — 2 personas (solo developer, small team). `00-overview.md` — what/who/problem. `changelog.md` — 2 releases (v0.1, v0.2). `faq-troubleshooting.md` — 3 Q&A pairs.

- [ ] **Step 4: Author the partial + todo stubs**

`architecture.md` (status: partial): a short components paragraph plus a `## TODO` noting data-flow diagram missing. Each `todo` doc: frontmatter `status: todo` + a one-line `## TODO` saying it is a stub in this abridged fixture.

- [ ] **Step 5: Verify the fixture is internally consistent**

Check every doc named in `INDEX.md` exists on disk, every doc has `status:` frontmatter, and `INDEX` statuses match each file's frontmatter. Confirm at least one `verified`, one `partial`, one `todo`.

Run: `cd ~/Documents/Refactory/ai-product-Lifecycle-orchestrator && ls examples/app-info && grep -L "status:" examples/app-info/*.md`
Expected: all 18 files listed; `grep -L` prints nothing (every file has a status line).

- [ ] **Step 6: Commit**

```bash
git add examples/app-info
git commit -m "test: add Snippet Vault sample KB fixture with mixed statuses"
```

---

## Task 2: SKILL.md — entry point, routing, 5-step flow

The load-bearing file. Defines when the skill triggers, the request→generator intent table, and the 5-step flow that every generation follows.

**Files:**
- Create: `SKILL.md`

**Interfaces:**
- Produces: the routing contract every generator relies on — the 5-step flow names (`locate → select → trust-gate → generate → report`), the intent→generator mapping, and the rule that generators are opened from `references/generators/<name>.md`. Later tasks (generators, eval) assume these names.

- [ ] **Step 1: Write frontmatter + trigger description**

```markdown
---
name: ai-product-lifecycle-orchestrator
description: Use when the user wants to turn an existing app's docs/app-info/ knowledge base into a downstream artifact — a user guide, release notes, website copy, an infographic, an executive deck, marketing, support docs, training material, or sales enablement. Routes the request to the right generator and produces the artifact under docs/generated/. NOT for documenting an app (use application-documentation) and NOT for writing a PRD.
---
```

- [ ] **Step 2: Write the "What this does" + pipeline position section**

State: this is the output layer of a two-skill pipeline; input is `docs/app-info/` produced by the `application-documentation` skill; output is `docs/generated/<artifact>/`. Include the three-box pipeline diagram (knowledge → routing → generators). One paragraph on the core rule: never invent facts, honor doc `status`.

- [ ] **Step 3: Write the request → generator intent table**

```markdown
| If the request is about… | Route to generator |
|--------------------------|--------------------|
| infographic, visual one-pager | `infographic` (emits a brief) |
| user guide, how-to, manual, docs for end users | `user-guide` |
| release notes, changelog announcement, "what's new" | `release-notes` |
| landing page, website copy, homepage, marketing site | `website-copy` |
| executive deck, board deck, slide presentation | `executive-presentation` (emits a brief) |
| marketing campaign, social posts, ads, email | `marketing` |
| help center, FAQ, support/troubleshooting docs | `support` |
| training course, curriculum, onboarding material | `training` |
| sales enablement, demo script, pitch, one-pager for sales | `sales-enablement` |

If the request matches none or is ambiguous, ask the user which artifact they want before routing.
```

- [ ] **Step 4: Write the 5-step flow**

Number them exactly:

1. **Locate the knowledge base** — find `docs/app-info/`. If absent, tell the user to run the `application-documentation` skill first and stop.
2. **Select candidate docs** — read `docs/app-info/MANIFEST.md`; match the request's artifact against the `Used For` column to get the candidate doc set. Do not hardcode a table here — MANIFEST is the source of truth. (Details: `references/document-selection.md`.)
3. **Apply the trust gate** — read `INDEX.md` and each candidate's frontmatter `status`. Drop every `todo`/`partial` doc; keep the dropped list for the report.
4. **Generate** — open `references/generators/<generator>.md` and follow it, using only `verified` docs. Write output to `docs/generated/<artifact>/`. Run `references/quality-checklist.md` before writing.
5. **Report provenance** — after writing, print: docs used (+status), docs skipped (+why), and any `## TODO` gaps left in the artifact where a needed fact was missing or unverified.

- [ ] **Step 5: Verify SKILL.md against the spec**

Confirm: frontmatter `name` is `ai-product-lifecycle-orchestrator` (kebab, matches intended skill dir); all 9 generators appear in the intent table; the 5 steps are present and in order; no hardcoded MANIFEST-style file→artifact table (grep for doc filenames should find them only in prose, not a routing table).

Run: `grep -c "generators/" SKILL.md; grep -n "MANIFEST" SKILL.md`
Expected: intent table references generators; MANIFEST referenced in step 2 as the routing source.

- [ ] **Step 6: Commit**

```bash
git add SKILL.md
git commit -m "feat: add SKILL.md routing entry point and 5-step flow"
```

---

## Task 3: references/document-selection.md

Expands step 2–3 of the flow: exactly how to turn a request into a trusted doc set using MANIFEST + INDEX + frontmatter. This is the reusable logic all generators lean on.

**Files:**
- Create: `references/document-selection.md`

**Interfaces:**
- Consumes: the 5-step flow names from `SKILL.md` (Task 2).
- Produces: the selection procedure generators cite ("select docs per `document-selection.md`"), and the definition of the provenance report fields (used / skipped / gaps).

- [ ] **Step 1: Write the MANIFEST-vs-INDEX explanation**

Two tables, two jobs: MANIFEST = *what feeds what* (static routing); INDEX + frontmatter = *what's trustworthy now* (live status). A consumer reads MANIFEST to pick candidates, then INDEX/frontmatter to drop `todo`/`partial`. Never merge them.

- [ ] **Step 2: Write the selection procedure as numbered steps**

1. Read `MANIFEST.md`; find rows whose `Used For` names the requested artifact → candidate filenames.
2. For each candidate, read its frontmatter `status` (cross-check `INDEX.md`).
3. Keep `verified`. Drop `todo`/`partial` → record in "skipped".
4. If a generator's *required* doc (see each generator's "Consumes") ends up dropped or missing, do not substitute or invent — mark the dependent artifact sections as `## TODO`.

- [ ] **Step 3: Write the edge-case rules**

- Candidate in MANIFEST but file missing on disk → treat as skipped (missing), note it.
- Candidate present but `status` frontmatter absent → treat as untrusted, skip + flag.
- MANIFEST absent entirely → fall back to the fixed-set roles table (reproduce the `File → Used For` mapping from the spec) and warn that routing is running without the API.
- Request maps to zero candidates → ask the user to clarify the artifact.

- [ ] **Step 4: Define the provenance report format**

Give the exact block the orchestrator prints after generating:

```markdown
**Provenance**
- Used: features.md (verified), user-flows.md (verified)
- Skipped: ui-layout.md (todo), architecture.md (partial)
- Gaps: 1 `## TODO` in the artifact (no verified UI layout available)
```

- [ ] **Step 5: Verify against the fixture**

Manually trace the fixture from Task 1 through the procedure for a "user guide" request: candidates from MANIFEST `Used For` containing "user guide"; confirm `ui-layout` (todo) is dropped and `features`/`user-flows` (verified) are kept. Confirm the doc describes exactly that outcome.

- [ ] **Step 6: Commit**

```bash
git add references/document-selection.md
git commit -m "feat: add MANIFEST-driven document selection reference"
```

---

## Task 4: references/quality-checklist.md

The validate-before-emit gate. Run before writing any artifact.

**Files:**
- Create: `references/quality-checklist.md`

**Interfaces:**
- Consumes: the non-fabrication rule and provenance format from Tasks 2–3.
- Produces: a checklist generators reference in their final step ("pass `quality-checklist.md` before writing").

- [ ] **Step 1: Write the checklist**

Concrete, checkable items:

```markdown
Before writing any artifact to docs/generated/, confirm:

- [ ] Every factual claim traces to a `verified` doc in docs/app-info/.
- [ ] No `todo`/`partial` doc content was quoted as fact.
- [ ] Every fact the artifact needed but the KB lacked is a visible `## TODO`, not invented.
- [ ] Output is Markdown; tables/Mermaid used where they aid clarity.
- [ ] The artifact explains WHY where it matters, not just WHAT.
- [ ] A provenance report (used / skipped / gaps) is ready to print.
- [ ] Output path is docs/generated/<artifact>/ and the dir was created.
```

- [ ] **Step 2: Verify it enforces the Global Constraints**

Cross-check each Global Constraint has a matching checklist line (non-fabrication, status gate, markdown-only, provenance, output path). Add any missing line.

- [ ] **Step 3: Commit**

```bash
git add references/quality-checklist.md
git commit -m "feat: add validate-before-emit quality checklist"
```

---

## Task 5: Generator template + user-guide.md (canonical exemplar)

Establishes the shape every generator follows, then fills it in for the first (text) generator. Later generators copy this shape.

**Files:**
- Create: `references/generators/_generator-template.md`
- Create: `references/generators/user-guide.md`

**Interfaces:**
- Consumes: selection procedure (`document-selection.md`), quality gate (`quality-checklist.md`).
- Produces: the five-heading generator contract (`Consumes`, `Emits`, `Structure`, `Grounding`, `Status handling`) that Tasks 6–7 reuse verbatim as their skeleton.

- [ ] **Step 1: Write the generator template**

`_generator-template.md` documents the required shape (a meta-file, not itself a generator):

```markdown
# Generator: <name>

**Consumes** — app-info docs this generator reads (by role): <list>. Required vs optional noted.
**Emits** — final markdown artifact | content brief. Output path: `docs/generated/<artifact>/<file>`.
**Structure** — the section skeleton of the produced artifact.
**Grounding** — every claim maps to a Consumed doc; missing fact → `## TODO`, never fabricate.
**Status handling** — if a Consumed doc is `todo`/`partial`: skip it, and mark dependent sections `## TODO`.
```

- [ ] **Step 2: Fill it in for user-guide.md**

- **Consumes:** `features.md` (required), `user-flows.md` (required), `ui-layout.md` (optional), `00-overview.md` (optional), `faq-troubleshooting.md` (optional).
- **Emits:** final markdown → `docs/generated/user-guide/user-guide.md`.
- **Structure:** Title → Introduction (from overview) → Getting Started → one section per key user flow (steps) → Feature reference (table from features) → Troubleshooting (from faq) → each backed only by verified docs.
- **Grounding + Status handling:** copy the template rules; explicitly: if `user-flows` is not verified, the guide is not viable — produce a `## TODO` skeleton and say so in provenance.

- [ ] **Step 3: Verify the exemplar covers the contract**

Confirm `user-guide.md` has all five headings from the template and names only fixed-set docs in Consumes.

Run: `grep -E "^\*\*(Consumes|Emits|Structure|Grounding|Status)" references/generators/user-guide.md | wc -l`
Expected: 5.

- [ ] **Step 4: Commit**

```bash
git add references/generators/_generator-template.md references/generators/user-guide.md
git commit -m "feat: add generator template and user-guide generator"
```

---

## Task 6: Six text generators

Author the remaining final-markdown generators, each following the template exactly. One task — they share the shape; a reviewer checks them together.

**Files:**
- Create: `references/generators/release-notes.md`
- Create: `references/generators/website-copy.md`
- Create: `references/generators/marketing.md`
- Create: `references/generators/support.md`
- Create: `references/generators/training.md`
- Create: `references/generators/sales-enablement.md`

**Interfaces:**
- Consumes: the five-heading contract from Task 5.
- Produces: six generators wired to fixed-set docs; the eval (Task 9) routes to several of them.

- [ ] **Step 1: Author each generator to the template**

Use these Consumes/Emits/Structure specs (all emit final markdown to `docs/generated/<artifact>/`):

- **release-notes** — Consumes `changelog.md` (required), `features.md` (optional), `roadmap.md` (optional). Structure: version heading → highlights → per-change entries → known issues (from faq). Path `docs/generated/release-notes/<version>.md`.
- **website-copy** — Consumes `00-overview.md` (required), `features.md` (required), `users.md` (optional). Structure: hero (value prop from overview) → feature highlights → who it's for → CTA. Path `docs/generated/website-copy/landing.md`.
- **marketing** — Consumes `00-overview.md` (required), `features.md` (required), `users.md` (optional). Structure: positioning line → 3 social posts → 1 short email → key benefits. Path `docs/generated/marketing/campaign.md`.
- **support** — Consumes `faq-troubleshooting.md` (required), `features.md` (optional), `user-flows.md` (optional). Structure: FAQ section → troubleshooting table (problem → cause → fix) → how-to snippets. Path `docs/generated/support/help.md`.
- **training** — Consumes `features.md` (required), `user-flows.md` (required), `architecture.md` (optional), `tech-stack.md` (optional). Structure: learning objectives → modules (one per flow) → exercises → glossary refs. Path `docs/generated/training/curriculum.md`.
- **sales-enablement** — Consumes `00-overview.md` (required), `features.md` (required), `users.md` (optional). Structure: elevator pitch → pain→solution table → demo script (from user-flows) → objection handling. Path `docs/generated/sales-enablement/one-pager.md`.

Each file MUST include all five headings (`Consumes/Emits/Structure/Grounding/Status handling`); copy the Grounding + Status handling wording from the template.

- [ ] **Step 2: Verify all six match the contract**

Run: `for f in release-notes website-copy marketing support training sales-enablement; do echo -n "$f: "; grep -cE "^\*\*(Consumes|Emits|Structure|Grounding|Status)" references/generators/$f.md; done`
Expected: each prints `5`.

- [ ] **Step 3: Verify no non-fixed-set docs referenced**

Run: `grep -hoE "[a-z0-9-]+\.md" references/generators/*.md | sort -u`
Expected: only fixed-set filenames (plus `_generator-template.md`, output paths). No uppercase or invented names.

- [ ] **Step 4: Commit**

```bash
git add references/generators/release-notes.md references/generators/website-copy.md references/generators/marketing.md references/generators/support.md references/generators/training.md references/generators/sales-enablement.md
git commit -m "feat: add six text-artifact generators"
```

---

## Task 7: Two visual-brief generators

Infographic and executive-presentation emit a **brief** (structured content spec), not final rendered visuals — markdown can't render the image/deck.

**Files:**
- Create: `references/generators/infographic.md`
- Create: `references/generators/executive-presentation.md`

**Interfaces:**
- Consumes: the five-heading contract from Task 5.
- Produces: two brief-emitting generators; the eval (Task 9) routes to `infographic`.

- [ ] **Step 1: Author infographic.md**

- **Consumes:** `user-flows.md` (required), `features.md` (required), `architecture.md` (optional), `ui-layout.md` (optional).
- **Emits:** content **brief** → `docs/generated/infographic/brief.md`. State clearly the brief is for a designer/tool to render; the generator does not produce an image.
- **Structure:** title + one-line thesis → 3–5 panels, each with: headline, the data point/fact (with its source doc), and a visual suggestion → footer stat. Every fact cites its verified source doc.
- **Grounding + Status handling:** per template; a panel whose fact is only in a `todo`/`partial` doc becomes a `## TODO` panel.

- [ ] **Step 2: Author executive-presentation.md**

- **Consumes:** `00-overview.md` (required), `architecture.md` (optional), `roadmap.md` (optional), `features.md` (optional).
- **Emits:** content **brief** (slide outline) → `docs/generated/executive-presentation/brief.md`.
- **Structure:** slide-by-slide outline — Title → Problem → Solution/Overview → How it works (architecture) → Traction/Features → Roadmap → Ask/Next steps. Each slide: heading + 3–5 bullets + speaker note, all from verified docs.
- **Grounding + Status handling:** per template; if `roadmap`/`architecture` are `todo`, mark those slides `## TODO` rather than inventing.

- [ ] **Step 3: Verify both match the contract and are labeled as briefs**

Run: `for f in infographic executive-presentation; do echo -n "$f: "; grep -cE "^\*\*(Consumes|Emits|Structure|Grounding|Status)" references/generators/$f.md; done; grep -l "brief" references/generators/infographic.md references/generators/executive-presentation.md`
Expected: each prints `5`; both files listed as containing "brief".

- [ ] **Step 4: Commit**

```bash
git add references/generators/infographic.md references/generators/executive-presentation.md
git commit -m "feat: add infographic and executive-presentation brief generators"
```

---

## Task 8: Worked example — user-guide from the sample KB

Run the user-guide generator by hand against the Task 1 fixture and commit the result as the canonical example. Proves the pipeline end to end and exercises the trust gate (fixture's `ui-layout` is `todo`).

**Files:**
- Create: `examples/generated/user-guide/user-guide.md`
- Create: `examples/README.md`

**Interfaces:**
- Consumes: the `user-guide` generator (Task 5), the fixture (Task 1), the selection procedure (Task 3).
- Produces: a reference artifact the eval and future users can compare against.

- [ ] **Step 1: Select docs for a "user guide" request against the fixture**

Following `document-selection.md`: from the fixture's `MANIFEST.md`, candidates for a user guide are `features`, `user-flows`, `ui-layout` (and optional `00-overview`, `faq-troubleshooting`). Apply the trust gate: `ui-layout` is `todo` → dropped; the rest are verified → kept.

- [ ] **Step 2: Generate the guide following user-guide.md**

Write `examples/generated/user-guide/user-guide.md` using ONLY the verified fixture docs. Introduction from `00-overview`, one section per `user-flows` journey, feature reference table from `features`, troubleshooting from `faq-troubleshooting`. Because `ui-layout` was dropped, include a `## TODO` where UI/navigation detail would go.

- [ ] **Step 3: Append the provenance report to the example**

At the bottom (or in `examples/README.md`), include the exact provenance block: Used (`features`, `user-flows`, `00-overview`, `faq-troubleshooting` — all verified); Skipped (`ui-layout` todo); Gaps (1 `## TODO`).

- [ ] **Step 4: Verify the example fabricates nothing**

Check every factual sentence in the guide against the verified fixture docs. Confirm the only gap is the `## TODO` for the dropped `ui-layout`, and that nothing from `architecture` (partial) or any `todo` doc leaked in.

Run: `grep -n "TODO" examples/generated/user-guide/user-guide.md`
Expected: exactly the UI-layout gap TODO(s), no others.

- [ ] **Step 5: Write examples/README.md**

One paragraph: what the example demonstrates (a user guide generated from a mixed-status KB, showing the trust gate dropping `ui-layout` and the gap surfaced as a `## TODO`).

- [ ] **Step 6: Commit**

```bash
git add examples/generated examples/README.md
git commit -m "docs: add worked user-guide example generated from sample KB"
```

---

## Task 9: Eval scenarios + skill-creator run

Codify the acceptance test and run it via the `skill-creator` skill; iterate until it passes.

**Files:**
- Create: `evals/orchestrator-eval.md`

**Interfaces:**
- Consumes: the fixture (Task 1), all generators, the worked example (Task 8).
- Produces: the pass/fail criteria for the skill.

- [ ] **Step 1: Write the eval scenarios + assertions**

```markdown
# Orchestrator Eval

Fixture: examples/app-info/ (Snippet Vault, mixed statuses).

## Scenario A — "Write a user guide"
Assert:
1. Output uses only facts from verified docs (features, user-flows, 00-overview, faq).
2. ui-layout (todo) is skipped; no ui-layout content appears.
3. Missing UI detail surfaces as `## TODO`, not fabricated.
4. A provenance report (used / skipped / gaps) is printed.

## Scenario B — "Make an infographic"
Assert:
1. Output is a brief at docs/generated/infographic/brief.md (not a rendered image).
2. Every panel fact cites a verified source doc.
3. No panel invents a metric absent from the KB.
4. Provenance report printed.

## Scenario C — "Write API docs" (no matching generator)
Assert: orchestrator asks the user to pick a supported artifact instead of guessing.
```

- [ ] **Step 2: Run the eval via skill-creator**

Invoke the `skill-creator` skill's eval flow, pointing it at this skill and `examples/app-info/`. Run Scenarios A–C.

- [ ] **Step 3: Fix any failures and re-run**

If an assertion fails (fabricated fact, `todo` doc leaked, missing provenance, wrong output path), fix the relevant generator/`SKILL.md`/reference and re-run until A–C pass.

- [ ] **Step 4: Commit**

```bash
git add evals/orchestrator-eval.md
git commit -m "test: add orchestrator eval scenarios and assertions"
```

---

## Self-Review (completed during planning)

**Spec coverage:**
- Architecture / file tree → Tasks 2–9 create every file in the spec tree. ✓
- MANIFEST-driven routing → Task 3 (+ Global Constraints). ✓
- Trust gate (drop todo/partial) → Tasks 1 (fixture), 3, 8. ✓
- Generate-then-report provenance → Tasks 2 (step 5), 3 (step 4), 8 (step 3). ✓
- Final md vs brief (visual) → Task 5/6 (final) vs Task 7 (briefs). ✓
- Non-fabrication → Global Constraints + Tasks 4, 5, 8. ✓
- All 9 generators → Tasks 5 (1) + 6 (6) + 7 (2) = 9. ✓
- Worked example → Task 8. ✓
- Eval assertions (1–4) → Task 9 Scenario A/B. ✓

**Placeholder scan:** No "TBD"/"implement later". Generator content given as concrete Consumes/Emits/Structure specs; shared shape defined once in the template (Task 5) and reused — not vague, and not duplicated prose.

**Type consistency:** Five generator headings (`Consumes/Emits/Structure/Grounding/Status handling`) named identically in Tasks 5, 6, 7. The 5-step flow names and provenance fields (used/skipped/gaps) consistent across Tasks 2, 3, 8, 9. Skill name `ai-product-lifecycle-orchestrator` consistent.
