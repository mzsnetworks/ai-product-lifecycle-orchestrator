# AI Product Lifecycle Orchestrator — Design Spec

**Date:** 2026-07-02
**Status:** Approved (design phase)

## Summary

A Claude Code skill that is the **output layer** of a two-skill pipeline. It consumes an
application knowledge base at `docs/app-info/` (produced by the sibling
`application-documentation` skill) and routes a natural-language request ("make an infographic",
"write a user guide") to the right generator, producing a downstream artifact under
`docs/generated/`.

It does **not** document apps and it is **not** a PRD generator. It reuses documentation another
skill already produced.

```
docs/app-info/   (knowledge layer)  ← produced by application-documentation skill
      │
      ▼
Orchestrator     (routing layer)    ← THIS skill: pick docs, pick generator
      │
      ▼
Generators       (output layer)     → docs/generated/<artifact>/
```

## The API contract (why this works)

The producer skill hands the consumer machine-readable routing signals. The orchestrator USES
these rather than hardcoding a guessed table:

- **`MANIFEST.md`** — static routing table (`File → Purpose → Used For`). Primary input for
  document selection. Read it to pick candidate docs for a request. This is the API.
- **`INDEX.md` status table + frontmatter `status`** — live trust level. After MANIFEST narrows
  candidates, drop `todo`/`partial` docs so artifacts never quote unverified stubs.
- Two tables, two jobs: **MANIFEST = what feeds what; INDEX = what's trustworthy right now.**

The fixed doc set the orchestrator routes against (17 docs + INDEX, all lowercase):

`INDEX.md, 00-overview.md, architecture.md, tech-stack.md, data-model.md, features.md, users.md,
user-flows.md, ui-layout.md, business-rules.md, integrations.md, configuration.md, deployment.md,
security.md, roadmap.md, changelog.md, faq-troubleshooting.md, glossary.md`

## Decisions (locked in brainstorming)

| Decision | Choice |
|----------|--------|
| v1 scope | All 9 generators + full SKILL.md + 1 worked example |
| Generator output | Final markdown artifact; visual formats (infographic, exec-presentation) emit a content **brief** |
| Interaction model | Generate-then-report (auto-route, report provenance after) |
| Routing source | MANIFEST-driven, not a hardcoded table |

## Architecture / file tree

```
SKILL.md                          # entry: request→generator routing + the 5-step flow
references/
  document-selection.md           # MANIFEST-driven: how to pick candidate docs + status gate
  generators/
    infographic.md                # → brief (visual)
    executive-presentation.md     # → brief (visual)
    user-guide.md                 # → final md
    release-notes.md              # → final md
    website-copy.md               # → final md
    marketing.md                  # → final md
    support.md                    # → final md
    training.md                   # → final md
    sales-enablement.md           # → final md
  quality-checklist.md            # validate-before-emit gate
examples/
  app-info/                       # small sample KB (Snippet Vault, includes todo docs)
  generated/user-guide/user-guide.md   # one worked artifact end-to-end
```

Progressive disclosure: SKILL.md routes; Claude opens only the one generator reference it needs.

## Routing flow (SKILL.md core — 5 steps)

1. **Locate KB** — find `docs/app-info/`. Missing → tell user to run the documentation skill
   first, stop.
2. **Select candidates** — read `MANIFEST.md`, map request → `Used For` column → candidate doc
   set. No hardcoded table in SKILL.md.
3. **Trust gate** — read `INDEX.md` + each candidate's frontmatter `status`. Drop `todo`/`partial`.
   Track what got dropped.
4. **Generate** — open the matched generator reference, produce artifact from *verified* docs
   only, write to `docs/generated/<artifact>/`.
5. **Report provenance** — list docs used (with status), docs skipped (+ why), and any `## TODO`
   gaps where a needed fact was missing or unverified.

## Generator reference contract (every generator file, same shape)

- **Consumes** — which app-info docs (by MANIFEST role)
- **Emits** — final md *or* brief; exact output path under `docs/generated/`
- **Structure** — section skeleton of the artifact
- **Grounding rule** — every claim traces to a source doc; missing fact → `## TODO`, never
  fabricate
- **Status handling** — what to do when a consumed doc is `todo`/`partial`

## Gap / non-fabrication handling

A missing or `todo` source fact is never invented. It becomes a visible `## TODO` in the artifact
plus a line in the provenance report. Honest stubs over confident fiction — this is the whole
point of a knowledge-grounded orchestrator.

## Request → generator mapping (in SKILL.md)

Natural-language intent table:

| Intent phrases | Generator |
|----------------|-----------|
| infographic | infographic (brief) |
| user guide, how-to, manual | user-guide |
| release notes, changelog | release-notes |
| landing page, website copy | website-copy |
| exec deck, board deck, presentation | executive-presentation (brief) |
| campaign, social, marketing | marketing |
| help, FAQ, support docs | support |
| training, course, curriculum | training |
| sales, demo script, pitch | sales-enablement |

Ambiguous request → ask which artifact before routing.

## Inherited rules (consistent with the doc skill)

- Markdown only. Mermaid where it helps. Tables where possible. Explain WHY, not just WHAT.
- Never invent application facts. Missing fact → `## TODO`, do not fabricate.
- Validate every generated artifact against the knowledge base before emitting it.

## Testing (eval via skill-creator)

Point the eval at `examples/app-info/` (Snippet Vault sample, deliberately includes `todo` docs),
request a user-guide and an infographic. Assert:

1. Output uses only facts present in verified source docs.
2. `todo`/`partial` docs are skipped.
3. Missing facts surface as `## TODO`, not fabricated content.
4. A provenance report (docs used / skipped / gaps) is produced.

## Build method

Use the `skill-creator` skill: draft SKILL.md → test with the eval above → iterate.
