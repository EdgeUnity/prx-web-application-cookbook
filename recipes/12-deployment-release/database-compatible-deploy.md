---
id: database-compatible-deploy
title: "Database-Compatible Deploy"
category: "Deployment and Release"
tags: [deployment, database, zero-downtime]
security_critical: false
overengineering_risk: medium
---

# Database-Compatible Deploy

**Category:** Deployment and Release  
**Use when:** deploying app changes that depend on schema/data changes.

## Problem

App versions overlap during deploy. If old code and new code do not both work with schema state, deploys break.

## Do Not Use When

- The change has no production rollout, rollback, or compatibility impact.
- A simpler deploy path already handles the risk.
- The migration or release cannot be safely rolled forward or recovered.

## Simple Default Pattern

Use expand/migrate/contract: additive schema, dual-read/write if needed, backfill, switch, then cleanup.

## Implementation Steps

1. Expand schema additively.
2. Deploy code compatible with both schemas.
3. Backfill safely.
4. Switch reads/writes.
5. Verify.
6. Contract old schema later.

## Implementation Sketch

```text
expand:
  add nullable/new column or table
  deploy code that writes old and new shapes
migrate:
  backfill in resumable batches
contract:
  verify no old readers/writers remain
  remove old column or behavior
```

## Security Checklist

- Preserve constraints and authorization filters during dual-write.
- Audit data transformations for sensitive fields.

## Testing Checklist

- Old app against new schema.
- New app against old/transition schema if expected.
- Backfill idempotency.
- Rollback/roll-forward behavior.

## Operational Checklist

- Monitor backfill progress.
- Rate-limit large changes.
- Pause/continue controls.

## Common Mistakes

- Drop/rename in same deploy.
- No compatibility tests.
- Backfill blocks production.
- Rollback plan ignores schema state.

## Agent Instructions

- If a schema change is destructive, split it into multiple PRs/deploys.

## References

- [Twelve-Factor App](https://12factor.net/)
