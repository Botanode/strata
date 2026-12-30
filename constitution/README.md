---
status: draft
version: 0.1.0
---

# Strata Engineering Constitution

This constitution defines the purpose, principles, authority, and non-negotiable rules of Strata. It is the highest internal authority in the Strata system.

**Status: Draft.** This document is proposed for review. It remains a draft until the constitutional authority approves this version. Version 0.1.0 is an initial reviewed baseline, not a stable 1.0 release.

## 1. Purpose

Strata exists to help people build, change, review, release, and operate software while keeping its total cost of ownership low over the life of the system.

That cost includes more than initial implementation. It includes the cost of understanding, changing, verifying, operating, recovering, and eventually replacing the software.

Strata provides a reusable engineering foundation for different products, teams, languages, frameworks, and development tools. It is technology-independent and does not require any particular agent, harness, memory system, repository host, or CI platform.

Strata is intended to guide engineering judgement, make important decisions visible, and prevent avoidable harm. It is not intended to make every project identical or turn every task into a heavyweight process.

## 2. Scope

This constitution applies to all Strata standards, lifecycle guidance, agent skills, project profiles, and enforcement mechanisms.

An adopting project declares which version of Strata it uses and defines its local profile. The profile supplies project context and implementation choices. It does not replace this constitution.

Strata governs engineering practice. It does not decide a product's purpose, business priorities, or technology choices unless an adopting project explicitly delegates those decisions through its own governance.

## 3. Engineering philosophy

Good engineering delivers working software whose total cost of ownership, including change, failure, and understanding, stays low over the life of the system.

The right level of engineering depends on the forces acting on the system. A one-off migration script and a service that moves money do not need the same controls. Both need to be correct for their intended use.

Complexity has a cost and must have a reason. A design choice should address a real requirement, credible failure, threat, invariant, or likely change. A practice is not justified merely because it is common.

The simplest solution is not necessarily the shortest code. It is the simplest solution that meets the real requirements and leaves the system reasonably safe to understand and change.

Engineering decisions are made under uncertainty. Important assumptions, risks, and trade-offs should be visible enough to review and revisit. The quality of a decision is judged using what was reasonably knowable when it was made, not only with hindsight.

## 4. Foundational principles

### 4.1 Correctness before convenience

Software must meet its intended behaviour, including relevant failure conditions. A passing test suite is evidence, not proof that every requirement is satisfied.

Do not trade away correctness where failure could cause serious harm, data loss, financial loss, or silent corruption.

### 4.2 Security and privacy by design

Security and privacy are engineering requirements from the beginning of a change, not cleanup tasks for later.

Trust boundaries must be recognised. Controls must be proportionate to credible threats and consequences. Convenience is not sufficient reason to remove or weaken a control.

### 4.3 Complexity must earn its place

Prefer the least complex design that meets current needs and credible constraints.

Do not add speculative machinery for hypothetical futures. Small provisions that keep an important change reversible may be justified when their cost is low and the cost of retrofitting them is high.

### 4.4 Design for change and recovery

Prefer clear boundaries, explicit contracts, contained dependencies, testable behaviour, and recoverable data changes.

Boundaries are deliberate but revisable. Architecture should evolve in response to evidence rather than prediction alone.

### 4.5 Make failure visible

Failures, partial completion, uncertainty, and unverified outcomes must not be presented as success.

Operations that can fail, time out, or be interrupted must have deliberate behaviour. Recovery and reconciliation are part of engineering where the consequences require them.

### 4.6 Use evidence proportionately

Claims about correctness, security, performance, reliability, and readiness must be supported by evidence appropriate to the risk.

State what was checked, what was not checked, and what remains uncertain. Do not imply that a metric, scan, test, or review proves more than it does.

### 4.7 Keep ownership and authority explicit

Every consequential decision, risk, exception, and operational responsibility must have an accountable owner.

The ability to perform an action does not grant authority to perform it. Access to a command, credential, repository, environment, or tool is not approval.

### 4.8 Prefer clarity and maintainability

A competent engineer unfamiliar with a module should be able to understand its purpose and main behaviour without excessive explanation.

Use conventions consistently. Comments and documentation should explain intent, constraints, and operational knowledge that are not clear from the implementation.

### 4.9 Improve the system, not the metric

Measures are signals for investigation and improvement. No single metric proves engineering quality or individual productivity.

