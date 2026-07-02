# Examples

This directory contains a worked end-to-end example of the AI Product Lifecycle Orchestrator
pipeline: a user guide generated from the sample Snippet Vault knowledge base at
`examples/app-info/`. The example demonstrates the two-stage document selection process —
MANIFEST-driven candidate selection followed by the trust gate — and shows exactly what happens
when a required source document is not yet verified: the fixture's `ui-layout.md` carries
`status: todo`, so the trust gate drops it, and the generator surfaces the resulting gap as a
single `## TODO — Interface Layout and Navigation` block rather than fabricating UI detail.
Every other factual sentence in the guide traces directly to one of the four verified fixture
documents (`00-overview.md`, `features.md`, `user-flows.md`, `faq-troubleshooting.md`), and the
provenance block at the end of the guide records exactly which documents were used, which were
skipped, and why — giving the knowledge-base owner a clear action list for completing the
knowledge base and regenerating the guide.
