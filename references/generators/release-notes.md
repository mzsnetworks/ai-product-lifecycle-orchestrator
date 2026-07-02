---
title: Generator — Release Notes
status: verified
last-reviewed: 2026-07-02
---

# Generator: release-notes

Produces a versioned release-notes document from the knowledge base. Follows the canonical shape
defined in `references/generators/_generator-template.md`. Opens in **Step 4** of the 5-step flow
in `SKILL.md`, after `references/document-selection.md` has run MANIFEST selection and the trust
gate.

---

**Consumes** — The following `docs/app-info/` documents, by role:

| Document | Role | Required / Optional |
|----------|------|---------------------|
| `changelog.md` | Version history, per-change entries, and release dates — primary source | **required** |
| `features.md` | Feature inventory — used to expand change descriptions with context | optional |
| `roadmap.md` | Upcoming items — can populate a "What's next" callout | optional |
| `faq-troubleshooting.md` | Known issues and workarounds — feeds the Known Issues section | optional |

No other `docs/app-info/` documents are consumed by this generator. Glossary is not explicitly
listed here because it is selected globally by MANIFEST (`Used For: All uses`); if it clears the
trust gate it may be used for term definitions, but the release notes are not blocked without it.

---

**Emits** — Final Markdown document. Output path: `docs/generated/release-notes/<version>.md`.

The `<version>` segment is taken from the version heading found in `changelog.md` (e.g. `v1.2.0`).
The output is a self-contained Markdown file. It must not contain internal references to
`docs/app-info/` files.

---

**Structure** — Ordered section skeleton of the produced artifact. Each section names its source
document(s):

1. **Version Heading** — `# Release Notes — <version>` with release date. (Source: `changelog.md`
   required. The version number and date are read directly from the changelog entry.)

2. **Highlights** — A short bulleted list of the most significant changes in this release — what
   users will notice most. (Source: `changelog.md` required; enriched by `features.md` optional —
   if `features.md` is verified, include the user-facing benefit alongside the change description.
   If `features.md` is not verified, list highlights from `changelog.md` alone without benefit
   context.)

3. **Changes** — The complete per-change entry table: Change | Type (Added / Fixed / Changed /
   Removed) | Affected area. One row per entry from the changelog version block. (Source:
   `changelog.md` required.)

4. **What's Next** — One-paragraph callout: upcoming items planned after this release. (Source:
   `roadmap.md` optional. If absent or not verified: `## TODO — What's Next requires a verified
   roadmap.md`.)

5. **Known Issues** — A Markdown table: Issue | Workaround. One row per open issue extracted from
   `faq-troubleshooting.md` that is relevant to this version. (Source: `faq-troubleshooting.md`
   optional. If absent or not verified: `## TODO — Known Issues section requires a verified
   faq-troubleshooting.md`.)

---

**Grounding** — Every factual claim in the artifact traces to a Consumed document with
`status: verified`. This means:

- Version number and release date → `changelog.md` only.
- Change descriptions and categorisations → `changelog.md` only.
- Feature benefit context → `features.md` only (and only when verified).
- Upcoming items → `roadmap.md` only (and only when verified).
- Known issues and workarounds → `faq-troubleshooting.md` only (and only when verified).

If a fact is needed and no verified Consumed doc supplies it: write
`## TODO — [the needed fact] not found in [expected doc]` in that artifact section.
Never infer, paraphrase from memory, or borrow from outside the knowledge base.
The provenance report (Step 6 below) accounts for every verified doc used and every skipped doc.

---

**Status handling** — Behavior when a Consumed doc is `todo` or `partial`:

**Required docs (`changelog.md`):**

- If **`changelog.md`** is not verified (`todo` or `partial` or missing): the release notes are not
  viable. There is no version history to publish. Do not attempt to generate content. Emit the
  `## TODO` skeleton below and stop:

  ```markdown
  # Release Notes — [version unknown]

  ## TODO — Release notes not viable: changelog.md is not verified

  `changelog.md` must be `status: verified` before release notes can be generated.
  Run the `application-documentation` skill and fill in changelog.md, then retry.

  Sections that would appear here when changelog.md is available:
  - Highlights
  - Changes
  - What's Next
  - Known Issues
  ```

  Record in provenance: Skipped: `changelog.md (todo|partial|missing|no status)`.

**Optional docs (`features.md`, `roadmap.md`, `faq-troubleshooting.md`):**

- `features.md` not verified → omit benefit context from Highlights; list changes from
  `changelog.md` alone; continue generating all other sections.
- `roadmap.md` not verified → emit `## TODO` for the What's Next section; continue otherwise.
- `faq-troubleshooting.md` not verified → emit `## TODO` for the Known Issues section; continue
  otherwise.

In all cases, every skipped doc is recorded in the provenance Skipped list with its reason
(`todo`, `partial`, `missing`, or `no status`).

---

## Generation Steps

1. **Viability check.** Confirm the trusted set (verified docs from Step 3) includes `changelog.md`.
   If it does not: emit the `## TODO` skeleton under **Status handling** above, print provenance,
   and stop. Do not proceed to step 2.

2. **Extract content.** Read each verified Consumed doc and extract:
   - From `changelog.md`: version number, release date, and all change entries for the target
     version (type, description, affected area).
   - From `features.md` (if verified): user-facing benefit phrases that correspond to the changed
     features.
   - From `roadmap.md` (if verified): next planned items after this release.
   - From `faq-troubleshooting.md` (if verified): open known-issue entries relevant to this version.

3. **Draft the artifact.** Follow the **Structure** section above in order. For each section, use
   only facts extracted in step 2. Mark any missing fact as `## TODO` per the **Grounding** and
   **Status handling** rules.

4. **Quality gate.** Run `references/quality-checklist.md`. Verify every checklist item passes.
   Fix any failure before proceeding (remove invented claims, add missing `## TODO` markers,
   complete the provenance block).

5. **Write.** Create `docs/generated/release-notes/` if it does not exist. Write the artifact to
   `docs/generated/release-notes/<version>.md` where `<version>` is the semver string from
   `changelog.md` (e.g. the filename for version 1.2.0 would be `release-notes/v1-2-0.md`).

6. **Provenance.** Print the provenance block immediately after the artifact:

   ```markdown
   **Provenance**
   - Used: <doc> (verified), …
   - Skipped: <doc> (todo|partial|missing|no status), …
   - Gaps: <N> `## TODO` block(s) — <brief note per gap>
   ```

   Every verified Consumed doc actually read appears in **Used**. Every candidate dropped by the
   trust gate or found missing appears in **Skipped**. Every `## TODO` left in the artifact is
   counted and explained in **Gaps**.
