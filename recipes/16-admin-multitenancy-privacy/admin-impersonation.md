---
id: admin-impersonation
title: "Admin Impersonation"
category: "Admin Support and Internal Tools"
tags: [admin, impersonation, audit]
security_critical: true
overengineering_risk: high
---

# Admin Impersonation

**Category:** Admin Support and Internal Tools  
**Use when:** support staff need to view or act as a user to debug issues.

## Problem

Impersonation can become invisible account takeover by insiders if not constrained and audited.

## Do Not Use When

- A normal user workflow can solve the problem safely.
- There is no audit trail, approval, or emergency policy.
- The tool would bypass ordinary authorization without compensating controls.

## Simple Default Pattern

Require privileged permission, reason, time limit, visible banner, audit log, and restrictions on dangerous actions.

## Implementation Steps

1. Require explicit permission and fresh auth.
2. Require reason/ticket.
3. Create impersonation session separate from normal admin session.
4. Show banner.
5. Audit all actions.
6. Block high-risk actions unless separately approved.
7. End session automatically.

## Implementation Sketch

```text
start_impersonation(admin, user):
  require_admin_permission(admin, "impersonate")
  require_reason_and_ticket()
  session = create_impersonation_session(admin.id, user.id)
  audit("impersonation.started", session.id)
  return session

stop_impersonation(session):
  close_session(session)
  audit("impersonation.stopped", session.id)
```

## Security Checklist

- Do not allow impersonation of privileged users without extra controls.
- Block password/MFA/secret/payment changes while impersonating unless explicitly required.
- Notify user or tenant where policy requires.

## Testing Checklist

- Impersonation requires permission/reason.
- Actions audited with admin actor and impersonated user.
- Dangerous actions blocked.
- Session expires.

## Operational Checklist

- Review impersonation logs.
- Alert on high-risk impersonation.
- Define support policy.

## Common Mistakes

- Impersonation uses user's real session.
- No audit distinction.
- Support can change credentials as user.
- No timeout.

## Agent Instructions

- Never add support bypasses without audit and permission checks.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
