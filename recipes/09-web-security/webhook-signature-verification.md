---
id: webhook-signature-verification
title: "Webhook Signature Verification"
category: "Web Security Basics"
tags: [webhooks, security, integrations]
security_critical: true
overengineering_risk: medium
---

# Webhook Signature Verification

**Category:** Web Security Basics  
**Use when:** receiving webhooks from payment providers, identity providers, SaaS tools, or partner systems.

## Problem

Webhook endpoints are public and can be spoofed unless requests are authenticated, replay-protected, and idempotent.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Verify provider signature over raw body with timestamp tolerance, reject replays, then process idempotently.

## Implementation Steps

1. Read raw request body.
2. Extract timestamp/signature headers.
3. Verify HMAC/asymmetric signature using correct secret/key.
4. Check timestamp skew.
5. Deduplicate event ID.
6. Process asynchronously if slow.
7. Return 2xx only after safe acceptance.

## Implementation Sketch

```text
def receive_webhook(request):
    raw = request.raw_body
    timestamp = request.header("X-Signature-Timestamp")
    signature = request.header("X-Signature")
    verify_signature(raw, timestamp, signature, webhook_secret)
    event = parse_and_validate(raw)
    enqueue("process_webhook", {"event_id": event.id, "raw": raw}, key=event.id)
    return 204
```

## Security Checklist

- Use raw body, not parsed/re-serialized JSON, for verification.
- Limit timestamp skew.
- Deduplicate by event ID.
- Rotate webhook secrets safely.
- Do not expose webhook endpoint behavior details.

## Testing Checklist

- Invalid signature rejected.
- Old timestamp rejected.
- Duplicate event processed once.
- Secret rotation accepts old/new during transition if intended.

## Operational Checklist

- Monitor invalid signatures, event lag, duplicates, provider retries.
- DLQ failed events with replay controls.

## Common Mistakes

- No signature verification.
- Verifying after JSON parse changes body.
- No idempotency.
- Logging entire webhook with secrets/PII.

## Agent Instructions

- Never add a webhook receiver without signature verification unless the provider truly has no signing; then add compensating controls.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
