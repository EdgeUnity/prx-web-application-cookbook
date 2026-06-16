---
id: controller-service-repository
title: "Controller Service Repository"
category: "Architecture"
tags: [architecture, api, persistence]
security_critical: false
overengineering_risk: high
---

# Controller Service Repository

**Category:** Architecture  
**Use when:** building typical CRUD-style HTTP endpoints with domain logic and database access.

## Problem

Controllers become unreadable when they parse requests, enforce policy, run business logic, perform database operations, and shape responses.

## Do Not Use When

- A local function or module is clearer than a new layer.
- There is only one call site and no real boundary to protect.
- The pattern would make control flow harder to follow.

## Simple Default Pattern

Controller handles HTTP concerns. Service/use-case handles business action. Repository handles persistence. Do not add interfaces unless there are real alternative implementations.

## Implementation Steps

1. Parse and validate request in controller.
2. Authorize before invoking the service or inside the service with explicit context.
3. Call one use-case function.
4. Wrap persistence in a repository or direct data-access module.
5. Map result to HTTP response.

## Implementation Sketch

```text
def create_project_route(request):
    user = require_user(request)
    data = validate(CreateProjectRequest, request.json)
    project = create_project(user=user, data=data)
    return json_response(ProjectResponse.from_model(project), status=201)

def create_project(user, data):
    authorize(user, "project:create")
    with transaction() as tx:
        project = project_repo.insert(tx, owner_id=user.id, name=data.name)
        audit_log.record(tx, user.id, "project.created", project.id)
        return project
```

## Security Checklist

- Never rely on the controller name as authorization.
- Pass user/tenant context explicitly.
- Avoid repository methods that return cross-tenant data by default.

## Testing Checklist

- Controller test for validation and status codes.
- Use-case test for business behavior and authorization.
- Repository integration test for constraints.

## Operational Checklist

- Emit audit/security events from the use-case, not the controller, when behavior matters.

## Common Mistakes

- Adding abstract repository interfaces for every table.
- Putting database queries in templates/views.
- Spreading one use case across many services.

## Agent Instructions

- Keep the layers shallow; three small functions are better than seven framework classes.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
