---
title: Document Selection — MANIFEST-Driven Candidate Selection and Trust Gate
status: verified
last-reviewed: 2026-07-02
---

# Document Selection

This reference expands **Steps 2 and 3** of the 5-step generation flow in `SKILL.md`. Every
generator cites "select docs per `document-selection.md`" — this is that procedure.

---

## Two Tables, Two Jobs

The pipeline uses two separate signals to decide which documents to read. They answer different
questions and must never be merged into a single lookup.

| Signal | File | Question answered | When to read it |
|--------|------|-------------------|-----------------|
| **MANIFEST.md** | `docs/app-info/MANIFEST.md` | *What feeds what?* Static routing — which documents are relevant to which artifact type. | Step 2 — candidate selection |
| **INDEX.md + frontmatter** | `docs/app-info/INDEX.md` + each doc's `status:` field | *What's trustworthy right now?* Live status — which documents are complete enough to quote. | Step 3 — trust gate |

**Why keep them separate?** MANIFEST is a stable routing contract produced by the doc skill. INDEX
and frontmatter reflect the live state of the knowledge base, which changes as docs are filled in.
Merging them would conflate routing intent with data quality — a doc can be the right source for an
artifact *and* still be a stub. The trust gate enforces that distinction.

---

## Step 2 — Candidate Selection (MANIFEST-Driven)

Read `docs/app-info/MANIFEST.md`. Its `Used For` column is the authoritative routing table.

**Procedure:**

1. Identify the artifact type from the user's request (using the routing table in `SKILL.md`).
2. Scan every row of MANIFEST. A row is a **candidate** if the artifact type appears anywhere in
   that row's `Used For` cell. Match case-insensitively and allow partial matches
   (e.g. "user guide" matches "User guides").
3. Note: `glossary.md` has `Used For: All uses, consistency` — treat it as a candidate for every
   artifact type.
4. Collect the resulting list of candidate filenames. This is the **candidate set**.

> MANIFEST is the API. Do not hardcode a file-to-artifact mapping in any generator or in SKILL.md.
> Reading MANIFEST at runtime keeps the orchestrator correct even as the doc set evolves.

### The Consumes floor — a generator's declared inputs are always candidates

MANIFEST narrows priority and ordering and MAY ADD further candidates, but it may **never
suppress** a document the chosen generator declares it consumes. Each generator's `Consumes` table
(in `references/generators/<name>.md`) lists the docs that generator reads — **at minimum every
REQUIRED one, and its optional ones too**. Those declared docs are ALWAYS candidates, regardless of
whether MANIFEST's `Used For` column routes them to this artifact.

The effective candidate set is therefore the union:

