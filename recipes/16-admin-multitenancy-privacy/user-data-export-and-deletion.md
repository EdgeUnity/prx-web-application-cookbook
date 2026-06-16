---
id: user-data-export-and-deletion
title: "User Data Export and Deletion"
category: "Privacy and Data Governance"
tags: [privacy, export, deletion, retention]
security_critical: true
overengineering_risk: medium
---

# User Data Export and Deletion

**Category:** Privacy and Data Governance  
**Use when:** users, tenants, or regulations require access, portability, deletion, or anonymization workflows.

## Problem

Export/delete cannot be bolted on late if data is scattered across tables, files, logs, search, and backups.

## Do Not Use When

- The field/data is not stored, shared, logged, exported, or analyzed.
- Existing data inventory and retention policy already cover it.
- You cannot define purpose, owner, retention, and deletion behavior.

## Simple Default Pattern

Maintain data inventory. Build authorized export and deletion workflows that cover primary, derived, file, cache, search, and analytics data according to policy.

## Implementation Steps

1. Identify subject/tenant.
2. Authorize request.
3. Collect data from inventory.
4. Generate export securely.
5. For deletion, anonymize/delete according to retention rules.
6. Rebuild derived stores.
7. Audit and notify.

## Implementation Sketch

```text
export_user_data(user):
  require_verified_request(user)
  collect_allowed_records(user.id)
  redact_internal_fields()
  deliver_secure_archive()

delete_user_data(user):
  mark_deletion_requested(user.id)
  delete_or_anonymize_primary_records()
  queue_downstream_cleanup()
```

## Security Checklist

- Only authorized requester can export/delete.
- Exports are private, encrypted at rest, short-lived, and audited.
- Deletion jobs must not cross tenants.

## Testing Checklist

- Export contains expected data and excludes other users/tenants.
- Deletion removes/anonymizes across stores.
- Download URL expires.

## Operational Checklist

- Monitor export/deletion job failures.
- Track retention and completion.
- Have manual review for complex/high-risk deletes.

## Common Mistakes

- Export endpoint ignores authorization.
- Search index keeps deleted data.
- Backups policy not documented.
- Exports stored forever.

## Agent Instructions

- When adding new persistent data, update export/deletion coverage.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
