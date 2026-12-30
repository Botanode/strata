# Core engineering standards

These requirements are the initial cross-project engineering baseline. They apply to people and agents working under an adopting project's declared Strata version.

The Constitution is the highest internal authority. These requirements implement it and must not weaken it.

## Severity

- **Blocking:** the requirement must be met before the relevant completion, review, or approval point.
- **Judgement:** a reviewer may block when the evidence shows a concrete, material consequence.
- **Non-blocking:** report the issue, but do not block unless it also violates a blocking requirement.

Severity describes enforcement. It does not grant approval authority.

## STR-CORE-001: Define the intended change

| Field | Value |
|---|---|
| ID | `STR-CORE-001` |
| Title | Define the intended change |
| Status | Draft |
| Severity | Blocking |
| Scope | All engineering changes |
| Rationale | Work cannot be verified reliably unless the intended outcome and relevant constraints are understood. |
| Requirement | Before making a material change, understand the requested outcome, relevant existing behaviour, acceptance criteria, and important failure conditions. Keep this proportionate: a small, low-risk change may need only a brief assessment. |
| Verification | The change can be compared with a clear description of its intended outcome and relevant acceptance criteria. |
| References | Constitution §§3, 4.1; Lifecycle. |

## STR-CORE-002: Stay within scope and authority

| Field | Value |
|---|---|
| ID | `STR-CORE-002` |
| Title | Stay within scope and authority |
| Status | Draft |
| Severity | Blocking |
| Scope | All engineering work and consequential actions |
| Rationale | Technical capability and access do not establish permission or decision authority. |
| Requirement | Work must remain within the task's scope and granted authority. Agent authority and reserved decisions are defined by Constitution §6.1 and the adopting project's policies. Agents must not infer authority from tool access, repository permissions, credentials, or the ability to perform an operation. When authority is unclear, stop the affected action and escalate. Continue other safe work where possible. |
| Verification | Compare the work and actions with the task scope, Constitution §6.1, applicable project policy, and recorded approvals. |
| References | Constitution §§6, 6.1; Lifecycle; project authority policy. |

## STR-CORE-003: Preserve correctness

| Field | Value |
|---|---|
| ID | `STR-CORE-003` |
| Title | Preserve correctness |
| Status | Draft |
| Severity | Blocking |
| Scope | Implementation changes |
| Rationale | A change that does not preserve required behaviour can cause defects, data loss, or unsafe system states. |
| Requirement | Implementation must satisfy the intended behaviour and relevant system invariants. Handle expected errors and invalid states deliberately. Validate untrusted input at appropriate boundaries. Do not silently ignore failures or introduce silent data corruption, data loss, or unintended behaviour. |
| Verification | Tests, code inspection, and other relevant checks provide evidence for intended behaviour, invariants, and important failure conditions. |
| References | Constitution §§4.1, 4.2, 4.5; STR-CORE-001; STR-CORE-004; STR-CORE-005. |

## STR-CORE-004: Verify the change

| Field | Value |
|---|---|
| ID | `STR-CORE-004` |
| Title | Verify the change |
| Status | Draft |
| Severity | Blocking |
| Scope | All changes that affect behaviour |
| Rationale | Verification provides evidence that the implementation meets its intended behaviour and relevant failure conditions. |
| Requirement | Verification must be proportionate to risk and impact. Run relevant project checks. Add or update tests for changed behaviour and important failure conditions. A bug fix should normally include a regression test. If a test cannot reasonably be added, record why and the alternative verification performed. Do not weaken assertions, skip tests, or hide failures to obtain a passing result. |
| Verification | Record checks performed, results, material checks omitted, and the reason for omissions. |
| References | Constitution §§4.1, 4.6, 5.2; STR-CORE-003; STR-CORE-008. |

## STR-CORE-005: Protect trust boundaries and sensitive data

| Field | Value |
|---|---|
| ID | `STR-CORE-005` |
| Title | Protect trust boundaries and sensitive data |
| Status | Draft |
| Severity | Blocking |
| Scope | Changes involving security, privacy, external input, or sensitive data |
| Rationale | External and model-produced content can be hostile or incorrect, and sensitive data can be exposed through ordinary development workflows. |
| Requirement | Treat external input as untrusted, including user input, files, third-party responses, stored content, and content produced or interpreted by AI systems. Preserve authentication, authorization, validation, and other security controls. Do not expose secrets or sensitive data in source code, logs, prompts, test fixtures, or reports. Do not weaken a security or privacy control without the required explicit human decision and recorded approval. |
| Verification | Inspect affected trust boundaries, data flows, permissions, secret handling, and relevant security checks. |
| References | Constitution §§4.2, 5.1, 5.3; STR-CORE-002; STR-CORE-003. |

