# Parallel AI Agent Development Workflow Guide

This repository is a practical guide for running multiple AI agents in parallel during software development. It explains the core operating models, how to coordinate agents safely, how to avoid file conflicts, and how to use parallelism without wasting tokens or compute.

## What This Guide Covers

- Subagents for focused delegated work
- Agent view for monitoring active tasks
- Agent teams for role-based collaboration
- Git worktrees for isolated parallel development
- Batch processing for repetitive large-scale work
- Conflict prevention and resolution
- Monitoring and integration workflows
- Real-world examples for refactoring, project management, and parallel feature development
- Best practices for efficiency, token usage, and resource safety

## Quick Summary

Parallel AI agents are most useful when the work is wide rather than deep.

- Wide work: many independent modules, files, tickets, tests, or repositories.
- Deep work: one tightly connected problem that requires a single coherent reasoning path.

Use parallel agents for wide work. Use one agent for deep work.

## Core Approaches

| Approach | Purpose | Best Used For | Advantages | Limitations |
|---|---|---|---|---|
| Subagents | Delegate focused tasks to separate agents | Research, implementation slices, test debugging, reviews | Faster discovery and execution, clear task boundaries | Can duplicate work if prompts are vague |
| Agent view | Monitor active agents and their progress | Long-running multi-agent sessions | Improves visibility and coordination | Requires disciplined status tracking |
| Agent teams | Assign agents different roles | Larger projects with planning, coding, QA, and docs | Mirrors real engineering teams | Can add coordination overhead |
| Worktrees | Give agents isolated checkouts | Parallel code edits in one repo | Prevents working-directory collisions | Merge conflicts may still happen later |
| Batch processing | Run many similar tasks across chunks | Large refactors, migrations, audits, documentation updates | Excellent throughput | Can burn tokens if chunks are too broad |

## Recommended Workflow

1. Define the objective and success criteria.
2. Identify independent work units.
3. Assign one coordinator agent.
4. Create branches or worktrees for edit-heavy tasks.
5. Give each agent a narrow task, scope, and output format.
6. Monitor progress through an agent view or task board.
7. Collect structured results.
8. Review changes by ownership area.
9. Merge in dependency order.
10. Run targeted tests, then full integration checks.
11. Summarize final changes, risks, and follow-ups.

## Subagents

A subagent is a separate AI worker assigned a specific task while the main coordinator continues working. Subagents should be used for tasks that are independent, bounded, and easy to verify.

### Good Uses

- Map all usages of a deprecated API.
- Update one package or module.
- Investigate a failing test suite.
- Review a specific pull request diff.
- Generate documentation for a known feature.

### Poor Uses

- "Fix the whole app."
- "Refactor everything."
- "Improve the architecture."
- Multiple agents editing the same central file without coordination.

### Example Subagent Prompt

```text
You own packages/auth/** only.

Task:
- Replace legacy session helpers with SessionService.
- Update tests in the same package.
- Do not edit shared utilities.
- If shared changes are needed, report them instead of making them.

Return:
- Summary
- Files changed
- Tests run
- Remaining risks
```

## Agent View

Agent view is the monitoring layer for parallel work. It can be a built-in UI, a markdown board, an issue tracker, or a shared task file.

| Signal | Why It Matters |
|---|---|
| Agent name or role | Identifies ownership |
| Assigned scope | Prevents overlap |
| Status | Shows whether work is blocked or complete |
| Changed files | Helps detect conflicts early |
| Test results | Shows readiness for integration |
| Final output | Captures decisions and risks |

### Suggested Statuses

| Status | Meaning |
|---|---|
| Pending | Assigned but not started |
| Investigating | Reading code and gathering context |
| Implementing | Editing files |
| Verifying | Running tests and checks |
| Blocked | Waiting on input or dependency |
| Complete | Finished with structured output |
| Superseded | Task no longer needed |

## Agent Teams

An agent team uses role specialization. This works well when a project needs planning, implementation, review, testing, and documentation at the same time.

| Role | Responsibility |
|---|---|
| Coordinator | Breaks down work, assigns scope, integrates results |
| Explorer | Answers focused codebase questions |
| Implementer | Makes scoped code changes |
| Reviewer | Looks for bugs, regressions, and missing tests |
| Test Runner | Runs checks and summarizes failures |
| Docs Agent | Updates usage docs, migration notes, or changelogs |
| Project Manager | Tracks progress, blockers, and release readiness |

Agent teams are helpful when responsibilities are distinct. They are wasteful when every agent is asked to reason about the entire codebase.

## Worktrees

A Git worktree is a separate checkout of the same repository. Worktrees allow multiple agents to edit the same project without fighting over one working directory.

```bash
git worktree add ../project-auth-refactor auth-refactor
git worktree add ../project-billing-refactor billing-refactor
git worktree add ../project-ui-refactor ui-refactor
```

