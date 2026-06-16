---
id: transaction-boundary
title: "Transaction Boundary"
category: "Data and Persistence"
tags: [database, transactions, consistency]
security_critical: false
overengineering_risk: high
---

# Transaction Boundary

**Category:** Data and Persistence  
**Use when:** a use case changes multiple records or emits side effects that depend on database state.

## Problem

Unclear transaction boundaries cause partial writes, inconsistent state, and hard-to-debug retry behavior.

## Do Not Use When

- A database constraint or single transaction is enough.
- The data is temporary, disposable, and documented as such.
- The abstraction would hide important transaction, locking, or lifecycle behavior.

## Simple Default Pattern

Open one transaction around one business use case. Keep external network calls outside the transaction unless there is a proven need and safe timeout.

## Implementation Steps

1. Identify the invariant the use case must preserve.
2. Begin transaction in the use-case/application layer.
3. Perform reads/writes and audit/outbox inserts.
4. Commit.
5. After commit, trigger non-critical external work if needed.

## Implementation Sketch

```text
def transfer_ownership(actor, project_id, new_owner_id):
    authorize(actor, "project:transfer", project_id)
    with transaction() as tx:
        project = projects.lock_for_update(tx, project_id)
        users.require_member(tx, project.tenant_id, new_owner_id)
        projects.update_owner(tx, project_id, new_owner_id)
        outbox.add(tx, "project.owner_transferred", {"project_id": project_id})
```

## Security Checklist

- Authorize inside or immediately before the transaction using current state.
- Do not perform permission checks on stale cached data for sensitive operations.

## Testing Checklist

- Test rollback on failure.
- Test concurrent updates if invariants rely on locks/unique constraints.
- Test audit/outbox writes are in the same transaction.

## Operational Checklist

- Monitor transaction duration and lock waits.
- Avoid user/network calls inside open transactions.

## Common Mistakes

- Opening transactions in controllers and repositories at the same time.
- Making external API calls while holding locks.
- Committing half a use case and relying on cleanup jobs.

## Agent Instructions

- Do not add Unit of Work abstraction unless the language/project already uses it or several repositories must share a transaction.

## References

- [Twelve-Factor App](https://12factor.net/)
