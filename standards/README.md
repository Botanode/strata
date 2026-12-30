# Engineering standards

This directory contains the canonical engineering requirements.

Requirements are grouped by subject. Each requirement receives a stable ID that does not change when files are renamed or reorganised.

## Requirement record

Every requirement must use the same fields:

| Field | Meaning |
|---|---|
| ID | Permanent identifier, for example `STR-CORE-001`. |
| Title | Short name. |
| Status | Draft, active, deprecated, or superseded. |
| Severity | Blocking, judgement, or non-blocking. |
| Scope | Where it applies. |
| Rationale | Why the requirement exists. |
| Requirement | The normative statement. |
| Verification | Evidence or check used to assess it. |
| References | Related requirement IDs and authoritative sections. |

Use Markdown as the canonical format. Use a consistent metadata table for each requirement. Do not repeat YAML frontmatter within a document; frontmatter, if used, belongs at the start of the file.

## Initial core

`CORE.md` contains the initial cross-project requirements used by the implementation and code review skills. Its requirements are drafts until approved through Strata governance.

## Planned subject areas

- Correctness and code quality.
- Architecture and design.
- Testing and verification.
- Security and privacy.
- Performance and resource management.
- Reliability and failure handling.
- Dependencies and supply chain.
- Git, review, and change management.
- Documentation and technical knowledge.
- Types and data modelling.
- Data lifecycle and migrations.
- Production operations and release.
- Measurement and continuous improvement.
- AI agent conduct and authority.

This list is a subject map, not a requirement to create every document immediately.

## Rules for standards

- One requirement has one authoritative definition.
- A requirement must have a clear purpose and scope.
- Verification must be proportionate to risk.
- Avoid arbitrary metrics and universal thresholds without evidence.
- Each requirement has one severity classification.
- Explain how conflicts, exceptions, and superseded requirements are handled.
