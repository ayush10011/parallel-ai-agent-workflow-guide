# Agent Task Template

## Role

Describe the agent role.

Example:

```text
Implementation agent for the auth package.
```

## Scope

List the exact files, folders, modules, or issues the agent owns.

```text
Allowed:
- packages/auth/**

Not allowed:
- packages/shared/**
- lockfiles
- generated files
```

## Task

Describe the work in concrete terms.

```text
Replace legacy session helper calls with SessionService.
Preserve existing behavior.
Update tests in the same package.
```

## Constraints

```text
- Do not change public API names.
- Do not edit shared utilities.
- If shared changes are needed, report them instead of making them.
```

## Verification

```text
Run:
- npm test -- --scope packages/auth
- npm run typecheck -- --scope packages/auth
```

## Return Format

```text
1. Summary
2. Files changed
3. Tests run
4. Risks or blockers
5. Suggested follow-up
```

