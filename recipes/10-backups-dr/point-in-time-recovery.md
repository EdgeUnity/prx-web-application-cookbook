---
id: point-in-time-recovery
title: "Point in Time Recovery"
category: "Backups and Disaster Recovery"
tags: [pitr, backup, database]
security_critical: true
overengineering_risk: high
---

# Point in Time Recovery

**Category:** Backups and Disaster Recovery  
**Use when:** recovering from accidental deletion, corruption, bad deploy, or ransomware within a time window.

## Problem

Nightly backups may lose too much data or restore to the wrong point after corruption.

## Do Not Use When

- The data is stateless, reproducible, and documented as disposable.
- Another verified restore process already covers this component.
- You cannot define an owner, RPO/RTO, retention, or restore test yet.

## Simple Default Pattern

Enable PITR for critical databases and define how to choose the restore timestamp, verify data, and cut over or extract records.

## Implementation Steps

1. Enable continuous backups/WAL/archive logs.
2. Define retention window.
3. Document timestamp selection process.
4. Restore to isolated target.
5. Verify data integrity.
6. Choose full cutover or selective recovery.
7. Record incident timeline.

## Implementation Sketch

```text
recover_to_time(target_time):
  freeze_writes_if_needed()
  restore_database_to(target_time)
  verify_integrity_checks()
  replay_or_rebuild_dependent_indexes()
  switch_traffic_after_approval()
```

## Security Checklist

- Restrict PITR restore permissions.
- Audit restore operations.
- Ensure restored data inherits encryption/access controls.

## Testing Checklist

- Run PITR drill quarterly or after major DB changes.
- Test selective record recovery if supported.
- Verify app compatibility with restored schema.

## Operational Checklist

- Monitor PITR status and retention.
- Keep migration history needed for restored snapshots.
- Document DNS/connection cutover if full restore.

## Common Mistakes

- PITR enabled but never tested.
- Cannot identify safe timestamp.
- Restored DB exposed to wider network.
- Schema migrations incompatible with restore target.

## Agent Instructions

- Do not claim data is protected until restore has been tested.

## References

- [AWS Reliability Pillar DR](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)