### Worktree Strategies

| Strategy | Best For | Notes |
|---|---|---|
| One worktree per agent | Large parallel edits | Safest for production work |
| One worktree per feature | Medium-sized projects | Good balance of isolation and simplicity |
| Shared worktree | Read-only exploration | Risky for parallel edits |
| Temporary worktree | Experiments or migrations | Easy to delete after evaluation |

## Batch Processing

Batch processing means applying the same operation across many independent chunks.

Examples:

- Convert many components from one pattern to another.
- Add missing type annotations across packages.
- Migrate API calls from an old client to a new client.
- Review many tickets or pull requests.
- Generate tests for many services.

### Batch Plan Template

```text
Batch: Convert legacy config access

Chunks:
- packages/auth
- packages/billing
- packages/search
- packages/admin

For each chunk:
- Replace getConfig("x") with config.x.
- Preserve behavior.
- Add or update tests.
- Return changed files and test results.
```

## Coordination Rules

| Area | Rule |
|---|---|
| Scope | Each agent gets a bounded task |
| Files | Each agent owns specific files or directories |
| Dependencies | Shared APIs and types are coordinated centrally |
| Output | Agents return summary, files changed, tests, and risks |
| Integration | Coordinator merges one branch or worktree at a time |
| Verification | Run tests before and after integration |
| Review | High-risk changes get independent review |

## Handling File Conflicts

Conflicts usually happen when agents edit overlapping files or make incompatible assumptions.

### Prevention

- Assign file and directory ownership.
- Use worktrees for edit-heavy tasks.
- Keep tasks small.
- Merge frequently.
- Require changed-file reports.
- Avoid unplanned edits to shared utilities, lockfiles, generated files, and global config.

### Resolution Workflow

1. Identify overlapping files.
2. Compare the intent of each change.
3. Decide the correct final behavior.
4. Merge manually or ask one agent to adapt.
5. Re-run affected tests.
6. Document any architectural decision.

## Real-World Examples

### Large-Scale Code Refactoring

Scenario: migrate from `OldHttpClient` to `NewHttpClient`.

| Agent | Assignment |
|---|---|
| Explorer | Find every `OldHttpClient` usage |
| Backend Agent | Migrate backend services |
| Frontend Agent | Migrate frontend API calls |
| Test Agent | Update mocks and tests |
| Reviewer | Check error handling and retry behavior |
| Test Runner | Run affected suites |

Recommended order:

1. Create a compatibility wrapper.
2. Map call sites.
3. Split migration by package.
4. Merge foundational API changes first.
5. Merge package migrations.
6. Run integration tests.
7. Remove the old client after usage reaches zero.

### Project Management

Scenario: prepare a release.

| Agent | Task |
|---|---|
| PM Agent | Build release checklist |
| Code Agent | Summarize merged PRs since last release |
| QA Agent | Identify failing or flaky tests |
| Docs Agent | Draft release notes |
| Risk Agent | Identify breaking changes |

This is a strong use case because most tasks are read-only and independent.

### Parallel Feature Development

Scenario: build a feature with backend, frontend, tests, and docs.

| Agent | Scope | Output |
|---|---|---|
| Backend Agent | API routes and service logic | Backend branch |
| Frontend Agent | UI and client integration | Frontend branch |
| Test Agent | Unit and integration tests | Test branch |
| Docs Agent | Usage docs | Docs branch |
| Coordinator | API contract and merge order | Final integration |

Define the API contract before parallel work begins.

```ts
type CreateProjectRequest = {
  name: string;
  ownerId: string;
};

type CreateProjectResponse = {
  id: string;
  name: string;
  createdAt: string;
};
```

## Token And Resource Efficiency

Parallelism can waste tokens if every agent reads the whole repository. The coordinator should reduce context for each agent.

| Practice | Benefit |
|---|---|
| Give exact paths | Avoids broad exploration |
| Use read-only explorers first | Reduces implementation mistakes |
| Share summaries instead of logs | Saves context |
| Require structured output | Easier integration |
| Avoid duplicate tasks | Prevents repeated analysis |
| Stop completed agents | Frees resources |
| Batch similar changes | Reuses prompt patterns |

## Best Practices

1. Use one coordinator.
2. Split work by directory, package, feature, or role.
3. Use worktrees for parallel code edits.
4. Use read-only agents before edit agents.
5. Give every agent a clear definition of done.
6. Keep prompts small and specific.
7. Merge shared contracts before dependent work.
8. Run targeted tests per agent.
9. Run integration tests after merging.
10. Watch shared files closely.
11. Preserve human review for architecture, security, data migrations, and product behavior.

## Final Rule

Use parallel agents when the work is wide.

Use a single agent when the work is deep.

