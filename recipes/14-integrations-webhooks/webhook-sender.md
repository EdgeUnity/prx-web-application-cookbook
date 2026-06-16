---
id: webhook-sender
title: "Webhook Sender"
category: "External Integrations and Webhooks"
tags: [webhooks, integrations, events]
security_critical: true
overengineering_risk: high
---

# Webhook Sender

**Category:** External Integrations and Webhooks  
**Use when:** notifying external customers/partners about events in your app.

## Problem

Outgoing webhooks need delivery reliability, signing, retries, idempotency, and customer-visible debugging.

## Do Not Use When

- There is no external dependency boundary.
- Provider-specific behavior is clearer at a single call site.
- You cannot verify timeouts, retries, idempotency, and authentication.

## Simple Default Pattern

Persist event delivery attempts, sign payloads, retry with backoff, expose delivery logs, and allow endpoint secret rotation.

## Implementation Steps

1. Define event types and versioned payloads.
2. Store subscription endpoint and signing secret.
3. Create delivery row per event/subscription.
4. Sign raw payload with timestamp.
5. Send with timeout.
6. Retry retryable failures.
7. Record response metadata.

## Implementation Sketch

```text
headers:
  X-Webhook-Timestamp: 2026-06-15T20:00:00Z
  X-Webhook-Signature: v1=<hmac_sha256(secret, timestamp + '.' + raw_body)>
```

## Security Checklist

- Sign payloads.
- Do not include secrets or excessive PII.
- Validate customer endpoint URL to reduce SSRF risk if callbacks are configured.
- Allow secret rotation.

## Testing Checklist

- Signature verifies in example receiver.
- Retry schedule works.
- Permanent failures stop or pause after threshold.
- Duplicate events use stable event ID.

## Operational Checklist

- Dashboard delivery success, failures, latency.
- Customer-facing delivery logs.
- Replay controls with audit.

## Common Mistakes

- No signing.
- No delivery history.
- Infinite retries.
- Payload schema changes without versioning.

## Agent Instructions

- Do not send webhooks inline inside user requests if provider slowness can affect users.

## References

- [CloudEvents](https://cloudevents.io/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
