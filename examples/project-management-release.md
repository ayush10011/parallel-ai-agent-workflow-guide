# Example: Release Project Management With Agents

## Scenario

Prepare a software release while engineering work is still finishing.

## Team

| Agent | Responsibility | Output |
|---|---|---|
| PM Agent | Release checklist and timeline | Readiness board |
| Code Agent | Summarize merged PRs | Change summary |
| QA Agent | Review failing and flaky tests | QA risk list |
| Docs Agent | Draft release notes | Release notes |
| Risk Agent | Find breaking changes | Risk assessment |

## Workflow

1. PM Agent creates the release checklist.
2. Code Agent summarizes changes since the last release tag.
3. QA Agent checks test status and known flakes.
4. Risk Agent identifies breaking changes, migrations, and rollback concerns.
5. Docs Agent drafts release notes from accepted changes.
6. Coordinator produces a go/no-go recommendation.

## Readiness Board

| Area | Owner | Status | Notes |
|---|---|---|---|
| Code freeze | PM Agent | Pending | Waiting on final fixes |
| Regression tests | QA Agent | In progress | Two flaky tests under review |
| Release notes | Docs Agent | Drafting | Needs final PR list |
| Breaking changes | Risk Agent | Complete | One migration required |
| Final approval | Coordinator | Pending | After test pass |

## Final Release Report

```text
Release:
- Version
- Date
- Commit or tag

Changes:
- Features
- Fixes
- Internal changes

Quality:
- Test status
- Known issues
- Rollback plan

Decision:
- Go
- No-go
- Conditional go
```

