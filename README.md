<div align="center">

# AI Product Lifecycle Orchestrator

### An **MZSN Networks** Claude Code Skill

**Turn an app's knowledge base into the artifact you actually need — grounded, never guessed.**

[![License](https://img.shields.io/github/license/mzsnetworks/ai-product-lifecycle-orchestrator?color=informational)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-5A45FF)](SKILL.md)
[![Generators](https://img.shields.io/badge/Generators-9-2ea44f)](#what-it-can-generate)
[![Grounded: No Fabrication](https://img.shields.io/badge/Grounded-No%20Fabrication-2ea44f)](#the-one-rule-that-matters)
[![Last commit](https://img.shields.io/github/last-commit/mzsnetworks/ai-product-lifecycle-orchestrator)](https://github.com/mzsnetworks/ai-product-lifecycle-orchestrator/commits/main)

</div>

---

## What it is

The **AI Product Lifecycle Orchestrator** is the *output layer* of a two-skill documentation pipeline. It reads a structured knowledge base at `docs/app-info/` — produced by the sibling [`application-documentation`](https://github.com/mzsnetworks/application-documentation-skill) skill — and routes a plain-language request ("write a user guide", "make an infographic") to the right generator, producing the artifact under `docs/generated/`.

It does **not** document your app, and it is **not** a PRD writer. It *reuses* documentation another skill already produced.

```
docs/app-info/              (knowledge layer)   ← produced by application-documentation
      │
      ▼
Orchestrator                (routing layer)     ← THIS skill: pick docs, pick generator
      │
      ▼
docs/generated/<artifact>/  (output layer)      ← your artifact, written here
```

## The one rule that matters

> **It never invents application facts.**

Every claim in a generated artifact must trace back to a `verified` source document. When a needed fact is missing — or its source doc is still `todo`/`partial` — the artifact leaves a visible `## TODO` instead of filling it in, and reports it. Honest stubs over confident fiction. That discipline is the whole point of a knowledge-grounded pipeline.

## What it can generate

Nine generators, routed from natural language:

| Ask for… | Generator | Output |
|----------|-----------|--------|
| user guide, how-to, manual | `user-guide` | Final Markdown |
| release notes, "what's new" | `release-notes` | Final Markdown |
| landing page, website copy | `website-copy` | Final Markdown |
| marketing campaign, social, ads | `marketing` | Final Markdown |
| help center, FAQ, support docs | `support` | Final Markdown |
| training course, onboarding | `training` | Final Markdown |
| sales one-pager, demo script, pitch | `sales-enablement` | Final Markdown |
| infographic, visual one-pager | `infographic` | Content **brief** |
| executive deck, board deck | `executive-presentation` | Content **brief** |

Visual formats emit a structured **brief** for a designer or presentation tool to render — Markdown can't draw an image or a deck, so the skill produces the spec, not a fake picture.

## How it works

Every run follows a five-step contract:

1. **Locate** — find `docs/app-info/`; if absent, tell the user to run `application-documentation` first and stop.
2. **Select** — read `docs/app-info/MANIFEST.md` and match the request against its `Used For` column to pick candidate docs. No hardcoded file→artifact table — the manifest is the API.
3. **Trust gate** — read `INDEX.md` + each doc's frontmatter `status`; keep `verified`, drop `todo`/`partial`, and record what was dropped.
4. **Generate** — open the routed generator, run the quality checklist, and write to `docs/generated/<artifact>/` using only verified docs.
5. **Report provenance** — print **Used** / **Skipped** / **Gaps** so the reader knows what the artifact rests on and where the holes are.

### The Consumes floor

MANIFEST is producer-controlled and can lag the generators. So selection has a safety floor: **a generator's declared `Consumes` docs are always candidates, regardless of MANIFEST** — the manifest may *add* candidates but may never *suppress* a doc a generator declares it needs. The trust gate still governs quality. This prevents a stale manifest from silently starving a generator of a required, present, verified doc.

## Repository layout

```
SKILL.md                          # entry point: routing table + 5-step flow
references/
  document-selection.md           # selection algorithm + Consumes floor + trust gate
  quality-checklist.md            # validate-before-emit gate
  generators/
    _generator-template.md        # canonical generator shape
    user-guide.md  release-notes.md  website-copy.md  marketing.md
    support.md  training.md  sales-enablement.md
    infographic.md  executive-presentation.md   # brief-emitters
examples/
  app-info/                       # sample knowledge base (Snippet Vault, mixed statuses)
  generated/user-guide/           # worked artifact, end to end
evals/
  orchestrator-eval.md            # acceptance scenarios (A: user guide, B: infographic, C: unsupported)
```

## Installation

This is a [Claude Code](https://claude.com/claude-code) skill: a directory with a `SKILL.md` at its root. Claude Code auto-discovers skills placed under a `skills/` folder — install it for **all your projects** (personal) or **one repo** (project-scoped).

**Prerequisites**
- [Claude Code](https://claude.com/claude-code) installed.
- The target project has (or will have) a `docs/app-info/` knowledge base — produced by the sibling [`application-documentation`](https://github.com/mzsnetworks/application-documentation-skill) skill. Install that one too if you haven't.

**Option A — Personal (available in every project)**

```bash
git clone https://github.com/mzsnetworks/ai-product-lifecycle-orchestrator \
  ~/.claude/skills/ai-product-lifecycle-orchestrator
```

**Option B — Project-scoped (checked in with one repo)**

```bash
# from the target project root
git clone https://github.com/mzsnetworks/ai-product-lifecycle-orchestrator \
  .claude/skills/ai-product-lifecycle-orchestrator
```

Either way, `SKILL.md` must land at `…/skills/ai-product-lifecycle-orchestrator/SKILL.md`.

**Verify** — start Claude Code in a project and run `/skills`; you should see `ai-product-lifecycle-orchestrator` listed. (No remote yet? Copy the folder into the same path instead of cloning.)

## Usage

Once installed, you don't call anything special — just ask Claude Code in a project that has a `docs/app-info/` knowledge base, and the skill routes, generates, and reports provenance automatically.

**Examples of what to say:**

| You ask… | It routes to | It writes |
|----------|--------------|-----------|
| "Generate a user guide from our app docs" | `user-guide` | `docs/generated/user-guide/user-guide.md` |
| "Draft release notes for the latest version" | `release-notes` | `docs/generated/release-notes/release-notes.md` |
| "Write landing-page copy for the site" | `website-copy` | `docs/generated/website-copy/…` |
| "Make an infographic about the core workflow" | `infographic` | a **brief** at `docs/generated/infographic/brief.md` |
| "Put together an executive deck for the board" | `executive-presentation` | a slide **brief** at `docs/generated/executive-presentation/brief.md` |

**What a run looks like:**

```text
You: Generate a user guide from our app docs.

Claude Code (using this skill):
  1. Located docs/app-info/ ✓
  2. Selected candidates via MANIFEST + Consumes floor: features, user-flows,
     ui-layout, 00-overview, faq-troubleshooting
  3. Trust gate → kept features, user-flows, 00-overview, faq (verified);
     dropped ui-layout (todo)
  4. Wrote docs/generated/user-guide/user-guide.md
  5. Provenance —
     • Used:    00-overview, features, user-flows, faq-troubleshooting (verified)
     • Skipped: ui-layout (todo)
     • Gaps:    1 × ## TODO (interface/navigation — ui-layout not yet verified)
```

If a request matches no generator (e.g. "write API docs"), the skill asks which supported artifact you want instead of guessing.

**See it end to end:** the [`examples/`](examples/) folder ships a full worked run — a user guide generated from the sample "Snippet Vault" knowledge base — so you can read the exact output and provenance block before running it on your own project.

## Part of a pipeline

| Skill | Role |
|-------|------|
| [`application-documentation`](https://github.com/mzsnetworks/application-documentation-skill) | **Producer** — documents an existing app into `docs/app-info/` |
| **AI Product Lifecycle Orchestrator** | **Consumer** — turns that knowledge base into downstream artifacts |

The two connect through a machine-readable contract: `MANIFEST.md` (*what feeds what*) and `INDEX.md` + frontmatter `status` (*what's trustworthy right now*).

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

**© 2026 MZSN Networks**

Built with [Claude Code](https://claude.com/claude-code)

</div>
