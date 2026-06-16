---
id: data-classification
title: "Data Classification"
category: "Privacy and Data Governance"
tags: [privacy, data-governance, pii]
security_critical: true
overengineering_risk: medium
---

# Data Classification

**Category:** Privacy and Data Governance  
**Use when:** adding new fields, logs, analytics, events, exports, or integrations.

## Problem

Teams cannot protect data they have not classified.

## Do Not Use When

- The field/data is not stored, shared, logged, exported, or analyzed.
- Existing data inventory and retention policy already cover it.
- You cannot define purpose, owner, retention, and deletion behavior.

## Simple Default Pattern

Classify data by sensitivity and purpose before storing or sharing it. Minimize collection and define retention/deletion.

## Implementation Steps

1. Name data field and business purpose.
2. Classify sensitivity.
3. Define storage location and access.
4. Define retention/deletion.
5. Check logs/events/analytics exposure.
6. Document downstream sharing.

## Implementation Sketch

```text
classify_field(name, purpose):
  sensitivity = choose_classification(name, purpose)
  define_storage_and_access(sensitivity)
  define_retention_and_deletion(sensitivity)
  block_unapproved_logs_or_analytics(name)
```

## Security Checklist

- Minimize PII.
- Mask or tokenize where possible.
- Limit access to sensitive classes.
- Avoid sending PII to analytics by default.

## Testing Checklist

- Sensitive fields redacted in logs.
- Exports include only allowed fields.
- Deletion/anonymization covers classified fields.

## Operational Checklist

- Maintain data inventory.
- Review new integrations for data sharing.
- Retention jobs monitored.

## Common Mistakes

- Collecting 'just in case' data.
- PII in logs.
- No retention owner.
- Derived indexes/analytics ignored during deletion.

## Agent Instructions

- When adding a new user/customer field, update classification and retention notes.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
