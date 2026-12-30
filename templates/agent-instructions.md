# Strata agent integration

## Strata pilot boundary

Strata is being evaluated as a supplementary engineering governance system. It does not replace this project's existing specifications, authority, review policy, build permissions or task workflow.

Before claiming Strata compliance, verify the pinned Strata version and commit against the local checkout.

The Strata Constitution and core standards are drafts and are not yet approved as authoritative project policy.

Read `STRATA.md` and `.strata/agent-instructions.md` as supplementary guidance. Record unresolved conflicts in `.strata/policies/CONFLICTS.md`. Do not silently override existing project policy.

This file connects the repository's agent instructions to its pinned Strata source. It does not replace existing project instructions.

## Required context

1. Read the repository's `STRATA.md`.
2. Read `.strata/profile.md` and applicable local policies.
3. Resolve `STRATA_ROOT` to an absolute path containing the Strata checkout.
4. Verify that the Strata checkout is at the exact commit recorded in `STRATA.md`.
5. Read `constitution/README.md`, `standards/CORE.md`, `lifecycle/README.md` and `skills/BASE-INSTRUCTIONS.md` from that checkout.
6. Load a task skill when the agent environment supports it: implementation, code-review or independent-judgment.

If the pinned source is unavailable or its commit does not match, do not claim Strata compliance. Report the problem. Continue only work that is safe under the repository's existing instructions.

## Applying Strata

- Apply Strata as a pilot while its Constitution and initial standards remain drafts.
- Follow existing project authority, safety and operational restrictions.
- Do not treat this adoption file, tool access or repository write access as approval authority.
- Do not silently resolve conflicts between Strata and project policy. Record the exact sources and escalate the decision to the project owner.
- Assess claims and proposals independently. Do not agree merely because someone states a position confidently. Update conclusions when evidence or reasoning warrants it. Avoid reflexive disagreement.
- Report completed work, exact verification performed, checks not run, assumptions, conflicts and remaining risks.
