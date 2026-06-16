---
id: external-api-client
title: "External API Client"
category: "External Integrations and Webhooks"
tags: [integrations, api-client, resilience]
security_critical: false
overengineering_risk: high
---

# External API Client

**Category:** External Integrations and Webhooks  
**Use when:** calling vendors or internal services over HTTP/RPC.

## Problem

Scattered API calls lead to inconsistent auth, timeouts, retries, metrics, and error handling.

## Do Not Use When

- There is no external dependency boundary.
- Provider-specific behavior is clearer at a single call site.
- You cannot verify timeouts, retries, idempotency, and authentication.

## Simple Default Pattern

Create one small client wrapper per external API with typed operations, timeouts, error mapping, retries where safe, and metrics.

## Implementation Steps

1. Define app-level operation methods.
2. Configure base URL and auth from config/secrets.
3. Set timeouts.
4. Map provider errors.
5. Add idempotency keys for side-effecting operations.
6. Emit metrics.

## Implementation Sketch

```text
class VendorClient:
  def call(request):
    signed = add_auth(request)
    return http.send(signed, timeout=short, retries=policy)

use_case():
  result = vendor_client.call(payload)
  handle_success_or_known_error(result)
```

## Security Checklist

- Keep provider credentials in secret storage.
- Redact request/response bodies.
- Validate callback/redirect URLs if provider uses them.

## Testing Checklist

- Unit-test using fake transport.
- Sandbox integration test for critical operations.
- Timeout/error mapping tests.

## Operational Checklist

- Monitor provider latency/errors/rate limits.
- Document provider outage behavior and support contact.

## Common Mistakes

- Vendor SDK used directly throughout business logic.
- No timeout.
- Retrying unsafe calls.
- Provider-specific errors leaking to users.

## Agent Instructions

- Do not create a generic provider framework before a second provider exists.

## References

- [Twelve-Factor App](https://12factor.net/)
- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
