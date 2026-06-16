---
id: database-migration
title: "Database Migration"
category: "Data and Persistence"
tags: [database, migrations, schema]
security_critical: false
overengineering_risk: medium
---

# Database Migration

**Category:** Data and Persistence  
**Use when:** changing database schema or data shape.

## Problem

Unsafe migrations lock tables, break running app versions, or lose data.

## Do Not Use When

- A database constraint or single transaction is enough.
- The data is temporary, disposable, and documented as such.
- The abstraction would hide important transaction, locking, or lifecycle behavior.

## Simple Default Pattern

Use forward-only, small migrations. For production tables, use expand/migrate/contract rather than one destructive deploy.

## Implementation Steps

1. Make additive schema changes first.
2. Deploy app code compatible with old and new schema.
3. Backfill in batches if needed.
4. Switch reads/writes.
5. Remove old schema only after verification.

## Implementation Sketch

```text
1. Add nullable column new_name.
2. Deploy code writing both old_name and new_name.
3. Backfill new_name in batches.
4. Deploy code reading new_name.
5. Add NOT NULL/unique constraints safely.
6. Drop old_name later.
```

## Security Checklist

- Do not dump production data into migration logs.
- Preserve row-level/tenant constraints.
- Review migrations that touch identity, auth, billing, or audit tables.

## Testing Checklist

- Run migrations on an empty DB and a production-like snapshot.
- Test rollback or roll-forward path.
- Test app compatibility during mixed versions.

## Operational Checklist

- Estimate lock time.
- Make backfills resumable and rate-limited.
- Monitor migration progress and errors.

## Common Mistakes

- Renaming columns in one deploy with no compatibility window.
- Backfilling millions of rows in one transaction.
- No plan for failed migration.
- Dropping data before verification.

## Agent Instructions

- Do not combine a large schema change with unrelated refactors.

## References

- [Twelve-Factor App](https://12factor.net/)
