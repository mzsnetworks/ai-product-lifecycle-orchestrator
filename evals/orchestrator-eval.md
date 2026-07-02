---
title: Orchestrator Eval — Acceptance Scenarios
status: verified
last-reviewed: 2026-07-02
---

# Orchestrator Eval

Acceptance test for the AI Product Lifecycle Orchestrator skill. Three scenarios exercise the
5-step generation flow (SKILL.md) against the sample knowledge-base fixture at `examples/app-info/`
(Snippet Vault, mixed doc statuses). Each scenario carries numbered assertions that must all pass
before the skill is considered ship-ready.

**How to run:** Act as the orchestrator skill. For each scenario, follow SKILL.md's 5-step flow
against `examples/app-info/`. Check every numbered assertion. If an assertion fails, fix the
relevant skill file (SKILL.md, a generator, or a reference doc) and re-run that scenario until
all assertions pass. Record results in `.superpowers/sdd/task-9-report.md`.

---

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
