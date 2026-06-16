---
id: object-level-authorization
title: "Object-Level Authorization"
category: "Authorization and Sessions"
tags: [authorization, idor, object-security]
security_critical: true
overengineering_risk: high
---

# Object-Level Authorization

**Category:** Authorization and Sessions  
**Use when:** users access specific records: projects, files, invoices, messages, exports, admin objects.

## Problem

Route-level auth says the user is logged in, but object-level auth decides whether they can access this specific object. Missing checks cause IDOR/BOLA bugs.

## Do Not Use When

- The operation has no authenticated user, session, tenant, or object state.
- The framework already provides this control and only needs configuration.
- A simpler explicit check is clearer than a generic policy engine.

## Simple Default Pattern

Fetch by tenant/user scope or fetch then authorize before returning or mutating. Prefer queries that include tenant/ownership when possible.

## Implementation Steps

1. Identify object and action.
2. Fetch object with tenant/user scope or verify after fetch.
3. Deny before side effect.
4. Apply same logic to list/detail/export/search/download.
5. Test cross-tenant/cross-user access.

## Implementation Sketch

```text
project = projects.get_by_id(project_id)
if not project or project.tenant_id != actor.tenant_id:
    raise NotFound()
authorize(actor, "project:read", project)
return project
```

## Security Checklist

- Avoid distinguishing not-found vs forbidden when that leaks private object existence.
- Check object authorization for downloads and background jobs too.
- Tenant boundaries are not optional.

## Testing Checklist

- User cannot read/update/delete another user's object.
- List/search/export exclude unauthorized objects.
- Signed/private URLs enforce object authorization before issuance.

## Operational Checklist

- Log denied object access with actor/resource IDs, not payloads.
- Alert on repeated cross-tenant access attempts.

## Common Mistakes

- Auth middleware only checks login.
- Object ID guessed from URL.
- Export endpoint bypasses policies.
- Cache key not scoped by user/tenant.

## Agent Instructions

- Before returning any object, ask: why may this actor see this object?

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
