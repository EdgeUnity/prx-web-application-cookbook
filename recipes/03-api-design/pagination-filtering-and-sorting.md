---
id: pagination-filtering-and-sorting
title: "Pagination Filtering and Sorting"
category: "API Design"
tags: [api, pagination, database]
security_critical: false
overengineering_risk: low
---

# Pagination Filtering and Sorting

**Category:** API Design  
**Use when:** returning lists that can grow beyond a small bounded size.

## Problem

Unbounded list endpoints become slow, expensive, and dangerous. Offset pagination may become unstable for large changing datasets.

## Do Not Use When

- No external or durable contract is needed.
- Existing API conventions already solve the problem.
- The endpoint shape would add ceremony without reducing risk.

## Simple Default Pattern

Use cursor pagination for large/changing datasets and offset pagination only for small/admin lists. Whitelist filters and sort keys.

## Implementation Steps

1. Set default and max page sizes.
2. Choose cursor or offset.
3. Whitelist allowed filters/sorts.
4. Apply auth/tenant filters before pagination.
5. Return next cursor and stable ordering.

## Implementation Sketch

```text
GET /projects?limit=50&cursor=eyJjcmVhdGVkX2F0Ijoi..."}
{
  "data": [...],
  "next_cursor": "eyJjcmVhdGVkX2F0Ijoi...}"
}
```

## Security Checklist

- Never allow arbitrary SQL/order expressions from query params.
- Apply tenant and permission filters before counting or paginating.
- Avoid leaking total counts if counts reveal private data.

## Testing Checklist

- Test max limit enforcement.
- Test stable ordering with duplicate timestamps.
- Test tenant/user filters on list endpoints.

## Operational Checklist

- Monitor slow list queries and response sizes.
- Add indexes for common filters/sorts.

## Common Mistakes

- No max limit.
- Sorting by unindexed fields in production.
- Returning all rows for exports through normal list endpoints.
- Count queries that lock or scan huge tables.

## Agent Instructions

- Do not build a generic query language unless product requirements already need it.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
