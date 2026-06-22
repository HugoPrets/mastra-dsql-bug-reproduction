# Mastra DSQL Bug: Missing $ prefix on SQL placeholders

## Environment

- `@mastra/dsql`: 1.1.0
- Node.js: 24
- OS: macOS

## Expected behavior

`listThreads({ resourceId: 'some-id' })` executes a valid parameterized PostgreSQL query:

```sql
WHERE "resourceId" = $1
```

## Actual behavior

The query fails because the placeholder is missing the `$` prefix:

```sql
WHERE "resourceId" = 1
```

## Root cause

In `stores/dsql/src/storage/domains/memory/index.ts` lines 233, 241, 265,
the code uses `${paramIndex}` inside a template literal instead of `$${paramIndex}`,
so the `$` is never included in the generated SQL string.

## Steps to reproduce

1. Set up Mastra with `@mastra/dsql` as storage backend
2. Call `listThreads` with a `resourceId` filter
3. Observe PostgreSQL error due to invalid placeholder syntax

## Fix

See linked PR.
