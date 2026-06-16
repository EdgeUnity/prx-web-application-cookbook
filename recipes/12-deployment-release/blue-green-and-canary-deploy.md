---
id: blue-green-and-canary-deploy
title: "Blue Green and Canary Deploy"
category: "Deployment and Release"
tags: [deployment, canary, blue-green]
security_critical: false
overengineering_risk: medium
---

# Blue Green and Canary Deploy

**Category:** Deployment and Release  
**Use when:** reducing release risk by shifting traffic gradually or switching between two environments.

## Problem

All-at-once deploys amplify defects. But progressive deploys need compatibility, observability, and rollback planning.

## Do Not Use When

- The change has no production rollout, rollback, or compatibility impact.
- A simpler deploy path already handles the risk.
- The migration or release cannot be safely rolled forward or recovered.

## Simple Default Pattern

Deploy new version without full traffic, run smoke checks, shift small traffic percentage, watch metrics, then continue or rollback.

## Implementation Steps

1. Confirm DB/config compatibility.
2. Deploy green/canary.
3. Run smoke tests.
4. Shift small traffic.
5. Watch golden signals and business metrics.
6. Increase traffic gradually.
7. Finalize or rollback.

## Implementation Sketch

```text
deploy_canary(version):
  deploy(version, traffic=small_percent)
  watch(errors, latency, saturation, business_metrics)
  if healthy: increase_traffic(version)
  else: rollback_traffic(previous_version)
```

## Security Checklist

- Ensure both versions enforce same auth/security policies.
- Do not expose debug endpoints in canary.
- Separate canary data if testing non-production flows.

## Testing Checklist

- Smoke tests target the new version.
- Canary receives expected traffic.
- Rollback works with current schema.

## Operational Checklist

- Define metric thresholds.
- Have fast rollback/traffic shift.
- Keep release owner watching dashboards.

## Common Mistakes

- Canary without metrics.
- Schema incompatible with old version.
- Stateful sessions not compatible.
- Feature flag and traffic rollout confused.

## Agent Instructions

- Do not suggest canary unless the infrastructure supports routing and metrics.

## References

- [AWS Reliability Pillar DR](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)
- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
