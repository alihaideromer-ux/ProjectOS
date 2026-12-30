# Project Evolution Framework

**Version:** 1.0  
**Parent agreement:** [AI Working Agreement](../AI_WORKING_AGREEMENT.md)

## 1. Purpose

Provide one repeatable system for managing a project's entire evolution, whether it begins as a new idea, an experiment, an existing codebase, or a mature product.

The framework must remain useful as the project changes scale, name, purpose, architecture, ownership boundaries, and implementation.

## 2. Two entry paths, one lifecycle

### New project
1. Capture the problem, intended outcome, users/consumers, constraints, and unknowns.
2. Assign a stable project ID.
3. Record the initial vision and explicit non-goals.
4. Identify likely domains and architectural assumptions; label assumptions as provisional.
5. Create an initial roadmap with a small first milestone.
6. Define how the first milestone will be verified.
7. Start implementation only after the first objective and boundaries are agreed.

### Existing project
1. Locate the canonical repository and relevant branches/deployments.
2. Inspect the actual tree, recent history, configuration, architecture, and existing records.
3. Identify what exists and classify it as verified, implemented-unverified, broken, incomplete, obsolete, or unknown.
4. Reconcile documentation against implementation.
5. Recover vision, requirements, decisions, and constraints from reliable evidence.
6. Record unresolved questions instead of guessing.
7. Establish a baseline and prioritized roadmap before broad new work.

### Unified lifecycle
**Understand → Model → Decide → Plan → Execute → Verify → Reconcile → Repeat**

## 3. Project management layers

| Layer | Governs | Typical record |
|---|---|---|
| Identity | Stable project identity and mutable attributes | Project registry / state |
| Vision | Intended outcomes, users, constraints, non-goals | Vision |
| Architecture | System boundaries, domains, interfaces, dependencies | Architecture map |
| Portfolio of work | Ideas, requirements, defects, improvements | Registers |
| Direction | Priorities, milestones, acceptance criteria | Roadmap |
| Execution | Tasks, ownership, dependencies, active work | Task tracker |
| Decisions | Chosen direction and rationale | Decision records |
| Evidence | Tests, observations, deployment/commit references | Execution log |
| Continuity | Current state and exact resume point | Project state |

Not every project needs a separate file for every layer. Small projects can combine records; large projects can split them by domain. Preserve the information and clear ownership.

## 4. Ideas, requirements, and committed work

These are distinct states:

- **Idea:** A possibility worth capturing. No delivery commitment.
- **Candidate requirement:** An idea or discovered need being evaluated.
- **Accepted requirement:** A need the project has decided to satisfy.
- **Roadmap item:** Accepted work prioritized into a milestone or future horizon.
- **Active task:** A bounded unit currently being executed.
- **Verified completion:** Acceptance criteria met with recorded evidence.

Promotion between states requires an explicit decision. New ideas must not silently displace committed work.

## 5. Identity independence

### Stable identity
- Assign an immutable, unique project ID that does not encode the current name or purpose (for example, `PRJ-0001`).
- Give important components their own stable IDs where lineage or cross-reference matters (for example, `CMP-0001`).
- Keep IDs opaque and permanent; never recycle them.

### Mutable attributes
Project name, display name, branding, purpose, product role, status, and ownership can change. Record changes with dates and rationale; do not use them as database keys or architectural contracts.

### Technical decoupling
- Keep product-specific labels and settings in configuration.
- Prefer capabilities, contracts, and stable interfaces over checks against product names.
- Avoid embedding a consumer application's identity into reusable engine behavior.
- Separate core capabilities from adapters, integrations, and user-facing applications.
- Track component moves, renames, splits, merges, replacements, and deprecations.

### Lineage
When a component splits, merges, or is replaced, preserve the old ID in history and record the successor relationship. Do not rewrite history as if the old component never existed.

Identity independence does not mean every change is backward-compatible. Breaking changes must be explicit, versioned where appropriate, tested, and documented.

## 6. Roadmap and milestone control

Every milestone must specify:
- Outcome and reason.
- Included scope.
- Explicit exclusions.
- Dependencies and risks.
- Acceptance criteria.
- Verification plan.
- Exit decision: complete, continue, re-scope, or stop.

A milestone is complete only when its criteria are met and evidence is recorded. Stop at milestone boundaries for review; do not automatically expand into the next milestone.

## 7. Task contract

Every active task should include:
- Unique task reference.
- Objective and expected outcome.
- Scope and exclusions.
- Dependencies.
- Acceptance criteria.
- Verification method.
- Status and blocker (if any).
- Related domain, requirement, milestone, and decision references.

Keep tasks small enough to verify. Split tasks that contain unrelated outcomes.

## 8. State and evidence model

Use statuses consistently:
- `proposed`
- `planned`
- `in_progress`
- `blocked`
- `implemented_unverified`
- `verified`
- `deferred`
- `rejected`
- `superseded`

Do not equate implementation with verification. Evidence may include test output, reproducible steps, commit SHA, deployment URL, screenshots, logs, or measured behavior. Record the evidence type and what it actually proves.

## 9. Change and discrepancy management

When implementation and documentation disagree:
1. Identify the exact disagreement.
2. Inspect current implementation and relevant history.
3. Determine whether code, documentation, or both are stale.
4. Ask for a decision if the intended behavior is ambiguous.
5. Update the authoritative record and add evidence.
6. Record consequential architectural changes in the decision log.

Never silently overwrite a previously accepted requirement or decision. Mark it superseded and link the replacement.

## 10. Scaling the framework

Scale documentation with project complexity:
- Small project: a compact state file, roadmap, task list, and log may be enough.
- Growing project: add domain maps, requirement registers, decision records, and milestone plans.
- Large project: split domain documentation, define ownership, add dependency maps, release records, and automated validation.

Do not create documents merely to satisfy a template. Every record must have a clear purpose, owner, update trigger, and canonical location.

## 11. Definition of a healthy project

A new session can determine, from the repository:
- What the project is currently intended to achieve.
- What actually exists.
- What is verified and what is not.
- Which milestone is active.
- What is committed, merely proposed, deferred, or blocked.
- Why important decisions were made.
- What the next bounded action is.
- How to verify that action.

If these cannot be answered, continuity work takes priority over broad implementation.