## STR-CORE-006: Keep the design maintainable

| Field | Value |
|---|---|
| ID | `STR-CORE-006` |
| Title | Keep the design maintainable |
| Status | Draft |
| Severity | Judgement |
| Scope | Implementation and design changes |
| Rationale | Unnecessary complexity and unclear boundaries increase the cost and risk of future changes. |
| Requirement | Prefer the simplest design that meets actual requirements. Introduce abstractions, modules, dependencies, and contracts when evidence shows they solve a real problem. Avoid speculative machinery and unrelated cleanup. A competent engineer unfamiliar with the affected module should be able to understand its purpose and main behaviour without excessive explanation. |
| Verification | Review the changed design for unnecessary complexity, unclear responsibilities, avoidable coupling, and concrete maintenance costs. |
| References | Constitution §§3, 4.3, 4.4, 4.8. |

## STR-CORE-007: Review the actual change

| Field | Value |
|---|---|
| ID | `STR-CORE-007` |
| Title | Review the actual change |
| Status | Draft |
| Severity | Blocking |
| Scope | All production changes and material non-production changes, as defined by the Lifecycle and adopting project policy |
| Rationale | Independent review can identify defects, risks, and unsupported assumptions that implementation checks may miss. |
| Requirement | Review the actual diff, intended behaviour, and applicable requirements. Every production change requires independent review. The reviewer may be a human or a separate agent instance. The author or implementing agent must not review its own change. An agent reviewer must inspect the diff, relevant source, requirements, tests, and evidence independently; it must not rely only on the implementer's summary or conclusions. A separate context is required. Using the same model is permitted, but a different model or reviewer configuration is preferable for high-risk work where practical. Automated gates do not replace independent review. Production changes cannot be exempted from review by classifying them as immaterial. For non-production changes, review applicability is determined by project policy; where no policy exists, material changes require review. Human approval remains required for decisions and actions reserved by Constitution §6.1, the high-risk approval rules in §6, or adopting project policy. Review does not itself grant approval authority. A blocking finding must identify a violated blocking requirement or a concrete, material consequence. Otherwise, report the issue without blocking. Do not block on unrelated existing issues unless the change depends on them or makes them worse. |
| Verification | Review findings identify affected code or behaviour, the requirement or consequence, and supporting evidence. Confirm that required independent review and approvals occurred. |
| References | Constitution §§6, 6.1, 7; STR-CORE-002; STR-CORE-004; Lifecycle; project review policy. |

## STR-CORE-008: Report evidence and remaining risk

| Field | Value |
|---|---|
| ID | `STR-CORE-008` |
| Title | Report evidence and remaining risk |
| Status | Draft |
| Severity | Blocking |
| Scope | All engineering work |
| Rationale | Accurate reports allow owners and reviewers to make decisions based on actual outcomes rather than assumptions. |
| Requirement | Report what was completed and what was actually verified. Identify the outcome, important changes, checks and results, material checks omitted and why, assumptions, limitations, remaining risks, and the next owner where work remains. Distinguish complete, partial, and blocked work. Do not claim a change is integrated, released, deployed, or operating successfully unless that outcome has been verified. |
| Verification | Compare the report with the actual diff, tool results, test results, approvals, and operational evidence where applicable. |
| References | Constitution §§4.5, 4.6, 5.2, 5.4; STR-CORE-004; STR-CORE-007. |

## STR-CORE-009: Keep changed documentation accurate

| Field | Value |
|---|---|
| ID | `STR-CORE-009` |
| Title | Keep changed documentation accurate |
| Status | Draft |
| Severity | Blocking |
| Scope | Changes that affect existing documentation or documented behaviour |
| Rationale | Materially incorrect documentation can cause users and maintainers to misunderstand behaviour, interfaces, configuration, or operational requirements. |
| Requirement | Correct documentation that a change makes materially incorrect or misleading before the change is completed. Assess documentation impact when behaviour, interfaces, configuration, architecture, or operations change. Do not invent behaviour, rationale, or verification results. |
| Verification | Check whether the change makes existing documentation materially incorrect or misleading, and confirm that affected content has been corrected. |
| References | Constitution §§4.6, 4.8; STR-CORE-008. |

Optional documentation improvements that do not correct materially incorrect or misleading information are review suggestions, not blocking requirements.
