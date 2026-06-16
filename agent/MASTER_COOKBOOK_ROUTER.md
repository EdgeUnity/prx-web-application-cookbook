# Master Cookbook Router

Use this document to route work to the right recipe and, when using coding agents with subagents, to divide work safely.

## Routing Rule

Start with the user-visible behavior, then add safety recipes.

Examples:

- New login flow:
  - `06-identity-authentication/email-password-login.md`
  - `07-passwords-secrets/password-hashing-and-policy.md`
  - `08-authorization-sessions/cookie-session.md`
  - `11-observability/audit-logging.md`
  - `09-web-security/rate-limiting-and-abuse-controls.md`

- New webhook receiver:
  - `09-web-security/webhook-signature-verification.md`
  - `05-messaging-async/inbox-and-idempotent-consumer.md`
  - `03-api-design/idempotency-keys.md`
  - `11-observability/structured-logging-and-correlation-ids.md`

- New file upload:
  - `15-files-media/direct-to-object-storage-upload.md`
  - `09-web-security/file-upload-security.md`
  - `08-authorization-sessions/object-level-authorization.md`
  - `10-backups-dr/backup-and-restore.md`

## Subagent Dispatch

Use subagents for review or isolated implementation only when the task is large enough.

| Work area | Relative capability needed | Can run in parallel? | Notes |
|---|---:|---|---|
| Recipe lookup and plan | medium | no | Must happen first. |
| Security review | high | yes, read-only | Can inspect auth, secrets, tenant, input/output issues. |
| Data/migration review | high | yes, read-only | Can inspect schema, transactions, migrations, backups. |
| API implementation | medium | limited | Must coordinate with data/auth changes. |
| Frontend implementation | medium | yes | Parallel if API contract is stable. |
| Tests | medium | yes | Parallel by area after contract known. |
| Observability/ops review | medium | yes, read-only | Logs, metrics, alerts, runbooks. |
| Refactoring | high | limited | Only one editor per module at a time. |

## Parallelization Rules

Safe to parallelize:

- read-only audits
- recipe lookup
- test planning
- frontend and backend after API contract is stable
- security and operational reviews
- independent modules with no shared files

Do not parallelize:

- edits to the same files
- schema migration plus repository changes without coordination
- authorization policy changes across multiple agents without one owner
- broad refactors
- secret rotation implementation
- release/rollback steps

## Execution Sequence

1. Identify recipes.
2. Produce a small implementation plan.
3. Assign one owner for shared contracts: API shape, database schema, auth policy.
4. Parallelize read-only review and independent implementation.
5. Merge results through one final integrator.
6. Run tests/checks.
7. Run security and operational checklist.
8. Simplify the diff before finishing.

## Agent Final Report

Each agent should report:

- recipe(s) used
- assumptions
- files changed or reviewed
- risks found
- tests/checks run
- follow-up needed
