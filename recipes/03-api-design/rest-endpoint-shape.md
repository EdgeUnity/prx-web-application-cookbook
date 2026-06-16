---
id: rest-endpoint-shape
title: "REST Endpoint Shape"
category: "API Design"
tags: [api, rest, http]
security_critical: false
overengineering_risk: low
---

# REST Endpoint Shape

**Category:** API Design  
**Use when:** adding or standardizing HTTP JSON endpoints.

## Problem

Inconsistent endpoint naming, status codes, and response formats make clients brittle and error handling hard.

## Do Not Use When

- No external or durable contract is needed.
- Existing API conventions already solve the problem.
- The endpoint shape would add ceremony without reducing risk.

## Simple Default Pattern

Use resource-oriented URLs, predictable HTTP methods, typed request/response bodies, and a consistent error shape.

## Implementation Steps

1. Name the resource.
2. Pick method based on semantics.
3. Validate request body/query params.
4. Authorize object/action.
5. Return clear status and response body.
6. Document idempotency and pagination if relevant.

## Implementation Sketch

```text
GET    /projects
POST   /projects
GET    /projects/{project_id}
PATCH  /projects/{project_id}
DELETE /projects/{project_id}

{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields are invalid.",
    "fields": {"name": "required"},
    "request_id": "req_123"
  }
}
```

## Security Checklist

- Do object-level authorization for every object route.
- Avoid exposing whether private objects exist when that leaks data.
- Rate-limit expensive endpoints.

## Testing Checklist

- Test success, validation error, unauthorized, forbidden, not-found.
- Test tenant isolation on list and detail endpoints.

## Operational Checklist

- Return/request correlation IDs.
- Log route, status, latency, auth subject, tenant, not full bodies.

## Common Mistakes

- Business logic in controllers.
- Returning stack traces.
- Using POST for everything without semantics.
- List endpoints that ignore auth filters.

## Agent Instructions

- Follow existing response conventions before inventing a new envelope.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
