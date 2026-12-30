# Architecture

## 1. Purpose

Strata is a reusable engineering system. It defines principles, requirements, workflows, agent guidance, project-specific rules, and enforcement expectations.

It is not a software framework, agent harness, runtime, memory system, or project management platform. It must remain usable by teams that do not use AI agents.

## 2. System boundaries

Strata owns:

- The engineering constitution and canonical engineering requirements.
- The lifecycle model and governance rules.
- The format and meaning of project profiles.
- Agent skills that explain how to apply Strata requirements.
- Definitions of evidence, quality gates, and exception records.
- Compatibility and versioning rules for its published content.

Strata does not own:

- Product architecture, source code, build systems, or deployment infrastructure of adopting projects.
- A project's technology choices or product priorities.
- Agent execution, model selection, memory, tools, or permissions.
- A universal CI platform or mandatory policy runtime.
- Approval authority that belongs to a project, organisation, or accountable person.

Integrations may read Strata content and apply delegated policy. They must not become hidden sources of engineering requirements.

## 3. The six layers

The six layers are distinct because they answer different questions.

| Layer | Question | Owns |
| --- | --- | --- |
| Constitution | What must always remain true? | Principles, authority, boundaries, non-negotiable rules. |
| Standards | What engineering requirements apply? | Stable requirements, rationale, scope, severity, verification. |
| Lifecycle | How does engineering work move from request to verified outcome? | Workflow, decision points, completion criteria. |
| Agent skills | How should an agent perform a particular kind of task? | Operational instructions and references to requirements. |
| Project profiles | What does applying the system mean in this project or technology? | Concrete choices, local constraints, strengthened requirements. |
| Enforcement and quality gates | How do we check and govern compliance? | Checks, evidence, approvals, exceptions, integration guidance. |

Governance, schemas, examples, and validation support these layers. They do not form additional normative layers.

## 4. Authority and conflict resolution

External law and binding obligations take precedence over Strata.

The constitution sets the limits of the Strata system. Standards and project profiles operate within those limits.

A project-specific rule is normally more authoritative than a general rule when it addresses the same subject with greater context. It may strengthen a requirement or define a justified local implementation. It must not silently weaken a constitutional non-negotiable.

When two requirements appear to conflict:

1. Identify the exact requirements and the behaviour each requires.
2. Check whether the project rule is a valid contextual adaptation or an actual weakening.
3. Check applicable law, contracts, and organisational obligations.
4. Escalate unresolved conflicts to the named decision owner.
5. Record a decision when it changes risk, authority, or future interpretation.

Do not resolve a conflict by silently choosing the easiest interpretation.

## 5. Requirement ownership

Every normative requirement has one authoritative definition and a stable identifier.

A requirement record should include:

- Stable ID.
- Short title.
- Normative statement.
- Purpose and expected outcome.
- Scope and applicability.
- Severity or consequence class.
- Verification or enforcement method.
- Related requirements, where needed.

The requirement's canonical home owns its wording. Skills, profiles, lifecycle documents, and checklists refer to its ID. They may explain how it applies, but must not create a competing version of the rule.

A requirement should be testable where practical. Where judgement is required, the standard must describe the evidence needed to support a finding.

## 6. Content format

Use Markdown as the human-readable source. Use a small, consistent YAML frontmatter block for requirement metadata when individual requirements are introduced.

Do not create a custom policy language or compiler at the start. Add schemas and validation only when there is a real consumer or a recurring consistency problem that justifies them.

The format must remain readable without special tooling. Machine-readable metadata is an aid to indexing and validation, not a replacement for clear normative text.

## 7. Dependency direction

The intended dependency direction is:

```text
Constitution
    |
Standards ---- Project profiles
    |                 |
Lifecycle         Project adoption
    |
Agent skills
    |
Enforcement integrations and quality gates
```

This diagram shows conceptual dependencies, not an execution pipeline. Skills and tools consume requirements. They do not become authorities over them.

Strata content must not depend on a particular agent, harness, language, framework, repository host, or CI provider. Provider-specific integrations belong in adapters or examples and remain optional.

## 8. Enforcement model

Instructions alone are not enforcement.

Use the strongest practical mechanism for each requirement:

- Automated checks for deterministic and machine-detectable rules.
- Independent review by a human or separate agent instance for consequential judgement and high-risk changes. Human approval remains separate and is required where authority rules reserve the decision to a person.
- Access controls and approval workflows for actions requiring authority.
- Recorded evidence for claims that cannot be checked automatically.
- Explicit exceptions for permitted deviations.

A check must have a clear purpose and owner. False positives should be corrected in the check or handled through a defined exception route, not normalised through routine bypasses.

A tool's ability to perform an action does not grant permission to perform it.

## 9. Versioning and adoption

Published Strata content is versioned. Adopting projects declare the version they use and upgrade deliberately.

A project may pin a version, but pinning does not remove the need to respond to urgent security, safety, privacy, or data-integrity changes. Governance must define when urgent updates are required.

Existing projects can adopt incrementally. Each gap needs an owner and risk-based priority. A serious known risk cannot be left unowned merely because adoption is incomplete.

## 10. Deliberate non-goals

The initial system will not include:

- A universal engineering methodology for every team.
- A custom policy language or general-purpose rules engine.
- A mandatory Strata CLI or hosted service.
- A universal project template that dictates product architecture.
- A single agent prompt intended to contain every standard.
- A requirement that adopting projects use a particular tool or technology.

These may be reconsidered only when a concrete use case demonstrates value greater than the ongoing complexity.
