# Batch Processing Plan Template

## Batch Name

```text
Example: Migrate config access
```

## Objective

```text
Replace legacy config reads with typed config access across all packages.
```

## Chunks

| Chunk | Scope | Agent | Status |
|---|---|---|---|
| 1 | packages/auth | Agent A | Pending |
| 2 | packages/billing | Agent B | Pending |
| 3 | packages/search | Agent C | Pending |
| 4 | packages/admin | Agent D | Pending |

## Shared Rules

```text
- Preserve behavior.
- Update tests in the same package.
- Do not edit shared config implementation.
- Report missing typed config fields.
```

## Per-Chunk Prompt

```text
You own <scope> only.

Task:
- Replace getConfig("x") with config.x where equivalent.
- Preserve runtime behavior.
- Add or update tests if behavior is covered.

Return:
1. Summary
2. Files changed
3. Tests run
4. Missing config fields
5. Risks
```

## Integration Checklist

- [ ] All chunks complete
- [ ] Changed-file reports reviewed
- [ ] Shared config fields handled centrally
- [ ] Targeted tests passed
- [ ] Full test suite passed
- [ ] Documentation updated

