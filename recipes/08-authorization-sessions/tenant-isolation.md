---
id: tenant-isolation
title: "Tenant Isolation"
category: "Authorization and Sessions"
tags: [multi-tenancy, authorization, data-isolation]
security_critical: true
overengineering_risk: high
---

# Tenant Isolation

**Category:** Authorization and Sessions  
**Use when:** one app serves multiple organizations, workspaces, customers, or tenants.

## Problem

A single missing tenant filter can leak data across customers.

## Do Not Use When

- The operation has no authenticated user, session, tenant, or object state.
- The framework already provides this control and only needs configuration.
- A simpler explicit check is clearer than a generic policy engine.

## Simple Default Pattern

Carry tenant context explicitly. Include tenant_id in tenant-owned tables, queries, cache keys, jobs, object storage paths, search indexes, audit logs, and metrics.

## Implementation Steps

1. Define tenant resolution from host/path/session/token.
2. Store tenant_id on tenant-owned rows.
3. Require tenant_id in repository methods.
4. Scope cache keys and jobs.
5. Test cross-tenant every critical path.

## Implementation Sketch

```text
cache_key = f"tenant:{tenant_id}:project:{project_id}"
SELECT * FROM projects WHERE tenant_id = :tenant_id AND id = :project_id
s3_key = f"tenants/{tenant_id}/uploads/{file_id}"
```

## Security Checklist

- Tenant ID from request must be validated against authenticated user/session.
- Never trust tenant_id supplied in body without membership check.
- Include tenant scope in search and exports.

## Testing Checklist

- Tenant A cannot access Tenant B detail/list/search/export/download.
- Background jobs preserve tenant context.
- Cache key tests prevent cross-tenant reuse.

## Operational Checklist

- Audit cross-tenant admin actions.
- Monitor denied tenant access attempts.
- Document tenant deletion/export.

## Common Mistakes

- Tenant filter in controller but not repository.
- Shared cache keys.
- Jobs with object ID but no tenant ID.
- Admin query accidentally used in user path.

## Agent Instructions

- Add tenant_id to every new tenant-owned query and test it.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
