---
id: release-checklist
title: "Release Checklist"
category: "Deployment and Release"
tags: [deployment, release, checklist]
security_critical: false
overengineering_risk: low
---

# Release Checklist

**Category:** Deployment and Release  
**Use when:** shipping production changes.

## Problem

Releases fail when deploy, migration, feature flag, monitoring, and rollback details are implicit.

## Do Not Use When

- The change has no production rollout, rollback, or compatibility impact.
- A simpler deploy path already handles the risk.
- The migration or release cannot be safely rolled forward or recovered.

## Simple Default Pattern

Use a short checklist covering build, tests, migrations, config/secrets, flags, monitoring, rollout, and rollback/roll-forward.

## Implementation Steps

1. Confirm tests/lint/typecheck pass.
2. Review migration compatibility.
3. Verify config/secrets present.
4. Set feature flags.
5. Deploy progressively where possible.
6. Run smoke tests.
7. Watch dashboards/logs.
8. Record release notes.

## Implementation Sketch

```text
release():
  verify_tests_and_migrations()
  confirm_owner_and_rollback_plan()
  deploy()
  run_smoke_tests()
  watch_metrics()
  record_outcome()
```

## Security Checklist

- Review changes touching auth, authorization, secrets, payments, admin, exports.
- Ensure new secrets are stored/rotatable.
- Ensure debug flags off in production.

## Testing Checklist

- Smoke test critical flows after deploy.
- Run migration test before deploy.
- Rollback/roll-forward path documented.

## Operational Checklist

- Have release owner.
- Define abort criteria.
- Monitor error/latency/business metrics.
- Communicate high-risk releases.

## Common Mistakes

- No smoke tests.
- Rollback incompatible with DB migration.
- Config missing in production.
- Feature flag stuck on for all users accidentally.

## Agent Instructions

- When a code change requires deployment steps, update release notes/checklist.

## References

- [Twelve-Factor App](https://12factor.net/)
