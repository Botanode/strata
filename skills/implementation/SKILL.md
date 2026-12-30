---
name: implementation
version: 0.1.0
description: Research, implement, test, and report an engineering change under Strata.
---

# Implementation

Use this skill when implementing or modifying software.

This skill is optional. The always-loaded Strata base instructions and all applicable requirements remain binding without it.

Apply `independent-judgment/SKILL.md` when assessing user claims, proposed approaches, assumptions, or pushback. Do not treat a requested implementation as proof that the proposed solution is correct. Respect the user's decision authority while making material technical risks clear.

## 1. Understand the task

- Read the task and identify the intended outcome.
- Inspect relevant code, tests, documentation, and project rules.
- Identify existing behaviour that must remain unchanged.
- Identify acceptance criteria and relevant failure conditions.
- Confirm the pinned Strata source has been loaded as required by `BASE-INSTRUCTIONS.md`.

For a small, low-risk change, keep this assessment brief.

Requirements: STR-CORE-001, STR-CORE-002.

## 2. Assess the approach

- Prefer the simplest approach that meets the requirements.
- Identify material risks, affected boundaries, and dependencies.
- Avoid unrelated refactoring and speculative abstractions.
- Identify decisions that require human approval.
- State material assumptions that cannot be resolved.

Follow Constitution §6.1 for all agent authority boundaries. Do not restate or narrow its reserved-decision list here. In particular, do not infer permission to add or change a production dependency.

Requirements: STR-CORE-002, STR-CORE-005, STR-CORE-006.

## 3. Implement incrementally

- Make changes that directly support the requested outcome.
- Follow sound project conventions.
- Handle expected errors and invalid states.
- Preserve security, privacy, and data integrity controls.
- Keep changes isolated and reviewable.
- Avoid unrelated changes that make the diff harder to assess.

If new evidence invalidates the approach, reassess before continuing. Escalate decisions that exceed your authority.

Requirements: STR-CORE-002, STR-CORE-003, STR-CORE-005, STR-CORE-006.

## 4. Test and verify

- Run relevant existing tests and checks.
- Add or update tests for changed behaviour.
- Add regression coverage for bug fixes by default.
- Test important failure conditions and edge cases.
- Inspect the final diff.
- Check for accidental changes, debug code, and exposed secrets.

Do not weaken tests or hide failures to obtain a passing result.

If a check cannot be run, record why and what alternative verification was performed.

Requirements: STR-CORE-003, STR-CORE-004, STR-CORE-005, STR-CORE-007.

## 5. Documentation

Correct documentation that the change makes materially incorrect or misleading. Consider other documentation improvements, but do not add them merely to describe every implementation detail.

Requirements: STR-CORE-009.

## 6. Completion report

Report:

- What changed.
- Whether the requested outcome was achieved.
- Tests and checks performed, with results.
- Material checks not performed and why.
- Important assumptions or limitations.
- Remaining risks and decisions.
- Whether the work is complete, partial, or blocked.

Do not claim that work was committed, merged, released, or deployed unless that action occurred and was verified.

Requirement: STR-CORE-008.
