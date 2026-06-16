# Overengineering Risk Index

Use this index to decide how much scrutiny an agent should apply before adding a pattern.

## High

- [Adapter for External Services](../recipes/01-architecture/adapter-for-external-services.md) — Architecture
- [Controller Service Repository](../recipes/01-architecture/controller-service-repository.md) — Architecture
- [Modular Monolith Boundaries](../recipes/01-architecture/modular-monolith-boundaries.md) — Architecture
- [Singleton for Process-Wide Resources](../recipes/01-architecture/singleton-for-process-wide-resources.md) — Architecture
- [Small Monolith Layout](../recipes/01-architecture/small-monolith-layout.md) — Architecture
- [Transaction Boundary](../recipes/04-data-persistence/transaction-boundary.md) — Data and Persistence
- [Background Job](../recipes/05-messaging-async/background-job.md) — Messaging and Async Work
- [Domain Event](../recipes/05-messaging-async/domain-event.md) — Messaging and Async Work
- [Inbox and Idempotent Consumer](../recipes/05-messaging-async/inbox-and-idempotent-consumer.md) — Messaging and Async Work
- [Retry Backoff and Dead Letter Queue](../recipes/05-messaging-async/retry-backoff-and-dead-letter-queue.md) — Messaging and Async Work
- [Saga with Compensating Actions](../recipes/05-messaging-async/saga-with-compensating-actions.md) — Messaging and Async Work
- [Transactional Outbox](../recipes/05-messaging-async/transactional-outbox.md) — Messaging and Async Work
- [Account Recovery](../recipes/06-identity-authentication/account-recovery.md) — Identity and Authentication
- [Email Password Login](../recipes/06-identity-authentication/email-password-login.md) — Identity and Authentication
- [MFA Enrollment and Challenge](../recipes/06-identity-authentication/mfa-enrollment-and-challenge.md) — Identity and Authentication
- [OIDC Authorization Code with PKCE](../recipes/06-identity-authentication/oidc-authorization-code-with-pkce.md) — Identity and Authentication
- [Passkeys WebAuthn](../recipes/06-identity-authentication/passkeys-webauthn.md) — Identity and Authentication
- [Passwordless Magic Link](../recipes/06-identity-authentication/passwordless-magic-link.md) — Identity and Authentication
- [API Key Management](../recipes/07-passwords-secrets/api-key-management.md) — Passwords and Secrets
- [Password Reset](../recipes/07-passwords-secrets/password-reset.md) — Passwords and Secrets
- [Secret Manager Integration](../recipes/07-passwords-secrets/secret-manager-integration.md) — Passwords and Secrets
- [Secret Rotation](../recipes/07-passwords-secrets/secret-rotation.md) — Passwords and Secrets
- [Object-Level Authorization](../recipes/08-authorization-sessions/object-level-authorization.md) — Authorization and Sessions
- [RBAC and Permission Checks](../recipes/08-authorization-sessions/rbac-and-permission-checks.md) — Authorization and Sessions
- [Tenant Isolation](../recipes/08-authorization-sessions/tenant-isolation.md) — Authorization and Sessions
- [Backup and Restore](../recipes/10-backups-dr/backup-and-restore.md) — Backups and Disaster Recovery
- [Point in Time Recovery](../recipes/10-backups-dr/point-in-time-recovery.md) — Backups and Disaster Recovery
- [Tenant Level Restore](../recipes/10-backups-dr/tenant-level-restore.md) — Backups and Disaster Recovery
- [Audit Logging](../recipes/11-observability/audit-logging.md) — Observability
- [Bulkheads and Backpressure](../recipes/13-performance-resilience/bulkheads-and-backpressure.md) — Performance and Resilience
- [Timeouts Retries and Circuit Breakers](../recipes/13-performance-resilience/timeouts-retries-and-circuit-breakers.md) — Performance and Resilience
- [External API Client](../recipes/14-integrations-webhooks/external-api-client.md) — External Integrations and Webhooks
- [Transactional Email](../recipes/14-integrations-webhooks/transactional-email.md) — External Integrations and Webhooks
- [Webhook Sender](../recipes/14-integrations-webhooks/webhook-sender.md) — External Integrations and Webhooks
- [Admin Impersonation](../recipes/16-admin-multitenancy-privacy/admin-impersonation.md) — Admin Support and Internal Tools
- [Break Glass Access](../recipes/16-admin-multitenancy-privacy/break-glass-access.md) — Admin Support and Internal Tools
- [CI CD Hardening](../recipes/17-supply-chain/ci-cd-hardening.md) — Supply Chain and Dependencies
- [Dependency Update Workflow](../recipes/17-supply-chain/dependency-update-workflow.md) — Supply Chain and Dependencies
- [SBOM Provenance and Build Integrity](../recipes/17-supply-chain/sbom-provenance-and-build-integrity.md) — Supply Chain and Dependencies
- [Authorization Test Matrix](../recipes/18-testing/authorization-test-matrix.md) — Testing Patterns
- [Backup Restore Test](../recipes/18-testing/backup-restore-test.md) — Testing Patterns
- [Loading Empty Error and Optimistic States](../recipes/19-frontend/loading-empty-error-and-optimistic-states.md) — Frontend Web Patterns
- [Command and Query Handlers](../recipes/21-pattern-catalog/command-and-query-handlers.md) — Pattern Catalog
- [CQRS and Event Sourcing Caution](../recipes/21-pattern-catalog/cqrs-and-event-sourcing-caution.md) — Pattern Catalog
- [Factory Strategy and Policy Object](../recipes/21-pattern-catalog/factory-strategy-and-policy-object.md) — Pattern Catalog
- [State Machine](../recipes/21-pattern-catalog/state-machine.md) — Pattern Catalog

