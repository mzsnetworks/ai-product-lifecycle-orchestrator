# AI Product Lifecycle Orchestrator — Claude Build Prompt

## Purpose

Use this prompt to ask Claude to design and create an AI Product Lifecycle Orchestrator.

The orchestrator should consume the application knowledge base located at:

```text
docs/app-info/
```

and use that knowledge to generate downstream artifacts such as:

- User guides
- Admin guides
- Marketing copy
- Website copy
- Infographics
- Executive presentations
- Release notes
- Support documentation
- Training material
- Sales collateral
- Demo scripts

This is **not** a PRD generator.  
This assumes the PRD already exists or the application already exists.

The purpose of this system is to turn application knowledge into reusable outputs.

---

# Core Concept

The `docs/app-info/` directory acts as the application's knowledge layer.

```text
Existing Application
        │
        ▼
docs/app-info/
        │
        ▼
AI Product Lifecycle Orchestrator
        │
        ├── Documentation Generator
        ├── Marketing Generator
        ├── Visual Asset Generator
        ├── Sales Enablement Generator
        ├── Support Generator
        ├── Training Generator
        └── Presentation Generator
```

The orchestrator decides which documents to read and which downstream generator should be used.

---

# Prompt to Give Claude

```text
You are creating an AI Product Lifecycle Orchestrator.

This orchestrator consumes an existing application knowledge base located at:

docs/app-info/

The knowledge base contains Markdown files that describe the application, including:

- Project overview
- Vision
- Features
- Users
- Roles and permissions
- Workflows
- User journeys
- Architecture
- System components
- Data flow
- Database
- API
- Authentication
- Configuration
- Deployment
- Environments
- Tech stack
- UI layout
- Navigation
- Design system
- Business rules
- Automations
- Integrations
- Reports
- Dashboards
- Settings
- Security
- Limitations
- Roadmap
- Changelog
- FAQ
- Troubleshooting
- Glossary

Your task is NOT to generate a PRD.

Your task is to design a reusable AI orchestration system that uses docs/app-info/ as the single source of truth to create downstream deliverables.

Create a new folder:

docs/ai-product-lifecycle/

Inside that folder, generate Markdown documentation for the orchestrator.

Required files:

README.md
ORCHESTRATOR_OVERVIEW.md
KNOWLEDGE_BASE_USAGE.md
MANIFEST_STRATEGY.md
GENERATOR_TYPES.md
DOCUMENT_SELECTION_RULES.md
OUTPUT_WORKFLOWS.md
INFOGRAPHIC_WORKFLOW.md
WEBSITE_COPY_WORKFLOW.md
USER_GUIDE_WORKFLOW.md
EXECUTIVE_PRESENTATION_WORKFLOW.md
RELEASE_NOTES_WORKFLOW.md
MARKETING_WORKFLOW.md
SUPPORT_WORKFLOW.md
TRAINING_WORKFLOW.md
SALES_ENABLEMENT_WORKFLOW.md
QUALITY_CHECKLIST.md
PROMPT_LIBRARY.md
EXAMPLES.md
ROADMAP.md

The orchestrator should explain:

1. How to read docs/app-info/
2. How to determine which files are relevant for a request
3. How to map user requests to generator types
4. How to create downstream artifacts
5. How to validate outputs against the knowledge base
6. How to avoid hallucinating missing information
7. How to reuse the same knowledge base for many artifact types

Use Markdown only.

Use Mermaid diagrams where helpful.

Use tables where possible.

Do not invent application-specific facts.

If information is missing, document the gap and create a TODO.

This system should support requests like:

- Generate a user guide.
- Create onboarding documentation.
- Write website copy.
- Design an infographic.
- Produce release notes.
- Create a PowerPoint for executives.
- Generate a product launch package.
- Prepare customer demo material.
- Build support documentation.
- Create sales enablement content.

Create the documentation as if another AI will later use it as an operating manual.
```

---

# Recommended Folder Structure

Claude should create:

