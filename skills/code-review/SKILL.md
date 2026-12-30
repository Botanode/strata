---
name: code-review
version: 0.1.0
description: Review an engineering change for correctness, security, design, and evidence.
---

# Code review

Use this skill when reviewing a proposed or completed engineering change.

This skill is optional. The always-loaded Strata base instructions and all applicable requirements remain binding without it.

Apply `independent-judgment/SKILL.md` when assessing author explanations, review responses, and disagreements. Evaluate evidence and reasoning consistently regardless of who presents them. Do not withdraw a valid finding solely because the author disputes it, and do not retain a finding after its basis has been disproved.

## 1. Establish review context

- Identify the intended behaviour and acceptance criteria.
- Inspect the actual diff.
- Read relevant surrounding code and tests.
- Identify applicable standards and project rules.
- Identify the change's risk and impact.
- Confirm whether review is required under the Lifecycle and project policy.

Every production change requires independent review. The reviewer may be a human or a separate agent instance. The author or implementing agent must not review its own change. An agent reviewer must use a separate context and inspect the actual diff, relevant source, requirements, tests, and evidence rather than relying only on the implementer's summary. A different model or reviewer configuration is preferable for high-risk changes where practical, but is not mandatory. Automated gates do not replace independent review. Do not classify a production change as immaterial to avoid review.

Review is not approval. Human approval remains required for decisions and actions reserved by Constitution §§6 and 6.1 or adopting project policy. A reviewer cannot approve a decision outside their authority.

For non-production changes, apply the adopting project's review policy. If no policy exists, material changes require review.

Requirements: STR-CORE-001, STR-CORE-002, STR-CORE-007.

## 2. Check correctness

Look for:

- Incorrect or incomplete behaviour.
- Broken invariants.
- Unhandled expected failures.
- Invalid state transitions.
- Data loss, corruption, or unintended side effects.
- Concurrency or recovery problems where relevant.
- Unintended changes to existing behaviour.

Consider important failure conditions, not only the successful path.

Requirements: STR-CORE-003, STR-CORE-004.

## 3. Check security and authority

Look for:

- Untrusted input crossing a trust boundary.
- Missing or weakened authentication or authorization.
- Sensitive data exposure.
- Unsafe dependency or permission changes.
- Changes that bypass established controls.
- Destructive or consequential actions without approval.
- Work outside the task's authorised scope.

Use Constitution §6.1 as the authoritative definition of agent authority. Do not infer approval from tool access or credentials.

Requirements: STR-CORE-002, STR-CORE-005.

## 4. Assess design and maintainability

Consider:

- Whether the design solves the actual problem.
- Whether new abstractions or dependencies are justified.
- Whether module responsibilities remain clear.
- Whether contracts and failure behaviour are explicit.
- Whether the change creates avoidable coupling.
- Whether a competent engineer can understand and maintain it.

Do not block based on personal preference or hypothetical future requirements.

A design finding must explain a concrete maintenance cost, risk, or likely consequence.

Requirement: STR-CORE-006.

## 5. Assess testing and verification

Check whether:

- Tests cover the changed behaviour.
- Important failure conditions are tested where relevant.
- Bug fixes include regression coverage or explain an alternative.
- Assertions and meaningful checks remain intact.
- Reported checks were actually performed.
- Important unverified areas are disclosed.

A passing test suite does not prove that the change is correct.

Requirements: STR-CORE-004, STR-CORE-008.

## 6. Assess documentation

Check whether the change makes existing documentation materially incorrect or misleading. Such documentation must be corrected before completion.

Other documentation improvements may be reported as non-blocking suggestions. Do not block merely because optional explanatory text could be added.

Requirement: STR-CORE-009.

## 7. Report findings

Classify findings as:

- **Blocking:** a blocking requirement is violated, or there is a concrete, material consequence that justifies holding the change.
- **Non-blocking:** an issue worth reporting that does not meet the blocking threshold.
- **Informational:** context or an optional improvement suggestion.

Block only when you can identify a violated blocking requirement or a concrete, material consequence. Otherwise report the issue without blocking.

For every blocking finding, provide:

- The affected file, code, or behaviour.
- The relevant requirement or concrete consequence.
- The evidence supporting the finding.
- The change needed to resolve it.

Do not report preferences as defects. Do not block on unrelated existing problems unless the change depends on them or makes them worse.

## 8. Review conclusion

State one of:

- **No blocking findings:** the review found no reason to block the change. This does not replace any required approval.
- **Changes required:** one or more blocking findings remain.
- **Escalation required:** a decision or approval outside the reviewer's authority is needed.

Report the review scope, checks performed, limitations, and remaining risks.

A reviewer does not gain approval authority merely by performing a review.

Requirements: STR-CORE-002, STR-CORE-007, STR-CORE-008.
