---
id: passwordless-magic-link
title: "Passwordless Magic Link"
category: "Identity and Authentication"
tags: [identity, passwordless, email, magic-link]
security_critical: true
overengineering_risk: high
---

# Passwordless Magic Link

**Category:** Identity and Authentication  
**Use when:** authenticating users by emailing a one-time login link.

## Problem

Magic links remove passwords but shift risk to email account security, token leakage, replay, and link forwarding.

## Do Not Use When

- A trusted identity provider already owns this flow.
- The recovery, session, and threat model are not defined.
- You cannot test token/session edge cases safely.

## Simple Default Pattern

Use short-lived, single-use, randomly generated tokens stored hashed server-side. Bind to purpose and optionally device/session context.

## Implementation Steps

1. Generate high-entropy token.
2. Store only hash with user, purpose, expiry, and used_at.
3. Send link over email.
4. On consume, verify hash/expiry/purpose and mark used atomically.
5. Rotate/create session.
6. Audit the event.

## Suggested Data Shape

```sql
CREATE TABLE login_tokens (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  token_hash TEXT NOT NULL UNIQUE,
  purpose TEXT NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  used_at TIMESTAMP NULL,
  created_at TIMESTAMP NOT NULL
);
```

## Implementation Sketch

```text
request_magic_link(email):
  user = find_user_by_email(email)
  if user:
    token = create_one_time_login_token(user.id, short_ttl)
    send_login_link(user.email, token)
  return generic_success()

consume_magic_link(token):
  user = verify_unused_token(token)
  mark_token_used(token)
  create_session(user.id)
```

## Security Checklist

- Make tokens single-use.
- Use short expiry.
- Do not put long-lived sessions directly in the URL.
- Avoid leaking tokens through Referer headers; consume then redirect to clean URL.

## Testing Checklist

- Token can be used once.
- Expired token rejected.
- Wrong purpose rejected.
- Concurrent consumes result in one success.

## Operational Checklist

- Track issuance and failed consume rates.
- Alert on high token request volume.

## Common Mistakes

- Reusable links.
- Token stored plaintext.
- Token in logs.
- No rate limit on email sends.
- Magic link doubles as password reset without purpose separation.

## Agent Instructions

- Do not implement magic links with signed-only tokens unless revocation/single-use is handled.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
