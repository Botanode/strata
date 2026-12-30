# Strata

Strata is an independent engineering standards system for building, changing, reviewing, releasing, and operating software.

It defines how engineering work is governed across different products, languages, frameworks, teams, and AI agent environments. Strata does not own or implement the products that use it.

## Purpose

Strata exists to keep the total cost of software ownership low over the life of a system. It provides a shared foundation for engineering principles, enforceable standards, lifecycle practices, agent guidance, project-specific rules, and quality controls.

Its rules are risk-based. They should prevent serious harm and make engineering decisions visible without turning every task into a checklist or every codebase into the same architecture.

## The six layers

| Layer | Responsibility |
|---|---|
| Constitution | Foundational principles, authority, non-negotiable rules, and system boundaries. |
| Standards | Stable, testable engineering requirements and their rationale. |
| Lifecycle | Workflow, decision points, and completion criteria. |
| Agent skills | Task-specific instructions that help agents apply the standards. |
| Project profiles | Technology, framework, product, and environment-specific requirements. |
| Enforcement and quality gates | Automated checks, review requirements, approval boundaries, exceptions, and evidence. |

These layers remain separate. Each requirement has one authoritative home. Other layers reference it rather than restating or redefining it.

Using a particular agent skill is optional. Applicable Strata requirements are not. Agents remain bound by the Constitution and standards whether or not a skill is loaded.

## Authority

External law and binding obligations take precedence over Strata.

Within Strata, the constitution defines the limits of the system. Standards and project profiles operate within those limits. A more specific project rule may strengthen or adapt a general requirement, but it cannot weaken a non-negotiable rule.

A genuine exception or change to a requirement must use the defined governance process. An agent cannot grant itself authority, approve its own exception, or treat tool access as permission.

## Design principles

- **Independent by design.** Strata has no runtime dependency on a language, product, agent, harness, memory system, or development platform.
- **Interoperable by design.** Other systems may consume versioned standards and profiles through documented formats and adapters.
- **One source of truth.** Requirements are defined once and referenced elsewhere by stable ID.
- **Risk-based depth.** The process scales with impact, reversibility, uncertainty, and likelihood of failure.
- **Evidence over assertion.** Verification claims identify what was checked, how, and what remains unknown.
- **Authority stays explicit.** People and agents may perform independent review within their role. Review does not grant approval authority, and reserved human decisions remain with accountable people.
- **Simple before elaborate.** Strata should only add machinery when a real use case justifies its maintenance cost.

## Repository map

- `constitution/` — foundational authority and non-negotiable rules.
- `standards/` — engineering requirements, grouped by subject.
- `lifecycle/` — workflow and completion requirements.
- `skills/` — task-specific agent instructions.
- `profiles/` — technology and project-specific rules.
- `enforcement/` — quality gates, evidence, exceptions, and integration guidance.
- `governance/` — ownership, change control, versioning, adoption, and exception records.
- `schemas/` — schemas for machine-readable metadata and future integrations.
- `validation/` — consistency checks for Strata content.
- `examples/` — small examples showing how a project adopts Strata.
- `docs/` — architecture and explanatory material.

The structure is a starting boundary, not a commitment to build a large toolchain. Add implementation only when a real consumer needs it.

## Adoption

Projects declare the Strata version they adopt and provide agents with the pinned Strata source. They can pin a version and upgrade deliberately, with a defined route for urgent security or safety changes.

Existing projects adopt incrementally. Gaps are recorded and prioritised by risk. Incremental adoption does not permit a known serious risk to remain unowned.

The initial pilot uses a small core, a thin lifecycle, an exception record, one project profile, always-loaded agent instructions, and implementation and code review skills. It must be tested in real engineering work before the full catalogue is written.

## Current status

Strata is in its foundation phase. The Constitution and initial standards remain drafts. The repository does not claim that the system has been approved or that the pilot has passed.

See [Architecture](docs/ARCHITECTURE.md), [Adoption Guide](docs/ADOPTION.md), [Adoption Templates](templates/), [Governance](governance/README.md), and [Roadmap](ROADMAP.md).

## Contributing

Proposals are welcome. Changes to requirements must explain their purpose, scope, severity, and verification method. Significant changes require independent review. Changes to non-negotiable rules require explicit approval from the designated authority.

See [Contributing](CONTRIBUTING.md).
