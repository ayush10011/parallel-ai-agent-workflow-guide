# Implementation Playbook

This playbook turns the concepts from the main guide into an operating procedure that can be reused on real development projects.

## Phase 1: Decide Whether To Parallelize

Use multiple agents when at least one of these is true:

- The work spans multiple independent modules.
- The task includes research, implementation, and verification.
- Several tests or packages can be checked independently.
- A migration can be split into repeatable chunks.
- Documentation, release planning, and code changes can happen at the same time.

Avoid parallel agents when:

- One file or function is the center of the work.
- The design is still undecided.
- The codebase is too small to justify coordination overhead.
- Every agent would need the same large context.

## Phase 2: Create The Coordination Plan

Define:

- Objective
- Success criteria
- Agent roles
- File ownership
- Branch or worktree ownership
- Test requirements
- Integration order
- Conflict policy

Example:

```text
Objective:
Migrate all packages from OldLogger to StructuredLogger.

Success criteria:
- No OldLogger imports remain.
- All package tests pass.
- Logging fields match the new schema.

Ownership:
- Agent A: packages/api/**
- Agent B: packages/worker/**
- Agent C: packages/web/**
- Reviewer: read-only review of final diffs

Conflict policy:
- Agents must not edit logger core files.
- If core changes are needed, report the requirement to the coordinator.
```

## Phase 3: Prepare Git Isolation

For real code edits, prefer one worktree per branch.

```bash
git fetch origin
git worktree add ../repo-api-logger -b api-logger-migration origin/main
git worktree add ../repo-worker-logger -b worker-logger-migration origin/main
git worktree add ../repo-web-logger -b web-logger-migration origin/main
```

Each agent works in its own directory.

## Phase 4: Assign Tasks

Each agent prompt should include:

- Role
- Scope
- Allowed files
- Disallowed files
- Task
- Test command
- Output format

Example:

```text
Role:
Implementation agent.

Scope:
packages/api/**

Allowed files:
packages/api/**

Do not edit:
packages/logger/**
package-lock.json

Task:
Replace OldLogger usage with StructuredLogger.

Verification:
Run npm test -- --scope packages/api.

Return:
1. Summary
2. Files changed
3. Tests run
4. Any unresolved risks
```

## Phase 5: Monitor Agents

Maintain a task board.

| Agent | Scope | Status | Branch | Notes |
|---|---|---|---|---|
| Agent A | packages/api | Implementing | api-logger-migration | No blockers |
| Agent B | packages/worker | Verifying | worker-logger-migration | One failing test |
| Agent C | packages/web | Pending | web-logger-migration | Waiting on schema |
| Reviewer | final diff | Pending | none | Starts after merge |

## Phase 6: Integrate

Recommended integration order:

1. Shared contracts and types
2. Backend or core implementation
3. Client code
4. Tests
5. Documentation
6. Cleanup

For each branch:

```bash
git checkout integration-branch
git merge feature-branch
npm test
```

If a conflict appears, resolve based on intended behavior, not just the newest change.

## Phase 7: Verify

Run:

- Targeted tests for changed areas
- Full unit test suite
- Integration tests
- Lint and type checks
- Smoke tests for user-facing flows

## Phase 8: Summarize

Final report format:

```text
Summary:
- What changed
- Why it changed

Validation:
- Tests run
- Checks passed

Risks:
- Known limitations
- Follow-up work

Artifacts:
- Branches
- Pull requests
- Updated docs
```

## Common Failure Modes

| Failure | Cause | Fix |
|---|---|---|
| Duplicate investigation | Agents received similar prompts | Assign unique questions |
| Merge conflicts | Overlapping file ownership | Split by directory or use coordinator-owned shared files |
| Token explosion | Prompts too broad | Give exact paths and output limits |
| Inconsistent architecture | Agents invented different designs | Define contracts before implementation |
| Hidden test failures | Only per-agent tests were run | Run integrated test suites after merge |

