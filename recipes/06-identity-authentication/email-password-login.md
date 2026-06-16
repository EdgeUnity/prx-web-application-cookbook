---
id: email-password-login
title: "Email Password Login"
category: "Identity and Authentication"
tags: [identity, authentication, passwords]
security_critical: true
overengineering_risk: high
---

# Email Password Login

**Category:** Identity and Authentication  
**Use when:** supporting first-party username/email and password authentication.

## Problem

Password login is familiar but high-risk: credential stuffing, weak passwords, reset abuse, account enumeration, session fixation, and insecure storage.

## Do Not Use When

- A trusted identity provider already owns this flow.
- The recovery, session, and threat model are not defined.
- You cannot test token/session edge cases safely.

## Simple Default Pattern

Use email normalization, breached/common password blocking, slow salted password hashing, rate limiting, MFA/passkey support, secure sessions, and safe account recovery.

## Implementation Steps

1. Normalize email without over-normalizing provider-specific semantics.
2. Validate password length and block compromised/common values.
3. Hash with a modern password hashing function and per-password salt.
4. Rate-limit login attempts.
5. Create a new session after login.
6. Log security events.

## Implementation Sketch

```text
def login(email, password):
    account = accounts.find_by_email(normalize_email(email))
    # Use same outward response for missing account and bad password.
    if not account or not verify_password(password, account.password_hash):
        throttle.record_failure(email)
        raise LoginFailed()
    sessions.rotate_and_create(account.id)
    audit.record(account.id, "login.success")
```

## Security Checklist

- Do not reveal whether an account exists in login errors.
- Rate-limit by account, IP, device, and tenant where appropriate.
- Rotate session ID after successful login.
- Support MFA/passkey for higher-risk accounts.

## Testing Checklist

- Bad email/password same visible error.
- Rate limiting triggers.
- Password hash verify and rehash upgrade path.
- Session rotates after login.

## Operational Checklist

- Monitor failed login spikes and credential stuffing signals.
- Log auth events without passwords or tokens.

## Common Mistakes

- Plain/fast password hashes.
- Password composition rules that encourage predictable passwords.
- No rate limits.
- Logging submitted passwords.
- No account recovery threat model.

## Agent Instructions

- Prefer existing auth framework/library for password hashing/session primitives; do not write crypto yourself.

## References

- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
