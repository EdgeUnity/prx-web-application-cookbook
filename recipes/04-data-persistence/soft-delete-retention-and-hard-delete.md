---
id: soft-delete-retention-and-hard-delete
title: "Soft Delete Retention and Hard Delete"
category: "Data and Persistence"
tags: [data-lifecycle, privacy, delete]
security_critical: true
overengineering_risk: medium
---

# Soft Delete Retention and Hard Delete

**Category:** Data and Persistence  
**Use when:** records need recovery, auditability, privacy deletion, or retention controls.

## Problem

Deletes are often implemented inconsistently, causing data leaks, impossible recovery, or privacy failures.

## Do Not Use When

- A database constraint or single transaction is enough.
- The data is temporary, disposable, and documented as such.
- The abstraction would hide important transaction, locking, or lifecycle behavior.

## Simple Default Pattern

Use explicit lifecycle states: active, soft-deleted, archived, hard-deleted. Define which data must be retained and which must be purged.

## Implementation Steps

1. Classify the data.
2. Define soft-delete behavior in queries.
3. Define retention period.
4. Define hard-delete/anonymization path.
5. Ensure backups and exports match policy.

## Suggested Data Shape

```sql
ALTER TABLE projects ADD COLUMN deleted_at TIMESTAMP NULL;
CREATE INDEX projects_active_idx ON projects (tenant_id, id) WHERE deleted_at IS NULL;
```

## Implementation Sketch

```text
delete_record(id, actor):
  record = require_authorized_record(id, actor)
  record.deleted_at = now()
  record.deleted_by = actor.id
  audit("record.deleted", record.id)

retention_job(cutoff):
  for record in deleted_before(cutoff).without_legal_hold():
    hard_delete(record)
```

## Security Checklist

- Ensure default queries exclude soft-deleted rows.
- Keep deleted data out of search indexes and caches.
- Restrict restore permissions.

## Testing Checklist

- Soft-deleted record is hidden from normal list/detail/search.
- Restore works only for authorized users.
- Hard-delete/anonymization removes required fields.

## Operational Checklist

- Schedule deletion/anonymization jobs.
- Monitor deletion failures.
- Document backup retention implications.

## Common Mistakes

- Soft-delete only in UI.
- Forgotten deleted rows in admin exports.
- Hard-deleting audit records needed for fraud/legal defense.
- Backups retaining deleted personal data forever without policy.

## Agent Instructions

- Do not add soft delete to one table without checking related tables, indexes, and exports.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
