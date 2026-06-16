# Subagent Roles

These are relative capabilities for coding agents. Use them as dispatch guidance, not as rigid job titles.

## security-reviewer

Capability: high  
Mode: usually read-only

Use for:

- authentication
- authorization
- object-level access
- tenant isolation
- secrets
- webhooks
- file handling
- admin/support tools
- supply chain

## data-reliability-reviewer

Capability: high  
Mode: read-only or narrow edits

Use for:

- transactions
- migrations
- idempotency
- outbox/inbox
- backups
- restore
- retention/deletion

## api-implementer

Capability: medium  
Mode: editing

Use for:

- endpoint shape
- validation/errors
- pagination/filtering
- idempotency
- controller/use-case wiring

## frontend-implementer

Capability: medium  
Mode: editing

Use for:

- forms
- auth guards
- loading/empty/error states
- optimistic UI
- accessibility basics

## test-writer

Capability: medium  
Mode: editing

Use for:

- authorization matrix tests
- idempotency tests
- migration tests
- backup/restore smoke tests
- frontend state tests

## ops-reviewer

Capability: medium-high  
Mode: usually read-only

Use for:

- logs
- metrics
- tracing
- health checks
- release checklist
- rollback/roll-forward
- alerts

## refactorer

Capability: high  
Mode: editing

Use for:

- simplifying existing code
- splitting mixed-responsibility files
- deleting dead code
- moving logic to recipe-aligned modules

Rules:

- One refactorer per module at a time.
- Preserve behavior unless explicitly asked to change it.
- Avoid new abstraction unless a recipe requires it.
