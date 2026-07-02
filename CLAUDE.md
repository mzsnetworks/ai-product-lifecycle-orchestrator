# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Will Be

A Claude Code **skill**: the *AI Product Lifecycle Orchestrator*. It consumes an application
knowledge base at `docs/app-info/` and routes a user request ("make an infographic", "write a
user guide") to the right generator, producing a downstream artifact under `docs/generated/`.

It is the **output layer** of a two-skill pipeline. It does not document apps — it *reuses* the
documentation another skill already produced.

```
docs/app-info/     (knowledge layer)  ← produced by the application-documentation skill
      │
      ▼
Orchestrator       (routing layer)    ← THIS skill: pick docs, pick generator
      │
      ▼
Generators         (output layer)     → docs/generated/<artifact>/
```

Not a PRD generator. Assumes the app and its `docs/app-info/` knowledge base already exist.

## Source Material

`AI_Product_Lifecycle_Orchestrator_Prompt.md` in this directory is the original brain-dump for
this skill — concept, generator list, folder structure, an infographic worked example. Use it as
raw input, **but it has a known flaw** (see Critical Constraint). Do not copy its file list
verbatim.

## Critical Constraint — the file contract

This skill's INPUT is the OUTPUT of the sibling skill at:

```
~/Documents/Refactory/application-documentation-skill/
```

Read that skill's `rules/knowledge-base-structure.md` first — it is the authoritative contract.
**Decision made: Option A (expand the doc skill).** That skill was already updated, so the fixed
set the orchestrator receives is now these 17 docs + `INDEX.md` (all lowercase):

`INDEX.md, 00-overview.md, architecture.md, tech-stack.md, data-model.md, features.md, users.md,
user-flows.md, ui-layout.md, business-rules.md, integrations.md, configuration.md, deployment.md,
security.md, roadmap.md, changelog.md, faq-troubleshooting.md, glossary.md`

Route against THESE names. The original prompt in this directory references a different, uppercase
set (`PROJECT_OVERVIEW.md`, `USERS.md`, `UI_LAYOUT.md`, `FAQ.md`, `ROADMAP.md`) — **ignore its
file names**; they predate the contract. The concept and generator list in that prompt are still
good; only its file list is stale.

Note: some of these docs are often `status: todo` (e.g. `roadmap`, `changelog`, `ui-layout` for a
CLI). The orchestrator must handle stubs gracefully — see the API section below.

## The API between the two skills

The pipeline works because the producer hands the consumer machine-readable routing signals.
Design the orchestrator to USE these rather than hardcoding a guessed table:

- **`MANIFEST.md`** — the doc skill now emits `docs/app-info/MANIFEST.md`, a static routing table
  (`File → Purpose → Used For`). This is the primary input for document selection: read it to pick
  which docs are candidates for a request, instead of hardcoding a table here. It is the API.
- **`INDEX.md` status table** — after MANIFEST narrows the candidates, check INDEX (and each doc's
  frontmatter `status`) to drop `todo`/`partial` docs. MANIFEST = *what feeds what*; INDEX =
  *what's trustworthy right now*. Two tables, two jobs, no overlap.
- **Frontmatter `status`** — every app-info doc carries `status: verified | partial | todo`. The
  orchestrator should read it and **skip or flag** `todo`/`partial` docs so generated artifacts
  never quote unverified stubs. Free quality gate.

## Inherited Rules (keep consistent with the doc skill)

- Markdown only. Mermaid where it helps. Tables where possible. Explain WHY, not just WHAT.
- **Never invent application facts.** If a needed fact is missing from `docs/app-info/`, document
  the gap as a `## TODO` — do not fabricate. This is the whole point of a knowledge-grounded
  orchestrator.
- Validate every generated artifact against the knowledge base before emitting it.

## Structure Guidance

Prefer a lean skill over the original's 20 flat files:

```
SKILL.md                      # entry point: routing logic + request→generator mapping
references/
  document-selection.md       # which app-info docs feed which artifact
  generators/
    infographic.md
    user-guide.md
    website-copy.md
    executive-presentation.md
    release-notes.md
    marketing.md
    support.md
    training.md
    sales-enablement.md
  quality-checklist.md
examples/                     # one worked artifact (e.g. infographic brief) end to end
```

Claude reads only the generator reference it needs (progressive disclosure).

## How To Build It

Use the `skill-creator` skill (draft SKILL.md → test with evals → iterate). For the eval, point
it at a sample `docs/app-info/` knowledge base and ask for a couple of artifacts; assert the
output only uses facts present in the source and respects doc `status`.

## Downstream Artifacts It Must Support

User guides, admin guides, onboarding, website copy, infographics, executive presentations,
release notes, support docs, training material, sales enablement, demo scripts, launch packages.
