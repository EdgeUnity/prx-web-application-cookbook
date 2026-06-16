---
id: repository-and-unit-of-work
title: "Repository and Unit of Work"
category: "Data and Persistence"
tags: [database, repository, unit-of-work]
security_critical: false
overengineering_risk: medium
---

# Repository and Unit of Work

**Category:** Data and Persistence  
**Use when:** database access is repeated enough to justify a small persistence module or multiple repositories need one transaction.

## Problem

Raw queries spread everywhere make schema changes and authorization filters harder. Over-abstracted repositories make simple queries obscure.

## Do Not Use When

- A database constraint or single transaction is enough.
- The data is temporary, disposable, and documented as such.
- The abstraction would hide important transaction, locking, or lifecycle behavior.

## Simple Default Pattern

Use a repository as a small collection of persistence functions. Use Unit of Work only to pass one transaction across several repositories.

## Implementation Steps

1. Start with direct query functions.
2. Group related queries by aggregate/resource.
3. Accept an explicit transaction/session parameter.
4. Return domain/app models, not raw vendor objects where that helps clarity.
5. Keep complex query names explicit.

## Implementation Sketch

```text
def get_project_for_update(tx, tenant_id, project_id):
    return tx.query_one(
        "SELECT * FROM projects WHERE tenant_id = ? AND id = ? FOR UPDATE",
        [tenant_id, project_id],
    )

def rename_project(tx, tenant_id, project_id, name):
    return tx.execute(
        "UPDATE projects SET name = ? WHERE tenant_id = ? AND id = ?",
        [name, tenant_id, project_id],
    )
```

## Security Checklist

- Put tenant filters in repository methods for tenant-scoped tables.
- Avoid generic `find_by` methods that make authorization easy to forget.

## Testing Checklist

- Integration-test queries with realistic constraints.
- Test not-found vs forbidden behavior at use-case level.

## Operational Checklist

- Keep slow query logs and indexes aligned with repository methods.

## Common Mistakes

- One generic repository for every table.
- Interfaces for repositories with one implementation.
- Repositories silently opening their own transactions.

## Agent Instructions

- Prefer explicit query functions over generic repository machinery.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
