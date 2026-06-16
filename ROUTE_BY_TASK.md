# Route by Task

Use this file to find the right recipes quickly. Open only the recipes needed for the current change.

## New API endpoint

Start with:

- `recipes/03-api-design/rest-endpoint-shape.md`
- `recipes/03-api-design/request-validation-and-error-responses.md`
- `recipes/08-authorization-sessions/object-level-authorization.md`

Add when needed:

- list endpoint: `recipes/03-api-design/pagination-filtering-and-sorting.md`
- retried side effects: `recipes/03-api-design/idempotency-keys.md`
- background work: `recipes/05-messaging-async/background-job.md`
- audit trail: `recipes/11-observability/audit-logging.md`

## Login, SSO, or account access

Use the closest identity recipe:

- password login: `recipes/06-identity-authentication/email-password-login.md`
- passwordless: `recipes/06-identity-authentication/passwordless-magic-link.md`
- enterprise/social login: `recipes/06-identity-authentication/oidc-authorization-code-with-pkce.md`
- passkeys: `recipes/06-identity-authentication/passkeys-webauthn.md`

Usually add:

- `recipes/08-authorization-sessions/cookie-session.md`
- `recipes/09-web-security/rate-limiting-and-abuse-controls.md`
- `recipes/11-observability/audit-logging.md`

## Webhook receiver

Use:

- `recipes/09-web-security/webhook-signature-verification.md`
- `recipes/05-messaging-async/inbox-and-idempotent-consumer.md`
- `recipes/03-api-design/idempotency-keys.md`
- `recipes/11-observability/structured-logging-and-correlation-ids.md`

## Background job or async workflow

Use:

- `recipes/05-messaging-async/background-job.md`
- `recipes/05-messaging-async/retry-backoff-and-dead-letter-queue.md`
- `recipes/05-messaging-async/inbox-and-idempotent-consumer.md`

Add if a database change must publish a message:

- `recipes/05-messaging-async/transactional-outbox.md`

## File upload or private download

Use:

- `recipes/15-files-media/direct-to-object-storage-upload.md`
- `recipes/09-web-security/file-upload-security.md`
- `recipes/15-files-media/signed-url-private-download.md`
- `recipes/08-authorization-sessions/object-level-authorization.md`

## New persistent data or schema change

Use:

- `recipes/04-data-persistence/transaction-boundary.md`
- `recipes/04-data-persistence/database-migration.md`
- `recipes/10-backups-dr/backup-and-restore.md`

Add when needed:

- retention/deletion: `recipes/04-data-persistence/soft-delete-retention-and-hard-delete.md`
- privacy fields: `recipes/16-admin-multitenancy-privacy/data-classification.md`
- multi-tenant data: `recipes/08-authorization-sessions/tenant-isolation.md`

## Secret, token, or key handling

Use:

- `recipes/07-passwords-secrets/secret-manager-integration.md`
- `recipes/07-passwords-secrets/secret-rotation.md`
- `recipes/07-passwords-secrets/api-key-management.md`

## Release or production change

Use:

- `recipes/12-deployment-release/release-checklist.md`
- `recipes/12-deployment-release/database-compatible-deploy.md`
- `recipes/11-observability/health-readiness-and-liveness-checks.md`
- `recipes/10-backups-dr/point-in-time-recovery.md`
