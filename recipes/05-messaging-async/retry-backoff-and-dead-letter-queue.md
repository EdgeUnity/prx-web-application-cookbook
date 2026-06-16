---
id: retry-backoff-and-dead-letter-queue
title: "Retry Backoff and Dead Letter Queue"
category: "Messaging and Async Work"
tags: [retry, dlq, resilience]
security_critical: false
overengineering_risk: high
---

# Retry Backoff and Dead Letter Queue

**Category:** Messaging and Async Work  
**Use when:** transient failures are expected: network calls, vendor limits, database deadlocks, message processing.

## Problem

Naive retries create retry storms, duplicate side effects, and hidden poison messages.

## Do Not Use When

- Synchronous code is fast and reliable enough for the user request.
- The operation cannot be made idempotent.
- The team cannot monitor retries, lag, dead letters, or replay.

## Simple Default Pattern

Retry only safe/idempotent operations. Use exponential backoff with jitter, max attempts, and a dead-letter path with alerts.

## Implementation Steps

1. Classify errors as retryable/permanent.
2. Set max attempts.
3. Use backoff with jitter.
4. Make operation idempotent before retrying.
5. Send exhausted messages to DLQ.
6. Create owner workflow for DLQ.

## Implementation Sketch

```text
retry_policy:
  max_attempts: 5
  backoff: exponential
  jitter: true
  retry_on:
    - timeout
    - rate_limited
    - deadlock
  do_not_retry:
    - validation_failed
    - unauthorized
    - not_found
```

## Security Checklist

- Do not retry authentication/authorization failures.
- Avoid logging secrets in failure payloads.
- Protect DLQ viewer because payloads may contain sensitive context.

## Testing Checklist

- Retryable error retries and then succeeds.
- Permanent error does not retry.
- Exhausted retry reaches DLQ.
- Duplicate retry does not duplicate side effects.

## Operational Checklist

- Alert on DLQ growth.
- Dashboard retry counts and age of oldest message.
- Provide replay tooling with safety checks.

## Common Mistakes

- Retrying all exceptions.
- No jitter.
- Retrying non-idempotent payment calls.
- DLQ nobody checks.

## Agent Instructions

- Before adding retry, ensure the operation is idempotent or safe to repeat.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