## Medium

- [Typed Environment Configuration](../recipes/02-configuration/typed-environment-configuration.md) — Configuration
- [Idempotency Keys](../recipes/03-api-design/idempotency-keys.md) — API Design
- [Request Validation and Error Responses](../recipes/03-api-design/request-validation-and-error-responses.md) — API Design
- [Database Migration](../recipes/04-data-persistence/database-migration.md) — Data and Persistence
- [Repository and Unit of Work](../recipes/04-data-persistence/repository-and-unit-of-work.md) — Data and Persistence
- [Soft Delete Retention and Hard Delete](../recipes/04-data-persistence/soft-delete-retention-and-hard-delete.md) — Data and Persistence
- [Password Hashing and Policy](../recipes/07-passwords-secrets/password-hashing-and-policy.md) — Passwords and Secrets
- [Cookie Session](../recipes/08-authorization-sessions/cookie-session.md) — Authorization and Sessions
- [CSRF Protection](../recipes/08-authorization-sessions/csrf-protection.md) — Authorization and Sessions
- [CORS and Security Headers](../recipes/09-web-security/cors-and-security-headers.md) — Web Security Basics
- [File Upload Security](../recipes/09-web-security/file-upload-security.md) — Web Security Basics
- [Input Validation and Output Encoding](../recipes/09-web-security/input-validation-and-output-encoding.md) — Web Security Basics
- [Rate Limiting and Abuse Controls](../recipes/09-web-security/rate-limiting-and-abuse-controls.md) — Web Security Basics
- [SQL Injection Prevention](../recipes/09-web-security/sql-injection-prevention.md) — Web Security Basics
- [SSRF and Safe URL Fetching](../recipes/09-web-security/ssrf-and-safe-url-fetching.md) — Web Security Basics
- [Webhook Signature Verification](../recipes/09-web-security/webhook-signature-verification.md) — Web Security Basics
- [XSS and Content Security Policy](../recipes/09-web-security/xss-and-content-security-policy.md) — Web Security Basics
- [Health Readiness and Liveness Checks](../recipes/11-observability/health-readiness-and-liveness-checks.md) — Observability
- [Blue Green and Canary Deploy](../recipes/12-deployment-release/blue-green-and-canary-deploy.md) — Deployment and Release
- [Database-Compatible Deploy](../recipes/12-deployment-release/database-compatible-deploy.md) — Deployment and Release
- [Cache Aside](../recipes/13-performance-resilience/cache-aside.md) — Performance and Resilience
- [Direct to Object Storage Upload](../recipes/15-files-media/direct-to-object-storage-upload.md) — Files and Media
- [Signed URL Private Download](../recipes/15-files-media/signed-url-private-download.md) — Files and Media
- [Data Classification](../recipes/16-admin-multitenancy-privacy/data-classification.md) — Privacy and Data Governance
- [User Data Export and Deletion](../recipes/16-admin-multitenancy-privacy/user-data-export-and-deletion.md) — Privacy and Data Governance
- [Idempotency and Retry Test](../recipes/18-testing/idempotency-and-retry-test.md) — Testing Patterns
- [Migration Test](../recipes/18-testing/migration-test.md) — Testing Patterns
- [Form Validation and Submission](../recipes/19-frontend/form-validation-and-submission.md) — Frontend Web Patterns
- [Frontend Auth Guard](../recipes/19-frontend/frontend-auth-guard.md) — Frontend Web Patterns
- [Decimal Money Amounts](../recipes/20-time-locale-money/decimal-money-amounts.md) — Time Locale and Money

## Low

- [Feature Flag](../recipes/02-configuration/feature-flag.md) — Configuration
- [Pagination Filtering and Sorting](../recipes/03-api-design/pagination-filtering-and-sorting.md) — API Design
- [REST Endpoint Shape](../recipes/03-api-design/rest-endpoint-shape.md) — API Design
- [Metrics and Golden Signals](../recipes/11-observability/metrics-and-golden-signals.md) — Observability
- [Structured Logging and Correlation IDs](../recipes/11-observability/structured-logging-and-correlation-ids.md) — Observability
- [Release Checklist](../recipes/12-deployment-release/release-checklist.md) — Deployment and Release
- [UTC Storage and User Timezones](../recipes/20-time-locale-money/utc-storage-and-user-timezones.md) — Time Locale and Money
