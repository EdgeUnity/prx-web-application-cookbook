---
id: idempotency-keys
title: "Idempotency Keys"
category: "API Design"
tags: [api, idempotency, retries, payments]
security_critical: false
overengineering_risk: medium
---

# Idempotency Keys

**Category:** API Design  
**Use when:** an operation may be retried by clients, browsers, mobile apps, gateways, queues, or workers and duplicate side effects would be harmful.

## Problem

Network timeouts and retries can create duplicate payments, orders, emails, records, or jobs.

## Do Not Use When

- No external or durable contract is needed.
- Existing API conventions already solve the problem.
- The endpoint shape would add ceremony without reducing risk.

## Simple Default Pattern

Require an idempotency key for non-idempotent operations. Store request fingerprint and final response keyed by actor/resource/action/key.

## Implementation Steps

1. Define idempotency scope: user, tenant, endpoint, operation.
2. Require or generate a key.
3. Store request hash and processing status before side effects.
4. Return stored response for exact duplicate.
5. Reject same key with different request body.
6. Expire old keys after a safe retention window.

## Implementation Sketch

```text
def handle_create_order(user, request, idempotency_key):
    scope = f"tenant:{user.tenant_id}:orders:create"
    request_hash = stable_hash(request.body)
    with transaction() as tx:
        row = idempotency.claim(tx, scope, idempotency_key, request_hash)
        if row.completed:
            return row.stored_response
        order = create_order(tx, user, request.data)
        response = OrderResponse.from_model(order)
        idempotency.complete(tx, scope, idempotency_key, 201, response)
        return response
```

## Suggested Data Shape

```sql
CREATE TABLE idempotency_keys (
  scope TEXT NOT NULL,
  key TEXT NOT NULL,
  request_hash TEXT NOT NULL,
  status TEXT NOT NULL,
  response_status INTEGER,
  response_body JSONB,
  created_at TIMESTAMP NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  PRIMARY KEY (scope, key)
);
```

## Security Checklist

- Scope keys by authenticated actor/tenant; do not make keys globally reusable.
- Reject body mismatch for the same key.
- Avoid storing sensitive response bodies unless encrypted or minimized.

## Testing Checklist

- Same key + same body returns one side effect.
- Same key + different body is rejected.
- Concurrent duplicate requests create one side effect.
- Expired key behavior is documented and tested.

## Operational Checklist

- Track duplicate hit rate, key conflicts, and in-progress timeout cleanup.
- Set retention based on retry windows and business risk.

## Common Mistakes

- Key only in memory.
- No unique constraint.
- Idempotent HTTP response but duplicate downstream side effects.
- Key not scoped by tenant/user.

## Agent Instructions

- Do not rely on client good behavior; enforce idempotency in storage.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