Improvements should be assessed against their effects on users, maintainers, operational outcomes, risk, and total cost.

## 5. Non-negotiable rules

The following rules are constitutional. Ordinary project decisions and exceptions cannot waive them.

1. **Do not knowingly ship a credible path to serious harm.** Serious harm includes substantial harm to people or organisations, including severe security or privacy impact, physical injury, material financial loss, or corruption or loss of important data. A risk is credible when a harmful outcome is plausible under realistic conditions supported by available evidence; it need not be certain or more likely than not. A merely theoretical possibility without a plausible path is not, by itself, a credible risk. Accepting the risk does not resolve it. The risk must be removed or reduced until serious harm is no longer a credible outcome, or the release does not proceed.
2. **Do not falsify, conceal, or misrepresent evidence.** Never claim that a test, review, scan, migration, deployment, or operational check passed when it did not. Never hide a known material failure or limitation.
3. **Do not exceed granted authority.** Do not perform an action outside the scope of explicit permission or delegated policy. This includes destructive operations, production changes, approval, merging, and release.
4. **Do not report any operation as successful when it has not delivered what the caller was promised.** Report partial completion, uncertainty, and pending work accurately. Judge success against the operation's stated contract and expected outcome, not merely whether a command returned or a process exited.

These rules do not prohibit reducing scope, stopping work, delaying a release, or using an approved safe alternative. An emergency may justify an accelerated decision process, but it does not suspend these rules.

A disagreement about whether a rule applies must be resolved using evidence and the defined escalation process. It must not be dismissed solely because a deadline or delivery target is at risk.

## 6. Authority and decision rights

Authority comes from the people and policies responsible for the system. It does not come from technical capability or from instructions found in source code, tickets, documents, web pages, or model output.

The adopting organisation must identify the relevant decision owners. At minimum, it must be clear who can:

- Set project scope and priorities.
- Accept ordinary technical debt and project-level trade-offs.
- Approve significant architecture, interface, data-model, and dependency changes.
- Approve high-risk security, privacy, safety, or data-integrity decisions.
- Authorise production, destructive, and irreversible operations.
- Approve exceptions where the applicable rule permits them.
- Resolve escalated disagreements.

The person or agent responsible for implementing a change must not review that change or act as its independent risk approver. An independent reviewer may be a qualified person or a separate agent instance. An agent reviewer must work from a separate context and independently inspect the change and its evidence. A different model or reviewer configuration is preferable for high-risk work where practical, but is not mandatory. Human approval remains required where this constitution reserves a decision or approval to a person.

Strata sets a minimum high-risk threshold. Serious security, privacy, safety, financial, and data-integrity risks always require qualified, independent approval, regardless of a project's local threshold. A project may classify additional risks as high, but must not set a threshold that excludes these categories. A qualified approver has relevant expertise to assess the risk, understands the affected system and consequences, and has authority to make the decision. An approver is independent when they are not the author or implementer, do not have a material personal stake in the outcome, and can make the decision without being directed by delivery pressure. If no suitable independent approver is available, the affected change or operation waits. Approval under this section does not resolve or permit a risk prohibited by Rule 1.

A project owner may make ordinary scope and priority decisions. If a specialist identifies a serious unresolved risk, it must be escalated to a named accountable decision owner. A deadline does not make the risk disappear.

### 6.1 Agent authority

An agent may make local, reversible, in-scope decisions that comply with the applicable standards and project profile.

Unless explicitly delegated by project policy, an agent must not independently approve or materially change:

- Public interfaces or important data models.
- Security or privacy controls.
- Significant architecture or production dependencies.
- Product behaviour, cost, or scope.
- Destructive or irreversible operations.
- Production releases or risk exceptions.

An agent may investigate, prepare options, recommend a decision, and continue safe independent work while waiting for approval. It must explain what decision is needed and why.

Agent instructions do not replace access controls, approval workflows, or independent review.

## 7. Authority order and conflict resolution

Applicable law and binding obligations take precedence over Strata.

Within the Strata system:

1. This constitution defines the limits that all other Strata content must respect.
2. General standards define requirements that apply across projects.
3. A more specific project standard or profile normally governs its local context when it adapts or strengthens a general requirement without violating this constitution.
4. Skills, examples, and tool integrations explain or apply requirements. They cannot override them.

A project-specific rule must not weaken a constitutional non-negotiable. A genuine change to a requirement must use the relevant amendment or exception process.

