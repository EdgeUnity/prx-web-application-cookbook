---
id: password-reset
title: "Password Reset"
category: "Passwords and Secrets"
tags: [password-reset, identity, security]
security_critical: true
overengineering_risk: high
---

# Password Reset

**Category:** Passwords and Secrets  
**Use when:** users need to set a new password after forgetting the old one.

## Problem

Password reset creates an alternate login flow that is often easier to exploit than login itself.

## Do Not Use When

- A managed identity or secret platform already owns this concern.
- The value is not actually secret or credential material.
- There is no owner, rotation, revocation, or recovery path.

## Simple Default Pattern

Use short-lived single-use reset tokens stored hashed, rate-limit requests, avoid account enumeration, and revoke sessions after reset.

## Implementation Steps

1. Accept email/username and return generic response.
2. Generate high-entropy token.
3. Store token hash, user, purpose, expiry, used_at.
4. Email reset link.
5. On consume, verify and atomically mark used.
6. Set new password and revoke sessions.

## Implementation Sketch

```text
request_password_reset(email):
  user = find_user_by_email(email)
  if user:
    token = create_one_time_token(user.id, short_ttl)
    send_reset_link(user.email, token)
  return generic_success()

reset_password(token, new_password):
  user = verify_unused_token(token)
  require_password_policy(new_password)
  user.password_hash = hash_password(new_password)
  revoke_sessions(user.id)
```

## Security Checklist

- Generic outward response for existing/non-existing accounts.
- Token single-use and short-lived.
- Hash token at rest.
- Do not log token URLs.
- Revoke sessions after reset.

## Testing Checklist

- Existing and non-existing account response same.
- Token expiry/single-use.
- Concurrent token use succeeds once.
- Sessions revoked after reset.

## Operational Checklist

- Monitor reset request spikes.
- Alert on many resets for privileged accounts.

## Common Mistakes

- Reusable tokens.
- No session revocation.
- Reset token plaintext in DB/logs.
- No rate limit.

## Agent Instructions

- Do not reuse login magic-link tokens for password reset without purpose separation.

## References

- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
