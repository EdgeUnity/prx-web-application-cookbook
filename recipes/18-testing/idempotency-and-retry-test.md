---
id: idempotency-and-retry-test
title: "Idempotency and Retry Test"
category: "Testing Patterns"
tags: [testing, idempotency, retries]
security_critical: false
overengineering_risk: medium
---

# Idempotency and Retry Test

**Category:** Testing Patterns  
**Use when:** testing operations that may be retried: APIs, jobs, webhooks, payments, messages, external calls.

## Problem

Happy-path tests miss duplicate side effects caused by retries, concurrent submissions, and message redelivery.

## Do Not Use When

- The behavior is already covered by a narrower reliable test.
- A broad test would be slower or flakier than a targeted test.
- There is no stable contract to assert yet.

## Simple Default Pattern

Test same request/message/key twice and concurrently. Assert one side effect and stable response.

## Implementation Steps

1. Identify idempotency key/message ID.
2. Run first request.
3. Run duplicate request.
4. Run concurrent duplicates if relevant.
5. Assert one DB row/external call/email/payment.
6. Assert response conflict for same key different body.

## Implementation Sketch

```text
result1 = create_order(key="k1", body=body)
result2 = create_order(key="k1", body=body)
assert result1.order_id == result2.order_id
assert count_orders_for_key("k1") == 1
```

## Security Checklist

- Scope idempotency tests by tenant/user.
- Ensure same key cannot replay another actor's request.

## Testing Checklist

- Same key same body returns same result.
- Same key different body rejected.
- Concurrent duplicate creates one side effect.
- Expired key behavior.

## Operational Checklist

- Track duplicate/ conflict metrics in production.

## Common Mistakes

- Mocking away storage uniqueness.
- No concurrent test.
- Testing response but not side effect count.
- No actor/tenant scope test.

## Agent Instructions

- For every retryable write, add a duplicate test.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
