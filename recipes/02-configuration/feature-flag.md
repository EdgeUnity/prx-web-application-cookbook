---
id: feature-flag
title: "Feature Flag"
category: "Configuration"
tags: [feature-flags, release, configuration]
security_critical: false
overengineering_risk: low
---

# Feature Flag

**Category:** Configuration  
**Use when:** rolling out behavior gradually, enabling internal testing, or decoupling deploy from release.

## Problem

Feature flags reduce release risk but become permanent branching complexity when unmanaged.

## Do Not Use When

- The value is a secret; use secret management instead.
- The value is not environment-specific or runtime-dependent.
- A flag/config entry has no owner, expiry, or cleanup plan.

## Simple Default Pattern

Use a named flag with owner, expiry/removal date, default state, targeting rule, and telemetry. Keep flag checks close to the behavior they control.

## Implementation Steps

1. Define purpose, owner, and removal date.
2. Choose default off or on based on risk.
3. Add the smallest flag check around the behavior.
4. Log/metric exposure and decisions where helpful.
5. Remove the flag after rollout.

## Implementation Sketch

```text
if flags.enabled("new_checkout_flow", user=user, tenant=tenant):
    return run_new_checkout(request)
return run_old_checkout(request)
```

## Security Checklist

- Do not use client-side flags for authorization or security controls.
- Avoid exposing unreleased feature names containing sensitive information.
- Ensure admin flag changes are audited.

## Testing Checklist

- Test both flag states.
- Test default state when flag service is unavailable.
- Add cleanup ticket/test if using a tracking system.

## Operational Checklist

- Dashboard rollout percentage and error deltas.
- Have a kill-switch path for risky changes.
- Review stale flags regularly.

## Common Mistakes

- Flags with no owner.
- Nested flag spaghetti.
- Authorization implemented as feature flags.
- Dead code kept forever after rollout.

## Agent Instructions

- Do not introduce a flag service for one local boolean unless runtime rollout is needed.
- When adding a flag, also add the cleanup note.

## References

- [Twelve-Factor App](https://12factor.net/)
