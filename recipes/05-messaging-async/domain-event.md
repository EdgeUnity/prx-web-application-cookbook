---
id: domain-event
title: "Domain Event"
category: "Messaging and Async Work"
tags: [events, domain, messaging]
security_critical: false
overengineering_risk: high
---

# Domain Event

**Category:** Messaging and Async Work  
**Use when:** something happened in the domain and other parts of the app may react without changing the original use case.

## Problem

Directly calling every side effect from a use case creates tight coupling.

## Do Not Use When

- Synchronous code is fast and reliable enough for the user request.
- The operation cannot be made idempotent.
- The team cannot monitor retries, lag, dead letters, or replay.

## Simple Default Pattern

Record a domain event after a state change. Use explicit event names, versioned payloads, and local handlers or outbox publication.

## Implementation Steps

1. Name event in past tense.
2. Include stable IDs and version.
3. Record event in same transaction as state change when reliability matters.
4. Dispatch to handlers after commit or through outbox.
5. Keep handlers idempotent.

## Implementation Sketch

```text
{
  "id": "evt_123",
  "type": "project.owner_transferred",
  "version": 1,
  "occurred_at": "2026-06-15T20:00:00Z",
  "tenant_id": "tenant_1",
  "data": {
    "project_id": "proj_1",
    "old_owner_id": "user_1",
    "new_owner_id": "user_2"
  }
}
```

## Security Checklist

- Do not include secrets or unnecessary PII in events.
- Scope events by tenant where applicable.
- Authorize event consumers before exposing event-derived data.

## Testing Checklist

- Event emitted once for state change.
- Handler can process duplicate event safely.
- Event schema compatibility test for consumers.

## Operational Checklist

- Track event publish/handler failures.
- Have replay policy and tooling.

## Common Mistakes

- Events named as commands.
- Payload contains whole database row.
- No version.
- Handlers assume exactly-once delivery.

## Agent Instructions

- Use local function calls until decoupling/replay/retry needs justify events.

## References

- [CloudEvents](https://cloudevents.io/)
