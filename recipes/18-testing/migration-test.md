---
id: migration-test
title: "Migration Test"
category: "Testing Patterns"
tags: [testing, migrations, database]
security_critical: false
overengineering_risk: medium
---

# Migration Test

**Category:** Testing Patterns  
**Use when:** schema/data migrations may affect production data.

## Problem

Migrations pass on empty dev databases but fail or lock production-like data.

## Do Not Use When

- The behavior is already covered by a narrower reliable test.
- A broad test would be slower or flakier than a targeted test.
- There is no stable contract to assert yet.

## Simple Default Pattern

Test migrations from previous schema to new schema on both empty and realistic data. Test app compatibility during transitional states.

## Implementation Steps

1. Create fixture for old schema/data.
2. Run migration up.
3. Verify constraints/indexes/data.
4. Run app code against migrated DB.
5. Test backfill idempotency.
6. Test rollback/roll-forward if supported.

## Implementation Sketch

```text
test_migration():
  load_schema_before()
  apply_migration()
  verify_new_code_reads_and_writes()
  run_backfill_on_sample_data()
  verify_contract_step_when applicable
```

## Security Checklist

- Use anonymized production-like data.
- Do not store sensitive production dump in repo.
- Verify auth/tenant constraints remain.

## Testing Checklist

- Empty DB migration.
- Populated DB migration.
- Large-table backfill batch behavior.
- Mixed app/schema compatibility.

## Operational Checklist

- Estimate runtime and locks.
- Monitor migration progress.

## Common Mistakes

- Only testing latest schema.
- No data volume test.
- No rollback/roll-forward plan.
- Backfill not resumable.

## Agent Instructions

- Do not mark migration safe until it has been tested from old state.

## References

- [Twelve-Factor App](https://12factor.net/)
