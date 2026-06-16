---
id: transactional-outbox
title: "Transactional Outbox"
category: "Messaging and Async Work"
tags: [outbox, messaging, transactions, events]
security_critical: false
overengineering_risk: high
---

# Transactional Outbox

**Category:** Messaging and Async Work  
**Use when:** a database write and message/event publication must happen as one logical operation.

## Problem

The dual-write problem occurs when the database commit succeeds but message publish fails, or vice versa.

## Do Not Use When

- Synchronous code is fast and reliable enough for the user request.
- The operation cannot be made idempotent.
- The team cannot monitor retries, lag, dead letters, or replay.

## Simple Default Pattern

Write business data and an outbox row in the same database transaction. A relay publishes outbox rows to the broker and marks them published.

## Implementation Steps

1. Create outbox table.
2. Insert event row inside the same transaction as business write.
3. Run relay process polling unpublished rows.
4. Publish message with stable event ID.
5. Mark published or track attempts.
6. Make consumers idempotent.

## Implementation Sketch

```text
with transaction() as tx:
    order = orders.create(tx, data)
    outbox.add(tx, "order.created", {"order_id": order.id})

# relay
for event in outbox.next_unpublished(limit=100):
    broker.publish(event.type, event.payload, message_id=event.id)
    outbox.mark_published(event.id)
```

## Suggested Data Shape

```sql
CREATE TABLE outbox_events (
  id UUID PRIMARY KEY,
  aggregate_type TEXT NOT NULL,
  aggregate_id TEXT NOT NULL,
  event_type TEXT NOT NULL,
  event_version INTEGER NOT NULL,
  payload JSONB NOT NULL,
  created_at TIMESTAMP NOT NULL,
  published_at TIMESTAMP NULL,
  attempts INTEGER NOT NULL DEFAULT 0
);
```

## Security Checklist

- Do not put secrets in outbox payloads.
- Encrypt or minimize sensitive event payloads.
- Ensure relay has least privilege needed to read outbox and publish.

## Testing Checklist

- DB write and outbox insert commit/rollback together.
- Relay retries on temporary broker failure.
- Duplicate publish is safe for consumers.

## Operational Checklist

- Monitor unpublished outbox age, attempts, relay errors.
- Provide replay controls.
- Set retention for published outbox rows.

## Common Mistakes

- Publishing directly inside transaction to external broker.
- No idempotent consumers.
- Deleting failed outbox rows.
- No ordering strategy for dependent events.

## Agent Instructions

- Do not claim exactly-once delivery; design at-least-once with idempotent consumers.

## References

- [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
