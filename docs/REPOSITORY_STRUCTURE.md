# Repository structure

This document defines the purpose of each top-level area. The structure should stay small until real content and consumers justify further subdivision.

```text
strata/
├── constitution/       # Foundational principles and non-negotiable rules
├── standards/          # Canonical engineering requirements
├── lifecycle/          # Workflow, decision points, and completion criteria
├── skills/             # Base instructions and task-specific agent skills
├── profiles/           # Technology, framework, and project-specific rules
├── enforcement/        # Quality gates, evidence, exceptions, integrations
├── governance/         # Ownership, change control, versioning, adoption
├── schemas/            # Schemas for metadata and published formats
├── validation/         # Consistency checks for Strata content
├── examples/           # Small, realistic adoption examples
├── docs/               # Architecture and explanatory material
├── CONTRIBUTING.md
├── README.md
└── ROADMAP.md
```

## Directory rules

- A directory owns content only within its stated responsibility.
- Do not copy normative requirements into another directory. Link to the canonical requirement ID.
- Keep explanatory material separate from normative requirements.
- Do not add a directory for a hypothetical future tool.
- Prefer a small number of coherent files over one file per sentence or one large document for unrelated topics.
- Add nested directories when the content has enough volume or distinct ownership to justify them.

## Initial content boundaries

The initial pilot content consists of the Constitution, core standards, thin lifecycle, exception record, one project profile, always-loaded agent instructions, and implementation and code review skills.

The repository layout is not a promise that every directory must be populated immediately.
