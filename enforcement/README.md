# Enforcement and quality gates

This directory defines how Strata requirements are checked and how decisions are evidenced.

Enforcement is layered. No single mechanism is suitable for every requirement.

## Enforcement methods

- **Automated checks:** deterministic rules such as formatting, type checks, dependency policies, secret detection, and required test execution.
- **Review:** assessment by a human or separate agent instance where context and judgement matter. The reviewer must not be the author or implementing agent and must inspect the actual change and evidence independently.
- **Approval:** explicit human or delegated authority for high-risk, production, destructive, or otherwise restricted decisions and actions.
- **Evidence:** records of what was tested, inspected, measured, or left unverified.
- **Exceptions:** bounded and approved deviations where the rule permits them.

## Gate design

Each gate must state:

- Which requirement IDs it checks.
- When it runs.
- What evidence it needs.
- What causes a block.
- Who can resolve a failure.
- How false positives and approved exceptions are handled.

Do not turn every preference into a blocking check. Do not treat a passing scanner or test suite as proof that the whole system is safe.

## Authority

Credentials and technical capability are not approval. Agents and automated checks may act only within explicitly delegated authority. Destructive actions and high-risk changes require the approvals defined by the adopting project.
