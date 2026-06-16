---
id: saga-with-compensating-actions
title: "Saga with Compensating Actions"
category: "Messaging and Async Work"
tags: [saga, distributed-transactions, workflow]
security_critical: false
overengineering_risk: high
---

# Saga with Compensating Actions

**Category:** Messaging and Async Work  
**Use when:** one business process spans multiple services/resources and cannot use one database transaction.

## Problem

Distributed workflows fail halfway. Without explicit state and compensation, systems drift into inconsistent states.

## Do Not Use When

- Synchronous code is fast and reliable enough for the user request.
- The operation cannot be made idempotent.
- The team cannot monitor retries, lag, dead letters, or replay.

## Simple Default Pattern

Model the saga as explicit steps with persisted state, idempotent commands, timeouts, and compensating actions.

## Implementation Steps

1. Define success path.
2. Define failure/timeout for each step.
3. Persist saga state.
4. Make each step idempotent.
5. Define compensation for completed steps.
6. Expose operational view.

## Implementation Sketch

```text
saga: create_subscription
steps:
  - reserve_plan
  - create_customer
  - charge_payment
  - activate_subscription
compensations:
  charge_payment: refund_payment
  create_customer: close_customer_record
  reserve_plan: release_reservation
```

## Security Checklist

- Preserve actor/tenant context across steps.
- Do not let compensations bypass authorization/audit.
- Avoid storing payment secrets in saga state.

## Testing Checklist

- Each step success/failure.
- Timeout triggers compensation.
- Replay duplicate command is safe.
- Partial failure is visible and recoverable.

## Operational Checklist

- Dashboard sagas by state and age.
- Manual intervention path for stuck sagas.
- Alert on compensation failures.

## Common Mistakes

- Using saga where one DB transaction would suffice.
- No persisted state.
- No compensation for irreversible actions.
- No idempotency.

## Agent Instructions

- Do not introduce a saga framework for a two-step local transaction.

## References

- [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
