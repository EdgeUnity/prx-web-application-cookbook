---
id: transactional-email
title: "Transactional Email"
category: "External Integrations and Webhooks"
tags: [email, notifications, identity]
security_critical: true
overengineering_risk: high
---

# Transactional Email

**Category:** External Integrations and Webhooks  
**Use when:** sending account, security, billing, receipt, password reset, or product emails.

## Problem

Emails are side effects with security, privacy, deliverability, retry, and audit concerns.

## Do Not Use When

- There is no external dependency boundary.
- Provider-specific behavior is clearer at a single call site.
- You cannot verify timeouts, retries, idempotency, and authentication.

## Simple Default Pattern

Send through a small email adapter from a background job. Use templates, rate limits, idempotency, and safe content.

## Implementation Steps

1. Define email purpose and transactional/marketing classification.
2. Use template ID and minimal data.
3. Enqueue job with idempotency key.
4. Send through adapter.
5. Record delivery attempt.
6. Handle bounces/complaints for recurring sends.

## Implementation Sketch

```text
send_transactional_email(user, template, data):
  require_allowed_recipient(user.email)
  render_without_sensitive_leakage(template, data)
  email_provider.send(idempotency_key, user.email, rendered)
  audit_or_log_delivery_attempt(user.id, template)
```

## Security Checklist

- Do not include secrets or excessive private data in email.
- Password reset/magic links should be short-lived and single-use.
- Avoid account enumeration through email responses.

## Testing Checklist

- Correct template and variables.
- Idempotency prevents duplicate critical emails.
- Unsafe content escaped.
- Unsubscribe present for non-transactional messages.

## Operational Checklist

- Monitor send failures, bounces, complaints.
- Have provider outage plan.
- Track delivery of security-critical emails.

## Common Mistakes

- Sending email inline in request.
- No idempotency.
- Reset token in logs.
- Marketing email without unsubscribe.

## Agent Instructions

- If email is security-sensitive, add audit and token safety tests.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
