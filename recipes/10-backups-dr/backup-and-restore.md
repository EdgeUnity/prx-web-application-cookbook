---
id: backup-and-restore
title: "Backup and Restore"
category: "Backups and Disaster Recovery"
tags: [backup, restore, dr]
security_critical: true
overengineering_risk: high
---

# Backup and Restore

**Category:** Backups and Disaster Recovery  
**Use when:** protecting databases, object storage, configuration, search indexes, queues, and critical app state.

## Problem

Backups that are never restored are hope, not recovery.

## Do Not Use When

- The data is stateless, reproducible, and documented as disposable.
- Another verified restore process already covers this component.
- You cannot define an owner, RPO/RTO, retention, or restore test yet.

## Simple Default Pattern

Define RPO/RTO, back up every critical data store, protect backups from deletion/corruption, and run restore drills.

## Implementation Steps

1. Inventory critical data.
2. Define RPO and RTO.
3. Configure backups and retention.
4. Protect backups cross-account/region where needed.
5. Document restore steps.
6. Test restore on schedule.
7. Verify app works after restore.

## Implementation Sketch

```text
backup_plan:
  inventory: [database, object_storage, search_index_config, restore_secrets]
  rpo: defined_minutes
  rto: defined_minutes
  retention: policy
  restore_drill: scheduled

restore_drill():
  restore_to_isolated_env()
  verify_app_boots()
  verify_access_controls()
```

## Security Checklist

- Encrypt backups.
- Restrict restore access.
- Do not restore production data into insecure environments.
- Protect backups from ransomware/deletion.

## Testing Checklist

- Restore database to isolated environment.
- Verify object files and DB references align.
- Test app boot after restore.
- Test access controls after restore.

## Operational Checklist

- Monitor backup success/failure.
- Alert on missed backups.
- Track restore drill date and duration.
- Document owners.

## Common Mistakes

- Backing up DB but not object storage.
- No restore test.
- Backups in same account only.
- Search index cannot be rebuilt.
- Secrets needed for restore unavailable.

## Agent Instructions

- When adding new persistent storage, update backup/restore docs in the same change.

## References

- [AWS Reliability Pillar DR](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)
