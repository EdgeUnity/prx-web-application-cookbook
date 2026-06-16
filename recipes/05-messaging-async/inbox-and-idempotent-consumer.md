---
id: inbox-and-idempotent-consumer
title: "Inbox and Idempotent Consumer"
category: "Messaging and Async Work"
tags: [inbox, messaging, idempotency, consumer]
security_critical: false
overengineering_risk: high
---

# Inbox and Idempotent Consumer

**Category:** Messaging and Async Work  
**Use when:** consuming messages/events from a broker, webhook, queue, or outbox relay.

## Problem

Most message systems deliver at least once. Consumers must tolerate duplicate and out-of-order messages.

## Do Not Use When

- Synchronous code is fast and reliable enough for the user request.
- The operation cannot be made idempotent.
- The team cannot monitor retries, lag, dead letters, or replay.

## Simple Default Pattern

Store processed message IDs in an inbox table keyed by consumer and message ID. Process inside a transaction where possible.

## Implementation Steps

1. Require stable message ID.
2. Start transaction.
3. Insert inbox row with unique constraint.
4. If duplicate, return success without side effects.
5. Process message.
6. Mark processed.
7. Commit.

## Implementation Sketch

```text
def consume(event):
    with transaction() as tx:
        if inbox.already_processed(tx, "billing_projection", event.id):
            return
        apply_event(tx, event)
        inbox.mark_processed(tx, "billing_projection", event.id)
```

## Suggested Data Shape

```sql
CREATE TABLE inbox_messages (
  consumer_name TEXT NOT NULL,
  message_id TEXT NOT NULL,
  processed_at TIMESTAMP NOT NULL,
  PRIMARY KEY (consumer_name, message_id)
);
```

## Security Checklist

- Authenticate/verify external messages before inserting.
- Do not trust event tenant/user IDs without validation against local state.
- Avoid storing raw sensitive payloads unnecessarily.

## Testing Checklist

- Same message processed twice causes one side effect.
- Concurrent duplicates are handled by unique constraint.
- Malformed message is rejected safely.

## Operational Checklist

- Track duplicate rate, processing latency, failures, and consumer lag.
- Have replay procedure.

## Common Mistakes

- Consumer updates state before marking message in a safe transaction.
- Assuming broker exactly-once semantics eliminates app idempotency.
- No version handling.

## Agent Instructions

- Add a unique constraint; code-only duplicate checks are not enough.

## References

- [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
