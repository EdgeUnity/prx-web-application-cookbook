---
id: cookie-session
title: "Cookie Session"
category: "Authorization and Sessions"
tags: [sessions, cookies, authentication]
security_critical: true
overengineering_risk: medium
---

# Cookie Session

**Category:** Authorization and Sessions  
**Use when:** browser users need authenticated sessions.

## Problem

Session bugs cause fixation, theft, CSRF exposure, logout failures, and stale access after password/MFA changes.

## Do Not Use When

- The operation has no authenticated user, session, tenant, or object state.
- The framework already provides this control and only needs configuration.
- A simpler explicit check is clearer than a generic policy engine.

## Simple Default Pattern

Use secure HttpOnly cookies, SameSite where appropriate, server-side revocation, session rotation after auth changes, and explicit expiry.

## Implementation Steps

1. Create session after successful login.
2. Set HttpOnly/Secure/SameSite cookie.
3. Store server-side session or revocation state.
4. Rotate session ID after login and privilege changes.
5. Revoke on logout/password/MFA reset.
6. Expose user session inventory if useful.

## Implementation Sketch

```text
Set-Cookie: session=opaque_random_id; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=...
```

## Security Checklist

- Use opaque random session IDs.
- Do not store sensitive session tokens in localStorage for browser apps without explicit threat analysis.
- Rotate session after login/MFA/privilege changes.
- Revoke sessions after password reset.

## Testing Checklist

- Cookie flags set in production.
- Logout invalidates server-side session.
- Session fixation test.
- Password/MFA reset revokes existing sessions.

## Operational Checklist

- Monitor active sessions and anomalous session use.
- Audit login/logout/session revoke.

## Common Mistakes

- Logout only deletes client cookie but leaves server session valid.
- Session not rotated after login.
- Cookie missing Secure/HttpOnly.
- No revocation path for JWT-like sessions.

## Agent Instructions

- Prefer existing session framework primitives over custom token logic.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
