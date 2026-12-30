# Adopting Strata

This guide describes how an independent project consumes Strata without becoming coupled to its implementation.

## 1. Declare the pin

Add a root `STRATA.md`. Record the Strata repository, version, immutable commit, adoption status and project profile path. Pin a commit, not `main`.

## 2. Write the project profile

Create `.strata/profile.md` from `templates/project-profile.md`. Describe the project's actual architecture, technology, correctness requirements, security boundaries, build and verification commands, and authority rules. Link to existing project specifications instead of copying them.

## 3. Connect agent instructions

Put the Strata pilot boundary from `templates/agent-instructions.md` near the top of the root `AGENTS.md` (or equivalent always-loaded instruction file). It must appear before general agent guidance so the existing project authority and pilot status are clear before an agent acts.

Include `.strata/agent-instructions.md` from the repository's always-loaded agent instructions. The integration must verify the exact pinned Strata commit and load the Constitution, core standards, lifecycle and base instructions. Load task skills when supported by the agent environment.

Set `STRATA_ROOT` to the absolute path of the local checkout. Do not silently fall back to a different version.

## 4. Resolve conflicts before claiming adoption

Compare Strata with existing project policies. Record conflicts with exact references, impact, decision owner and resolution. Do not silently weaken either source or assume that a new adoption file overrides established project governance.

The Constitution and initial standards at version 0.1.0 are drafts. During the pilot, use them to identify gaps and evaluate behaviour. Do not represent them as formally approved requirements.

## 5. Validate

Before substantive use, verify:
- The recorded commit exists and matches the local checkout.
- Required Strata source files are readable.
- Project profile links and commands are valid.
- Existing project instructions include the Strata integration.
- Conflicts and gaps are recorded.
- Agents report evidence and do not claim unrun checks passed.

## 6. Operate and update

Keep the project independent. Strata is a governance source, not a runtime dependency. Update the pin deliberately after reviewing the new version and its impact on the project profile and local policies.

Use these adoption states:
- **Pilot:** evaluating the system; draft requirements are not represented as approved.
- **Adopted:** the project owner has accepted a reviewed Strata version and recorded how it applies.
- **Suspended:** adoption is paused because the pinned source, authority or required controls cannot be established.

A project must not claim compliance without evidence against its applicable requirements.
