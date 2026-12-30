# Session Protocol

**Version:** 1.0  
**Parent agreement:** [AI Working Agreement](../AI_WORKING_AGREEMENT.md)

## Start: resume from evidence

1. Confirm the target project by repository URL or stable project ID. Never infer the target from a mutable display name alone when ambiguity exists.
2. Read the project's current-state record and roadmap.
3. Read active tasks, relevant domain/architecture records, and recent decisions.
4. Inspect relevant code, configuration, tests, branches, and deployment state when the task depends on them.
5. Compare documented state with actual evidence.
6. Report a concise checkpoint:
   - Current intended outcome
   - Actual implementation state
   - Active milestone and task
   - Verified progress
   - Unverified areas
   - Blockers/dependencies
   - Exact documented next action
   - Any discrepancies requiring a decision

Do not start broad implementation before this checkpoint and scope agreement.

## Decide: define one bounded objective

Before execution, record or confirm:
- Objective
- Reason / requirement reference
- Included scope
- Excluded scope
- Dependencies
- Risks and uncertain assumptions
- Acceptance criteria
- Verification method
- Expected documentation updates

If a critical assumption is uncertain, run a small, time-boxed feasibility test first. Use the result to continue, change approach, or park the work.

## Execute: preserve boundaries

- Work only within the agreed scope.
- Keep changes cohesive and reviewable.
- Preserve existing behavior unless a change is intended and approved.
- Avoid unrelated refactors and opportunistic feature additions.
- If new scope is discovered, capture it as an idea/candidate requirement and ask whether it should replace, follow, or remain outside the current objective.
- Stop at the agreed milestone boundary.

## Verify: report what happened

Run the appropriate tests or reproducible checks. Record:
- Exact checks performed.
- Actual results, including failures.
- Environment/conditions relevant to reproduction.
- Commit SHA, deployment, logs, or other evidence references where available.
- What remains unverified.

A successful build alone does not prove runtime behavior. A successful local test does not prove production deployment. State precisely what each check establishes.

## Reconcile: update the source of truth

Update all affected records:
- Current project state and next action.
- Roadmap and milestone status.
- Task status and dependencies.
- Requirement status, if changed.
- Architecture/domain map, if changed.
- Decision record, if a consequential choice was made.
- Execution log and verification evidence.

Keep the documents mutually consistent. Remove stale "next action" references and link superseded records rather than erasing important history.

Commit the documentation and implementation changes to the canonical project repository when access and permissions allow. Report the commit SHA and changed paths only after successful confirmation.

## Close: leave a clean handoff

The session closeout must state:
1. Objective addressed.
2. Changes made.
3. Verification performed and results.
4. Documentation updated.
5. Commit/deployment references, if any.
6. Remaining issues and blockers.
7. Exact next action.
8. Any user decision needed before continuing.

If the session is interrupted, update the state with the last confirmed checkpoint and clearly label partially completed work.

## New-chat resume instruction

```text
Review the ProjectOS AI Working Agreement.
Target project: [canonical repository URL or stable ID]
Load its current state, roadmap, active task, architecture context, and recent decisions.
Inspect the implementation where necessary and identify documentation/evidence discrepancies.
Resume from the documented next action. First report the checkpoint and proposed bounded scope; then wait for agreement before material changes.
```
