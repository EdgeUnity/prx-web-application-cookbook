---
id: break-glass-access
title: "Break Glass Access"
category: "Admin Support and Internal Tools"
tags: [admin, incident-response, security]
security_critical: true
overengineering_risk: high
---

# Break Glass Access

**Category:** Admin Support and Internal Tools  
**Use when:** emergency production access is needed during incidents.

## Problem

Emergency access often becomes permanent privileged access without accountability.

## Do Not Use When

- A normal user workflow can solve the problem safely.
- There is no audit trail, approval, or emergency policy.
- The tool would bypass ordinary authorization without compensating controls.

## Simple Default Pattern

Create highly restricted emergency role activated with approval, MFA, reason, expiry, and enhanced audit/alerting.

## Implementation Steps

1. Define emergency-only permissions.
2. Require approval and MFA.
3. Grant time-limited access.
4. Log every action.
5. Alert security/owners.
6. Review after incident.
7. Revoke automatically.

## Implementation Sketch

```text
request_break_glass(actor, target):
  require_emergency_policy()
  require_strong_auth(actor)
  grant_temporary_access(actor, target, ttl=short)
  notify_security_and_owner()
  audit("break_glass.granted", actor.id, target.id)
```

## Security Checklist

- No standing access if avoidable.
- Separate break-glass credentials from daily accounts.
- Protect audit logs from alteration.
- Require post-incident review.

## Testing Checklist

- Access expires.
- Audit and alerts fire.
- Permissions are limited.
- Revocation works.

## Operational Checklist

- Run periodic access drill.
- Maintain emergency contact list.
- Document allowed use cases.

## Common Mistakes

- Shared admin password.
- No expiry.
- No review.
- Break-glass account used for routine work.

## Agent Instructions

- Do not add global admin bypass flags.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
