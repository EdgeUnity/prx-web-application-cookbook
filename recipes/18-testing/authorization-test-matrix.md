---
id: authorization-test-matrix
title: "Authorization Test Matrix"
category: "Testing Patterns"
tags: [testing, authorization, security]
security_critical: true
overengineering_risk: high
---

# Authorization Test Matrix

**Category:** Testing Patterns  
**Use when:** adding or changing roles, permissions, tenant boundaries, admin actions, exports, or object routes.

## Problem

Authorization bugs hide in combinations of roles, resources, tenants, and actions.

## Do Not Use When

- The behavior is already covered by a narrower reliable test.
- A broad test would be slower or flakier than a targeted test.
- There is no stable contract to assert yet.

## Simple Default Pattern

Create a matrix of actor roles vs actions/resources and test allow/deny cases explicitly.

## Implementation Steps

1. List roles.
2. List actions.
3. List resource ownership/tenant states.
4. Mark expected allow/deny.
5. Implement parameterized tests.
6. Include list/search/export/download paths.

## Implementation Sketch

```text
role              action            same_tenant   expected
owner             project:update    yes           allow
member_readonly   project:update    yes           deny
owner             project:update    no            deny
support           project:read      yes           allow_if_ticket
```

## Security Checklist

- Test denial as thoroughly as allowed paths.
- Include cross-tenant tests.
- Include admin/support paths.

## Testing Checklist

- Parameterized allow/deny matrix.
- Forbidden actions do not produce side effects.
- List/search/export exclude unauthorized data.

## Operational Checklist

- Keep matrix near policy code.
- Review when roles change.

## Common Mistakes

- Only testing admin success.
- No cross-tenant tests.
- Frontend-only role tests.
- Export/download endpoints omitted.

## Agent Instructions

- When touching authorization, add or update the matrix in the same change.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
