---
id: rbac-and-permission-checks
title: "RBAC and Permission Checks"
category: "Authorization and Sessions"
tags: [authorization, rbac, permissions]
security_critical: true
overengineering_risk: high
---

# RBAC and Permission Checks

**Category:** Authorization and Sessions  
**Use when:** users have roles or permissions that control actions.

## Problem

Role checks scattered through controllers become inconsistent and hard to audit.

## Do Not Use When

- The operation has no authenticated user, session, tenant, or object state.
- The framework already provides this control and only needs configuration.
- A simpler explicit check is clearer than a generic policy engine.

## Simple Default Pattern

Centralize policy checks by action and resource. Roles grant permissions; use cases call explicit policy functions.

## Implementation Steps

1. Define actions in business language.
2. Map roles to permissions.
3. Call policy check at use-case boundary.
4. Include resource and actor context.
5. Test matrix of roles/actions.

## Implementation Sketch

```text
def can(actor, action, resource):
    if actor.is_super_admin:
        return True
    if action == "project:update":
        return actor.tenant_id == resource.tenant_id and actor.has("project:update")
    return False

authorize(actor, "project:update", project)
```

## Security Checklist

- Never rely on hidden frontend/admin route checks.
- Check authorization for object and action.
- Apply tenant scope before querying sensitive lists.

## Testing Checklist

- Matrix test for each role/action.
- Forbidden users cannot access object routes.
- List/export/search honor permissions.

## Operational Checklist

- Audit denied high-risk actions.
- Audit role/permission changes.

## Common Mistakes

- Checking only `is_admin` everywhere.
- Permissions not tested.
- Authorization after side effect.
- Background jobs with no actor/tenant context.

## Agent Instructions

- Do not build a generic policy engine unless explicit policy functions are already insufficient.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
