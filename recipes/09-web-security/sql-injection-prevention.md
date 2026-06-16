---
id: sql-injection-prevention
title: "SQL Injection Prevention"
category: "Web Security Basics"
tags: [sql, injection, database-security]
security_critical: true
overengineering_risk: medium
---

# SQL Injection Prevention

**Category:** Web Security Basics  
**Use when:** building queries from user input, filters, sorting, reporting, or admin search.

## Problem

SQL injection occurs when input becomes executable query text.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Use parameterized queries/ORM bind parameters. Whitelist dynamic identifiers like sort columns and table names.

## Implementation Steps

1. Use bind parameters for values.
2. Whitelist dynamic columns/directions.
3. Avoid raw SQL unless necessary.
4. Review admin/report builders carefully.
5. Test malicious payloads.

## Implementation Sketch

```text
allowed_sort = {"created_at": "created_at", "name": "name"}
sort_col = allowed_sort.get(request.query["sort"], "created_at")
direction = "DESC" if request.query.get("direction") == "desc" else "ASC"

query = f"SELECT * FROM projects WHERE tenant_id = ? ORDER BY {sort_col} {direction}"
rows = db.query(query, [tenant_id])
```

## Security Checklist

- Bind values; whitelist identifiers.
- Do not expose arbitrary WHERE/order expressions.
- Use least-privilege DB accounts.
- Keep tenant filters mandatory.

## Testing Checklist

- Classic injection strings return no unauthorized data.
- Dynamic sort/filter cannot inject SQL.
- Tenant filter cannot be bypassed.

## Operational Checklist

- Monitor DB errors and slow queries.
- Log query names, not raw sensitive parameter values.

## Common Mistakes

- Escaping instead of parameterization.
- Parameterized values but concatenated ORDER BY.
- Generic admin search with raw clauses.
- DB user with excessive permissions.

## Agent Instructions

- If you write raw SQL, explain why ORM/query builder is insufficient and show parameter binding.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
