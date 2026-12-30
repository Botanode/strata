# Agent skills

Skills provide task-specific operating instructions for AI agents and other automated contributors.

Using a particular skill is optional. Following applicable Strata requirements is not.

An agent working without a skill remains bound by the Constitution, applicable standards, and the adopting project's rules.

The non-negotiable rules and authority limits must be available in the agent's always-loaded context, regardless of which skills are loaded. The adopting environment must provide the pinned Strata source and require the agent to read the Constitution and applicable standards before substantive work.

A skill explains how to carry out a type of work under Strata. It does not define new engineering requirements or grant authority.

## Always-loaded instructions

`BASE-INSTRUCTIONS.md` contains the minimum instructions required for every agent working under Strata. It includes exact copies of Constitution §§5 and 6.1. Those copies must be checked against the pinned Constitution before use.

## Design rules

- Keep the always-loaded instructions small.
- Load detailed skills only when relevant to the task.
- Refer to canonical requirement IDs instead of redefining them.
- Include testing and verification in implementation and review.
- Make authority boundaries and escalation conditions explicit.
- Do not rely on prompt text as the only control for sensitive or irreversible actions.
- Keep skills portable and independent of a particular harness.
- Do not create specialist skills before recurring needs justify their separate workflows.

## Initial skills

The initial pilot contains:

- `implementation/SKILL.md`
- `code-review/SKILL.md`
- `independent-judgment/SKILL.md`

Independent judgement also has a short always-loaded rule in `BASE-INSTRUCTIONS.md`; the detailed skill provides its operating method. Implementation and code review reference it where relevant. Testing and verification are included in implementation and review. Architecture assessment is included in code review.
