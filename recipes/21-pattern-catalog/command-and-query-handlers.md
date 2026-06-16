---
id: command-and-query-handlers
title: "Command and Query Handlers"
category: "Pattern Catalog"
tags: [patterns, cqrs-light, handlers]
security_critical: false
overengineering_risk: high
---

# Command and Query Handlers

**Category:** Pattern Catalog  
**Use when:** use cases need clearer separation between state-changing commands and read-only queries.

## Problem

Mixed read/write logic can make authorization, transactions, and caching unclear.

## Do Not Use When

- A direct function or simple conditional is clearer.
- There is only one real implementation or state.
- The pattern would hide business behavior behind generic machinery.

## Simple Default Pattern

Use simple functions or handlers: commands change state inside transactions; queries read and shape data without side effects.

## Implementation Steps

1. Name command/query by intent.
2. Put validation/authorization at handler boundary.
3. Commands open transaction.
4. Queries apply auth/tenant filters.
5. Return app-level result models.

## Implementation Sketch

```text
def rename_project_command(actor, project_id, new_name):
    with transaction() as tx:
        project = projects.get_for_update(tx, actor.tenant_id, project_id)
        authorize(actor, "project:update", project)
        projects.rename(tx, project_id, new_name)

def project_detail_query(actor, project_id):
    project = projects.get(actor.tenant_id, project_id)
    authorize(actor, "project:read", project)
    return ProjectDetail.from_model(project)
```

## Security Checklist

- Queries still need authorization.
- Commands should audit important side effects.

## Testing Checklist

- Command side effects and rollback.
- Query excludes unauthorized data.
- No side effects in query.

## Operational Checklist

- Commands are good places for audit/events.
- Queries are good places for performance metrics.

## Common Mistakes

- CQRS framework for a CRUD app.
- Queries changing state.
- Commands returning arbitrary read models.
- Duplicate business rules.

## Agent Instructions

- Use functions first; class-based handlers only if local convention uses them.

## References

- [Twelve-Factor App](https://12factor.net/)
