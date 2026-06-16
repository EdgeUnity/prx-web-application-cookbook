---
id: audit-logging
title: "Audit Logging"
category: "Observability"
tags: [audit, security, admin]
security_critical: true
overengineering_risk: high
---

# Audit Logging

**Category:** Observability  
**Use when:** tracking security-sensitive or business-critical actions.

## Problem

Without audit logs, teams cannot explain who changed what, when, and why.

## Do Not Use When

- The signal is not actionable and has no owner.
- Existing logs, metrics, or traces already answer the operational question.
- Adding instrumentation would expose sensitive data.

## Simple Default Pattern

Record append-only audit events for authentication, authorization changes, admin actions, billing changes, data export/delete, impersonation, and secret/key changes.

## Implementation Steps

1. Define auditable actions.
2. Record actor, action, target, tenant, timestamp, request ID, result, and reason/comment when needed.
3. Avoid sensitive payloads.
4. Protect logs from tampering.
5. Expose review tools with authorization.

## Suggested Data Shape

```sql
CREATE TABLE audit_events (
  id UUID PRIMARY KEY,
  occurred_at TIMESTAMP NOT NULL,
  tenant_id UUID NULL,
  actor_id UUID NULL,
  action TEXT NOT NULL,
  target_type TEXT NOT NULL,
  target_id TEXT NULL,
  result TEXT NOT NULL,
  request_id TEXT NULL,
  metadata JSONB NOT NULL
);
```

## Implementation Sketch

```text
perform_sensitive_action(actor, target):
  require_authorized(actor, target)
  result = change_state(target)
  audit_log.write(
    actor_id=actor.id,
    action="target.changed",
    target_id=target.id,
    request_id=current_request_id()
  )
  return result
```

## Security Checklist

- Audit admin/support impersonation.
- Audit permission/role changes.
- Make audit records append-only for normal app code.
- Restrict audit log access.

## Testing Checklist

- Sensitive actions create audit events.
- Failed and denied attempts are recorded where useful.
- Audit event excludes secrets.

## Operational Checklist

- Retention policy.
- Export/search for investigations.
- Alert on privileged/high-risk events.

## Common Mistakes

- Audit log only in application logs with short retention.
- No target ID.
- Support actions unaudited.
- Audit records editable by admins being audited.

## Agent Instructions

- When adding a dangerous action, add audit logging in the same change.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
