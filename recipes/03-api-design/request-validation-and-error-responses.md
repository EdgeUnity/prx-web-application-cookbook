---
id: request-validation-and-error-responses
title: "Request Validation and Error Responses"
category: "API Design"
tags: [api, validation, errors]
security_critical: false
overengineering_risk: medium
---

# Request Validation and Error Responses

**Category:** API Design  
**Use when:** accepting input from browsers, mobile clients, webhooks, public APIs, or admin tools.

## Problem

Invalid inputs must be rejected early, consistently, and safely without exposing internals.

## Do Not Use When

- No external or durable contract is needed.
- Existing API conventions already solve the problem.
- The endpoint shape would add ceremony without reducing risk.

## Simple Default Pattern

Validate at the boundary, return structured user-safe errors, and keep internal diagnostics in logs with a correlation ID.

## Implementation Steps

1. Define schema for body/query/path.
2. Reject unknown or dangerous fields where appropriate.
3. Normalize inputs after validation.
4. Map validation failures to a stable error code.
5. Never return raw exception messages to users.

## Implementation Sketch

```text
{
  "error": {
    "code": "validation_failed",
    "message": "The request is invalid.",
    "fields": {
      "email": "must be a valid email address",
      "quantity": "must be greater than zero"
    },
    "request_id": "req_abc"
  }
}
```

## Security Checklist

- Treat validation as safety, not authorization.
- Avoid reflecting raw input into HTML/JS responses.
- Set size limits before parsing large bodies.

## Testing Checklist

- Test malformed JSON, missing fields, bad types, huge input, unknown fields.
- Test safe error responses for internal exceptions.

## Operational Checklist

- Include request IDs in user-facing errors and logs.
- Track validation failure rates by endpoint.

## Common Mistakes

- Only validating in frontend.
- Throwing raw database errors to clients.
- Silently ignoring invalid fields.
- Using validation schemas as authorization.

## Agent Instructions

- Use the project’s existing validator if one exists; do not add a new validation library without reason.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
