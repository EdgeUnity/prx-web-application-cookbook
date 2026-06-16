---
id: cqrs-and-event-sourcing-caution
title: "CQRS and Event Sourcing Caution"
category: "Pattern Catalog"
tags: [patterns, cqrs, event-sourcing]
security_critical: false
overengineering_risk: high
---

# CQRS and Event Sourcing Caution

**Category:** Pattern Catalog  
**Use when:** there is a strong need for separate write/read models, audit/replay, temporal queries, or high-scale projections.

## Problem

CQRS and event sourcing are powerful but can dramatically increase complexity.

## Do Not Use When

- A direct function or simple conditional is clearer.
- There is only one real implementation or state.
- The pattern would hide business behavior behind generic machinery.

## Simple Default Pattern

Use command/query separation first. Use event sourcing only when event history is the system of record and replay/versioning needs are real.

## Implementation Steps

1. Prove simpler CRUD/read-model pattern is insufficient.
2. Define event schemas and versioning.
3. Define aggregate consistency rules.
4. Define projection rebuild path.
5. Make consumers idempotent.
6. Plan operational replay and repair.

## Implementation Sketch

```text
command_handler(command):
  aggregate = load_aggregate(command.id)
  events = aggregate.handle(command)
  append_events(events)

projection_worker():
  for event in event_log.after(checkpoint):
    update_read_model(event)
    save_checkpoint(event.id)
```

## Security Checklist

- Events may contain sensitive history even after current data is deleted; define retention/anonymization.
- Authorize projections and event access.
- Avoid secrets in events.

## Testing Checklist

- Aggregate command emits correct events.
- Projection rebuild from events.
- Event version compatibility.
- Duplicate/out-of-order handling where applicable.

## Operational Checklist

- Replay tooling.
- Projection lag metrics.
- Dead-letter handling.
- Event retention policy.

## Common Mistakes

- Event sourcing for audit log only.
- No projection rebuild.
- No event versioning.
- Deleting events without understanding derived state.

## Agent Instructions

- Do not introduce event sourcing unless the task explicitly requires it or existing architecture uses it.

## References

- [CloudEvents](https://cloudevents.io/)