> **Effective candidates = (MANIFEST `Used For` matches) ∪ (chosen generator's `Consumes` docs)**

Apply the trust gate (Step 3) to that union.

**Why:** the producer's `MANIFEST.md` is producer-controlled and can lag the orchestrator's
generator set, so the generator's own declared inputs are the floor. This keeps selection
MANIFEST-driven while preventing a lagging MANIFEST from dropping a needed doc.

The trust gate is unchanged and still governs quality: a required-but-`todo`/`partial` consumed doc
still fails the viability check — that is a real stub, correctly caught, not a routing omission. The
Consumes floor only guarantees the doc becomes a *candidate*; whether it survives depends on its
live `status`.

### Fallback: MANIFEST absent

If `docs/app-info/MANIFEST.md` is not present, warn the user:

> **Warning:** `MANIFEST.md` not found — routing is running without the API. Falling back to the
> fixed-set roles table below. Results may be stale if the doc set has changed.

Then use this fixed-set table in place of MANIFEST:

| File | Used For |
|------|----------|
| `00-overview.md` | Website copy, exec deck, onboarding |
| `architecture.md` | Diagrams, executive deck, admin guide |
| `tech-stack.md` | Onboarding, training |
| `data-model.md` | API docs, developer documentation |
| `features.md` | Marketing, website, sales, user guide |
| `users.md` | Onboarding, marketing |
| `user-flows.md` | User guides, infographics, training |
| `ui-layout.md` | User guides, onboarding |
| `business-rules.md` | Training, support, admin guide |
| `integrations.md` | API docs, admin guide |
| `configuration.md` | Admin guide, deployment |
| `deployment.md` | Admin guide, onboarding |
| `security.md` | Admin guide, security review |
| `roadmap.md` | Exec deck, release planning |
| `changelog.md` | Release notes |
| `faq-troubleshooting.md` | Support docs, website FAQ |
| `glossary.md` | All uses, consistency |

Apply the same matching procedure (step 2 above) against this table, then reconcile against the
chosen generator's Consumes floor exactly as with MANIFEST.

---

## Step 3 — Trust Gate (INDEX + Frontmatter)

After the candidate set is established, apply the trust gate to decide which candidates are safe
to read.

**Procedure:**

1. For each candidate filename, read its frontmatter `status:` field.
   Cross-check against the `Status` column in `INDEX.md` as a secondary confirmation — if the two
   disagree, the frontmatter value takes precedence (it is closer to the doc).
2. **Keep** the document if `status: verified`.
3. **Drop** the document if `status: todo` or `status: partial`. Record the filename and its status
   in the **Skipped** list for the provenance report.
4. If a generator marks a document as **required** (see each generator's "Consumes" section) and
   that document is dropped or missing: do not substitute, do not invent facts. Mark every artifact
   section that depended on that document as `## TODO` with a note explaining which doc is missing.

The trust gate is the free quality gate that prevents generated artifacts from quoting unverified
stubs. After it runs, only `verified` documents remain in the **trusted set**.

---

## Edge Cases

### Candidate file is missing on disk

If MANIFEST lists a file as a candidate but the file does not exist in `docs/app-info/`:

- Treat it as **skipped (missing)**.
- Record it in the Skipped list with reason `missing`.
- Do not error. Continue with the remaining candidates.

### Candidate has no `status` frontmatter

If a candidate file exists but its YAML frontmatter does not include a `status:` field:

- Treat it as **untrusted**.
- Skip it and flag it in the Skipped list with reason `no status`.
- The absence of a status declaration is the same as an unverified doc — do not quote it.

### Request maps to zero candidates

If no MANIFEST row matches the requested artifact type:

- Do not guess. Do not proceed.
- Ask the user to clarify: "No document candidates found for this artifact type. Could you
  describe which kind of output you need? (e.g. user guide, release notes, website copy)"

### Request matches candidates but all are dropped by the trust gate

If MANIFEST finds candidates but every candidate is dropped (all `todo`/`partial`/`missing`):

- Inform the user: "All candidate documents for this artifact are incomplete. The generated
  artifact would be empty. Run the `application-documentation` skill to fill in the knowledge
  base, then retry."
- Do not produce an artifact skeleton that silently omits all content.

---

## Provenance Report Format

After generating an artifact, the orchestrator prints a provenance block. The exact field names
below are part of the interface — `SKILL.md` Step 5 and the worked examples use these labels.

```markdown
**Provenance**
- Used: features.md (verified), user-flows.md (verified)
- Skipped: ui-layout.md (todo), architecture.md (partial)
- Gaps: 1 `## TODO` in the artifact (no verified UI layout available)
```

**Field definitions:**

| Field | Content |
|-------|---------|
| **Used** | Every document in the trusted set that was actually read during generation. Format: `filename (status)`. |
| **Skipped** | Every candidate dropped by the trust gate or missing on disk. Format: `filename (reason)` where reason is one of: `todo`, `partial`, `missing`, `no status`. |
| **Gaps** | Count of `## TODO` blocks left in the artifact, with a brief note per gap explaining which fact or doc was unavailable. |

Print this block immediately after the artifact. It is the user's action list: Skipped docs
explain what to complete in the knowledge base; Gaps show which artifact sections to revisit
once those docs are filled in.

---

## Fixture Trace — "User Guide" Request

The following is a manual trace of the procedure against the fixture at `examples/app-info/`,
verifying that the procedure produces the expected outcome.

**Request:** "Write a user guide."
**Artifact type (from routing table):** `user-guide`

### Step 2 result — candidates from MANIFEST, then the Consumes floor

Scanning `examples/app-info/MANIFEST.md` (the producer-faithful fixture) for rows whose `Used For`
contains "user guide":

| File | Used For (excerpt) | MANIFEST match? |
|------|--------------------|-----------------|
| `00-overview.md` | Website copy, exec deck, onboarding | no |
| `architecture.md` | Diagrams, executive deck, admin guide | no |
| `tech-stack.md` | Onboarding, training | no |
| `data-model.md` | API docs, developer documentation | no |
| `features.md` | Marketing, website, sales, **user guide** | YES |
| `users.md` | Onboarding, marketing | no |
| `user-flows.md` | **User guides**, infographics, training | YES |
| `ui-layout.md` | **User guides**, onboarding | YES |
| `business-rules.md` | Training, support, admin guide | no |
| `integrations.md` | API docs, admin guide | no |
| `configuration.md` | Admin guide, deployment | no |
| `deployment.md` | Admin guide, onboarding | no |
| `security.md` | Admin guide, security review | no |
| `roadmap.md` | Exec deck, release planning | no |
| `changelog.md` | Release notes | no |
| `faq-troubleshooting.md` | Support docs, website FAQ | no |
| `glossary.md` | **All uses**, consistency | YES (all uses) |

**MANIFEST matches:** `features.md`, `user-flows.md`, `ui-layout.md`, `glossary.md`

**Consumes floor (user-guide generator):** the user-guide generator's `Consumes` table declares
`features.md` and `user-flows.md` (required) plus `00-overview.md`, `ui-layout.md`, and
`faq-troubleshooting.md` (optional). Unioning those with the MANIFEST matches ADDS `00-overview.md`
and `faq-troubleshooting.md` — these enter as candidates **via the Consumes floor, NOT via
MANIFEST** (the reverted producer MANIFEST does not route either to "user guide"). This is the
reconciliation rule at work: a lagging MANIFEST cannot drop a doc the generator declares it needs.

**Candidate set (MANIFEST ∪ Consumes floor):** `00-overview.md`, `features.md`, `user-flows.md`,
`ui-layout.md`, `faq-troubleshooting.md`, `glossary.md`

### Step 3 result — trust gate

Reading each candidate's frontmatter `status:` (cross-checked against INDEX.md):

| File | INDEX status | Frontmatter status | Decision |
|------|--------------|--------------------|----------|
| `00-overview.md` | verified | verified | KEEP |
| `features.md` | verified | verified | KEEP |
| `user-flows.md` | verified | verified | KEEP |
| `ui-layout.md` | todo | todo | DROP → Skipped |
| `faq-troubleshooting.md` | verified | verified | KEEP |
| `glossary.md` | todo | todo | DROP → omitted silently (consistency doc, no Skipped entry) |

**Trusted set:** `00-overview.md`, `features.md`, `user-flows.md`, `faq-troubleshooting.md`

### Provenance report for this run

```markdown
**Provenance**
- Used: 00-overview.md (verified), features.md (verified), user-flows.md (verified), faq-troubleshooting.md (verified)
- Skipped: ui-layout.md (todo)
- Gaps: [N] `## TODO` blocks in the artifact — no verified UI layout available
```

The `N` is filled in after the artifact is written, reflecting the actual count of `## TODO`
blocks left where UI layout detail would have been cited. Note that `glossary.md` (todo) is
**omitted silently** — it is a consistency enhancement, not a content source, so it does not appear
in Skipped (see the glossary rule in `references/generators/user-guide.md` and
`references/quality-checklist.md`).

**Interpretation:** The user guide can be written from overview, capabilities, step-by-step flows,
and known Q&A. It will lack interface layout guidance (ui-layout is a stub), surfaced as a `## TODO`
for the user to complete once the doc skill fills that file in; the glossary appendix is simply
omitted. This trusted set and Skipped list match the provenance of the worked example at
`examples/generated/user-guide/user-guide.md`.
