---
id: state-machine
title: "State Machine"
category: "Pattern Catalog"
tags: [patterns, state-machine, workflow]
security_critical: false
overengineering_risk: high
---

# State Machine

**Category:** Pattern Catalog  
**Use when:** an entity has explicit states and only certain transitions are valid.

## Problem

Scattered status checks lead to impossible states and inconsistent transitions.

## Do Not Use When

- A direct function or simple conditional is clearer.
- There is only one real implementation or state.
- The pattern would hide business behavior behind generic machinery.

## Simple Default Pattern

Define states, transitions, guards, and side effects in one place. Persist current state and transition audit for important workflows.

## Implementation Steps

1. List valid states.
2. List allowed transitions.
3. Define guards/permissions.
4. Implement transition function.
5. Audit important transitions.
6. Test invalid transitions.

## Implementation Sketch

```text
allowed = {
    "draft": {"submit": "pending_review"},
    "pending_review": {"approve": "approved", "reject": "rejected"},
    "approved": {"archive": "archived"},
}

def transition(actor, item, action):
    authorize(actor, f"item:{action}", item)
    next_state = allowed.get(item.state, {}).get(action)
    if not next_state:
        raise InvalidTransition(item.state, action)
    item.state = next_state
```

## Security Checklist

- Authorize transition, not only object access.
- Audit high-risk transitions.
- Avoid allowing users to submit raw target state.

## Testing Checklist

- Every allowed transition.
- Invalid transitions rejected.
- Permission required per transition.
- Concurrent transition behavior.

## Operational Checklist

- Metrics by state and stuck-state age.
- Admin repair path with audit.

## Common Mistakes

- User supplies arbitrary state.
- No invalid transition tests.
- State encoded in many booleans.
- Side effects split across unrelated files.

## Agent Instructions

- Use a table/dict before adding a state-machine framework.

## References

- Project conventions and local implementation patterns.
