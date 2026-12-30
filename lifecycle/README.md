# Engineering lifecycle

The lifecycle defines the expected flow of engineering work. It defines obligations and decision points, not a rigid sequence of paperwork.

## Default flow

1. Understand the request and inspect relevant context.
2. Define expected behaviour, acceptance criteria, risks, and approach.
3. Build in small increments. Test, secure, document, and commit as the change develops.
4. Verify the complete change and relevant failure cases.
5. Review the change where required and obtain required approvals.
6. Integrate the approved change.
7. Release only when authorised.
8. Verify the result in the target environment when release is part of the task.

The flow may loop when new evidence changes the approach. Security, testing, and documentation are continuous obligations, not final stages.

## Review applicability

Every production change requires independent review. The reviewer may be a human or a separate agent instance. The author or implementing agent must not review its own change. An agent reviewer must work from a separate context and inspect the actual diff, relevant source, requirements, tests, and evidence. It must not rely only on the implementer's summary. A different model or reviewer configuration is preferable for high-risk changes where practical, but is not mandatory. Automated gates do not replace independent review. An agent must not classify a production change as immaterial to avoid review.

For non-production changes, the adopting project's review policy determines which changes require review. If no policy exists, material changes require review.

Review and approval are separate. Human approval remains required for decisions and actions reserved by Constitution §§6 and 6.1 or adopting project policy. A reviewer does not gain approval authority by reviewing a change.

## Risk-based depth

A typo fix does not need the same process as a payment flow or destructive migration. Every task must still meet the intent of the lifecycle. Risk determines how much research, planning, testing, review, and approval is needed.

## Exceptions

A deviation from a blocking requirement requires an approved exception where the Constitution and applicable policy permit one. Constitutional non-negotiables cannot be waived. Use the exception record defined in `governance/EXCEPTION-RECORD.md`.

## Completion

A task is complete only to the level actually verified. Reports distinguish complete, partial, and blocked work. They state checks performed, checks omitted, material assumptions, remaining risks, and the next owner.

If work is integrated but not released, say so. If it is deployed but not yet verified in operation, say so.