```text
docs/
└── ai-product-lifecycle/
    ├── README.md
    ├── ORCHESTRATOR_OVERVIEW.md
    ├── KNOWLEDGE_BASE_USAGE.md
    ├── MANIFEST_STRATEGY.md
    ├── GENERATOR_TYPES.md
    ├── DOCUMENT_SELECTION_RULES.md
    ├── OUTPUT_WORKFLOWS.md
    ├── INFOGRAPHIC_WORKFLOW.md
    ├── WEBSITE_COPY_WORKFLOW.md
    ├── USER_GUIDE_WORKFLOW.md
    ├── EXECUTIVE_PRESENTATION_WORKFLOW.md
    ├── RELEASE_NOTES_WORKFLOW.md
    ├── MARKETING_WORKFLOW.md
    ├── SUPPORT_WORKFLOW.md
    ├── TRAINING_WORKFLOW.md
    ├── SALES_ENABLEMENT_WORKFLOW.md
    ├── QUALITY_CHECKLIST.md
    ├── PROMPT_LIBRARY.md
    ├── EXAMPLES.md
    └── ROADMAP.md
```

---

# How the Flow Should Work

## Step 1 — Generate the Knowledge Base

First, run the Application Documentation Skill.

Output:

```text
docs/app-info/
```

This creates the source documentation for the application.

---

## Step 2 — Create a Manifest

Create:

```text
docs/app-info/MANIFEST.md
```

The manifest explains which documents should be used for which type of downstream task.

Example:

| Document | Purpose | Best Used For |
|---|---|---|
| PROJECT_OVERVIEW.md | Explains what the product is | Website, executive decks, brochures |
| FEATURES.md | Lists product capabilities | Sales content, user guides, infographics |
| USERS.md | Defines target users | Onboarding, training, marketing |
| WORKFLOWS.md | Explains operational flows | Infographics, user guides, training |
| ARCHITECTURE.md | Explains system design | Technical docs, diagrams, executive decks |
| UI_LAYOUT.md | Explains interface structure | User guides, onboarding, screenshots |
| ROADMAP.md | Shows planned direction | Executive decks, release planning |
| FAQ.md | Captures common questions | Support docs, website FAQ |

---

## Step 3 — Ask for an Artifact

Example:

```text
Create an infographic explaining how this application works for first-time users.
Use docs/app-info/ as the source of truth.
```

---

## Step 4 — Orchestrator Selects Documents

For an infographic, the orchestrator should read:

```text
docs/app-info/PROJECT_OVERVIEW.md
docs/app-info/FEATURES.md
docs/app-info/USERS.md
docs/app-info/WORKFLOWS.md
docs/app-info/UI_LAYOUT.md
```

---

## Step 5 — Generator Produces Output

The Visual Asset Generator creates:

```text
docs/generated/infographics/
```

Possible outputs:

- infographic brief
- content blocks
- visual hierarchy
- layout instructions
- icon suggestions
- copy for each section
- Canva prompt
- Figma prompt
- image-generation prompt

---

# Example: Infographic Request

## User Request

```text
Create an infographic explaining how the application works for first-time users.
```

## Orchestrator Decision

| Requirement | Selected Docs |
|---|---|
| Explain product | PROJECT_OVERVIEW.md |
| Explain users | USERS.md |
| Explain flow | WORKFLOWS.md |
| Explain features | FEATURES.md |
| Explain UI | UI_LAYOUT.md |

## Output

```text
docs/generated/infographics/first-time-user-workflow.md
```

The output should include:

```text
Title
Audience
Goal
Core message
Sections
Recommended layout
Visual hierarchy
Suggested icons
Short copy blocks
CTA
Design notes
Canva prompt
Figma prompt
Image generation prompt
```

---

# Example Prompt After the System Exists

Once the orchestrator documentation exists, you can ask Claude:

```text
Using docs/app-info/ and docs/ai-product-lifecycle/, create an infographic brief for this application.

The audience is first-time users.

The goal is to explain the workflow in a simple visual format.

Output the result as Markdown under:

docs/generated/infographics/first-time-user-workflow.md
```

---

# Key Principle

The documentation is not the final output.

The documentation is the reusable knowledge layer.

The orchestrator is the routing layer.

The generators are the output layer.

```text
docs/app-info/
        │
        ▼
Orchestrator
        │
        ▼
Specialized Generator
        │
        ▼
Final Artifact
```

This allows the same application knowledge to generate many different artifacts without rewriting context every time.
