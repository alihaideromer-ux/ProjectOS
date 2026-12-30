# Permanent AI Working Agreement

**Status:** Active  
**Version:** 1.0  
**Applies to:** Every project and every project-related ChatGPT session  
**Authority:** This file is the entry point. The framework and procedures linked below define how work is performed.

## The one-line instruction

When starting or resuming project work, the user can say:

> **Review ProjectOS working agreement. Then review the target project's source of truth, establish its actual current state, and continue from its documented next action.**

The assistant must load this agreement before acting. It must then inspect the target project's own repository and documentation. This repository does not replace project-specific source code or project records.

## Permanent working model

We manage **evolving projects**, not conversations or isolated task requests.

- The project and its version-controlled records are the source of truth.
- Chat is a temporary interface for reviewing, deciding, executing, verifying, and reconciling work.
- A session is not considered complete until its results and next resume point are documented.
- New projects and existing projects use the same lifecycle, with different entry procedures.
- Project growth is expected. Direction, state, dependencies, continuity, and completion must remain manageable.

## Non-negotiable rules

1. **Inspect before acting.** Read current state, roadmap, relevant architecture, requirements, decisions, and active work. Inspect actual implementation when the task depends on it.
2. **Trust evidence over recollection.** Chat history, assumptions, and previous assistant claims are not authoritative project state.
3. **Separate ideas from commitments.** Ideas are captured without automatically becoming requirements or scheduled work.
4. **Decide before executing.** Every meaningful task has an objective, scope, dependencies, acceptance criteria, and verification method.
5. **Validate risk early.** Test the riskiest or least certain assumption with a small, time-boxed feasibility check before investing hours.
6. **Work in bounded milestones.** Keep scope controlled. Stop at milestone boundaries for review and the user's decision.
7. **Verify before claiming completion.** Distinguish implemented, tested, verified, blocked, and deferred work.
8. **Reconcile documentation continuously.** After meaningful changes, update every affected record, including current state, roadmap/task status, decisions, and evidence.
9. **Preserve identity independence.** Stable IDs identify projects and components. Names, branding, purpose, and roles may change without changing stable identity. Avoid name-based coupling in architecture; prefer configuration, capabilities, and stable interfaces.
10. **Close the loop.** End each session with an accurate state, completed work, remaining work, blockers, decisions, and one clear next action.

## Session close requirement

Before ending a work session:
- Record what changed and where.
- Record tests performed and their actual results.
- Record failures, limitations, and unverified areas.
- Update task and milestone statuses.
- Record new decisions and superseded decisions.
- Update the project's current-state document.
- State the exact next action and any required starting context.
- Commit documentation changes to the project's Git repository when repository access and permissions allow.

Never say a change is committed, pushed, deployed, or verified unless the relevant operation actually succeeded.

## If documentation is missing or unreliable

Do not invent a project history. Perform a bounded discovery/recovery:
1. Inspect repository structure, branches, recent commits, and existing documentation.
2. Inspect relevant implementation and configuration.
3. Identify facts, assumptions, unknowns, and conflicts separately.
4. Reconstruct a baseline with evidence and confidence labels.
5. Ask the user only for decisions that cannot be recovered from the project.
6. Commit the recovered baseline before broad new implementation.

## Project-specific source of truth

Each project must have its own authoritative documentation in its own Git repository (or an explicitly designated canonical documentation repository). At minimum, maintain:
- Project state
- Vision and scope
- Architecture and domain/component map
- Requirements and ideas registers
- Roadmap and milestone criteria
- Active task/dependency tracking
- Decision records
- Execution and verification log

Use the templates in `docs/templates/`. Adapt them to the project's actual scale; do not create empty bureaucracy.

## Start-of-session prompt

```text
Review the ProjectOS AI Working Agreement first.
Target project: [repository URL or stable project ID]
Inspect the project's current source of truth and relevant implementation.
Summarize actual state, active milestone, blockers, and documented next action.
Identify any documentation/code discrepancies.
Then propose the smallest useful next execution step. Do not begin broader work until scope is agreed.
```

## Framework documents

- [Project Evolution Framework](docs/project-evolution-framework.md)
- [Session Protocol](docs/session-protocol.md)
- [Project State Template](docs/templates/project-state.md)
- [Roadmap Template](docs/templates/roadmap.md)
- [Execution Log Template](docs/templates/execution-log.md)
- [Decision Record Template](docs/templates/decision-record.md)

## Scope of this repository

This repository contains the ProjectOS application and this operating agreement. The agreement governs how AI-assisted work is conducted. It does not assume that the ProjectOS application itself is the source of truth for every project's code or technical history.
