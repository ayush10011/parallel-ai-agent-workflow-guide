# Example: Large-Scale Refactor Plan

## Scenario

Migrate a codebase from `OldHttpClient` to `NewHttpClient`.

## Goal

Remove all direct usage of `OldHttpClient` while preserving behavior, error handling, retry behavior, and test coverage.

## Agent Assignments

| Agent | Role | Scope | Output |
|---|---|---|---|
| Coordinator | Owns plan and integration | Whole repo | Merge plan and final report |
| Explorer | Finds call sites | Read-only | Usage inventory |
| Backend Agent | Migrates services | services/** | Branch with backend changes |
| Frontend Agent | Migrates client calls | apps/web/** | Branch with frontend changes |
| Test Agent | Updates mocks and fixtures | tests/** | Branch with test updates |
| Reviewer | Reviews final diff | Read-only | Risk report |

## Step 1: Usage Inventory

```bash
rg "OldHttpClient|from .*old-http|new OldHttpClient"
```

Expected output:

```text
- File path
- Import pattern
- Function or class name
- Risk level
```

## Step 2: Compatibility Wrapper

Create or update a wrapper that maps the new client to the old behavior where needed. This should be coordinator-owned because it affects every agent.

## Step 3: Parallel Migration

Backend Agent:

```text
You own services/**.
Replace OldHttpClient usage with NewHttpClient or the compatibility wrapper.
Do not edit apps/web/** or tests/**.
```

Frontend Agent:

```text
You own apps/web/**.
Replace OldHttpClient usage in browser-facing code.
Do not edit services/** or tests/**.
```

Test Agent:

```text
You own tests/**.
Update mocks and fixtures to support NewHttpClient.
Do not change production code.
```

## Step 4: Integration Order

1. Compatibility wrapper
2. Backend migration
3. Frontend migration
4. Test updates
5. Removal of old imports
6. Final cleanup

## Step 5: Verification

```bash
npm run typecheck
npm test
npm run lint
```

Also run smoke tests around network error handling, retries, cancellation, and timeout behavior.

## Risks

| Risk | Mitigation |
|---|---|
| Different error shape | Add adapter tests |
| Retry behavior changes | Compare old and new retry policies |
| Missing cancellation support | Add request cancellation tests |
| Snapshot churn | Review snapshots manually |
| Shared mock breakage | Assign test mocks to one agent |