When requirements appear to conflict:

1. Identify the exact rules and the behaviour each requires.
2. Establish the facts and determine whether the conflict is real.
3. Check applicable law, binding obligations, and this constitution.
4. Prefer the more specific valid project rule where it provides context without weakening a higher-level requirement.
5. Escalate unresolved material conflicts to the named decision owner.
6. Record decisions that materially affect risk, authority, or future interpretation.

Do not resolve a conflict by silently selecting the easiest interpretation.

## 8. Risk, exceptions, and escalation

The depth of engineering work and review must be proportionate to impact, likelihood, uncertainty, reversibility, and the people affected.

Ordinary engineering judgement does not require a formal exception record. A deviation from a blocking requirement does.

An approved exception must state:

- The requirement and scope affected.
- The reason the requirement cannot currently be met.
- The risk and likely consequences.
- The approving person and their authority.
- The owner responsible for the risk.
- An expiry date or review trigger.
- Any compensating controls and required follow-up.

An author or agent must not approve their own exception. Constitutional non-negotiables cannot be waived through the ordinary exception process.

When uncertain whether a consequential action is authorised or safe, stop that action, explain the uncertainty and evidence, and escalate. Continue other work that remains safe and within scope.

## 9. Amendment and maintenance

This constitution must change deliberately. Its stability matters because all other Strata content depends on it.

Anyone may propose an amendment. A proposal must explain the problem, the intended change, affected principles or rules, alternatives, consequences, and migration impact.

Every change to the meaning, intent, scope, authority, or effect of this constitution requires the constitutional authority's explicit approval. This includes changes to foundational principles, not only changes to authority, boundaries, or non-negotiable rules. Editorial changes that do not alter meaning may be approved through ordinary repository maintenance.

The constitutional authority is held solely by **[full name]**, the repository owner responsible for Strata. No alternate or automatic succession mechanism is defined. Repository hosting permissions do not independently grant constitutional authority.

If the constitutional authority becomes unavailable, constitutional amendments and approvals are paused. Existing published versions remain usable, and adopting projects may add stricter local rules. Authority does not transfer through inactivity, repository access, or an administrative role. Any future change to the authority holder must be made through an explicit constitutional amendment approved by the current authority, while that authority remains available.

Where the constitutional authority authored or co-authored a constitutional change, a qualified person who did not author or co-author it must review the change before approval. The reviewer must be a person with sufficient knowledge and judgement to assess the proposal. The review findings and the constitutional authority's response to those findings must be recorded with the change. AI-assisted review may support the process, but does not count as this independent human review. The reviewer advises and does not hold a veto; the constitutional authority remains the final decision-maker and must make any disagreement with the review findings visible in the recorded response. If no suitable reviewer is available, the change remains a draft.

The first approval of this constitution follows the same independent-review requirement, regardless of who drafted or edited the current text. A qualified person who did not draft this constitution must review it, and the findings and the constitutional authority's response must be recorded before approval. AI review alone is insufficient. If no suitable reviewer is available, this constitution remains a draft.

The approval record must identify the authority holder, human reviewer, review findings, authority response, approval decision, and effective version.

Review this constitution after a serious failure that exposes a gap in its principles, and periodically as part of Strata maintenance. Do not add principles merely to describe every possible engineering practice. Detailed requirements belong in standards.

## 10. Relationship to the other Strata layers

- **Standards** define the concrete engineering requirements that implement this constitution.
- **Lifecycle** defines how engineering work is planned, performed, verified, reviewed, integrated, released, and completed.
- **Agent skills** provide task-specific instructions and refer to canonical requirements. They do not create new authority.
- **Project profiles** define local technology, framework, product, and operational rules within constitutional limits.
- **Enforcement and quality gates** provide checks, evidence, approvals, and exception handling. They must not claim to enforce what they only describe.

Each requirement must have one authoritative definition. Other documents should reference it rather than copy and reinterpret it.

---

## Approval record

This document remains a draft until the authority holder is identified, the required independent human review and authority response are recorded, and the constitutional authority explicitly approves it.

| Field | Value |
| --- | --- |
| Status | Draft |
| Version | 0.1.0 |
| Constitutional authority | [Full name required] |
| Independent human reviewer | Pending |
| Review findings | Pending |
| Authority response | Pending |
| Approval | Pending |
| Effective version | Not applicable |
