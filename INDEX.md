# Recipe Index
This index lists every recipe in the cookbook.

## 01-architecture
- [Adapter for External Services](recipes/01-architecture/adapter-for-external-services.md) — wrapping a third-party API, payment provider, email vendor, identity provider, storage service, or queue client.
- [Controller Service Repository](recipes/01-architecture/controller-service-repository.md) — building typical CRUD-style HTTP endpoints with domain logic and database access.
- [Modular Monolith Boundaries](recipes/01-architecture/modular-monolith-boundaries.md) — a monolith is correct, but the codebase needs clearer internal ownership.
- [Singleton for Process-Wide Resources](recipes/01-architecture/singleton-for-process-wide-resources.md) — one immutable or long-lived process-wide resource is genuinely shared: logger, metrics client, config object, connection pool, or clock provider.
- [Small Monolith Layout](recipes/01-architecture/small-monolith-layout.md) — starting or simplifying a web app where one deployable is enough.

## 02-configuration
- [Feature Flag](recipes/02-configuration/feature-flag.md) — rolling out behavior gradually, enabling internal testing, or decoupling deploy from release.
- [Typed Environment Configuration](recipes/02-configuration/typed-environment-configuration.md) — loading runtime settings for a web app, worker, job runner, or CLI.

## 03-api-design
- [Idempotency Keys](recipes/03-api-design/idempotency-keys.md) — an operation may be retried by clients, browsers, mobile apps, gateways, queues, or workers and duplicate side effects would be harmful.
- [Pagination Filtering and Sorting](recipes/03-api-design/pagination-filtering-and-sorting.md) — returning lists that can grow beyond a small bounded size.
- [REST Endpoint Shape](recipes/03-api-design/rest-endpoint-shape.md) — adding or standardizing HTTP JSON endpoints.
- [Request Validation and Error Responses](recipes/03-api-design/request-validation-and-error-responses.md) — accepting input from browsers, mobile clients, webhooks, public APIs, or admin tools.

## 04-data-persistence
- [Database Migration](recipes/04-data-persistence/database-migration.md) — changing database schema or data shape.
- [Repository and Unit of Work](recipes/04-data-persistence/repository-and-unit-of-work.md) — database access is repeated enough to justify a small persistence module or multiple repositories need one transaction.
- [Soft Delete Retention and Hard Delete](recipes/04-data-persistence/soft-delete-retention-and-hard-delete.md) — records need recovery, auditability, privacy deletion, or retention controls.
- [Transaction Boundary](recipes/04-data-persistence/transaction-boundary.md) — a use case changes multiple records or emits side effects that depend on database state.

## 05-messaging-async
- [Background Job](recipes/05-messaging-async/background-job.md) — work is slow, retryable, scheduled, or not required for the immediate HTTP response.
- [Domain Event](recipes/05-messaging-async/domain-event.md) — something happened in the domain and other parts of the app may react without changing the original use case.
- [Inbox and Idempotent Consumer](recipes/05-messaging-async/inbox-and-idempotent-consumer.md) — consuming messages/events from a broker, webhook, queue, or outbox relay.
- [Retry Backoff and Dead Letter Queue](recipes/05-messaging-async/retry-backoff-and-dead-letter-queue.md) — transient failures are expected: network calls, vendor limits, database deadlocks, message processing.
- [Saga with Compensating Actions](recipes/05-messaging-async/saga-with-compensating-actions.md) — one business process spans multiple services/resources and cannot use one database transaction.
- [Transactional Outbox](recipes/05-messaging-async/transactional-outbox.md) — a database write and message/event publication must happen as one logical operation.

## 06-identity-authentication
- [Account Recovery](recipes/06-identity-authentication/account-recovery.md) — users need to regain access after lost password, MFA device, passkey, or SSO change.
- [Email Password Login](recipes/06-identity-authentication/email-password-login.md) — supporting first-party username/email and password authentication.
- [MFA Enrollment and Challenge](recipes/06-identity-authentication/mfa-enrollment-and-challenge.md) — requiring stronger authentication for sensitive accounts or step-up actions.
- [OIDC Authorization Code with PKCE](recipes/06-identity-authentication/oidc-authorization-code-with-pkce.md) — adding social login, enterprise SSO, or federated authentication through an identity provider.
- [Passkeys WebAuthn](recipes/06-identity-authentication/passkeys-webauthn.md) — adding phishing-resistant authentication or step-up for high-value accounts.
- [Passwordless Magic Link](recipes/06-identity-authentication/passwordless-magic-link.md) — authenticating users by emailing a one-time login link.

## 07-passwords-secrets
- [API Key Management](recipes/07-passwords-secrets/api-key-management.md) — external clients, integrations, or internal services need programmatic access.
- [Password Hashing and Policy](recipes/07-passwords-secrets/password-hashing-and-policy.md) — creating, changing, storing, or validating passwords.
- [Password Reset](recipes/07-passwords-secrets/password-reset.md) — users need to set a new password after forgetting the old one.
- [Secret Manager Integration](recipes/07-passwords-secrets/secret-manager-integration.md) — applications need database credentials, API keys, signing keys, webhook secrets, or encryption keys.
- [Secret Rotation](recipes/07-passwords-secrets/secret-rotation.md) — changing database passwords, API keys, signing keys, webhook secrets, or encryption keys with minimal downtime.

## 08-authorization-sessions
- [CSRF Protection](recipes/08-authorization-sessions/csrf-protection.md) — browser session cookies authenticate state-changing requests.
- [Cookie Session](recipes/08-authorization-sessions/cookie-session.md) — browser users need authenticated sessions.
- [Object-Level Authorization](recipes/08-authorization-sessions/object-level-authorization.md) — users access specific records: projects, files, invoices, messages, exports, admin objects.
- [RBAC and Permission Checks](recipes/08-authorization-sessions/rbac-and-permission-checks.md) — users have roles or permissions that control actions.
- [Tenant Isolation](recipes/08-authorization-sessions/tenant-isolation.md) — one app serves multiple organizations, workspaces, customers, or tenants.

## 09-web-security
- [CORS and Security Headers](recipes/09-web-security/cors-and-security-headers.md) — serving browser apps, public APIs used by browsers, embedded apps, or cross-origin clients.
- [File Upload Security](recipes/09-web-security/file-upload-security.md) — users upload files, images, documents, CSVs, archives, or media.
- [Input Validation and Output Encoding](recipes/09-web-security/input-validation-and-output-encoding.md) — handling untrusted input or rendering output into HTML, JavaScript, SQL, shell, URLs, templates, CSV, or logs.
- [Rate Limiting and Abuse Controls](recipes/09-web-security/rate-limiting-and-abuse-controls.md) — protecting login, password reset, signup, APIs, expensive searches, webhooks, exports, or messaging endpoints.
- [SQL Injection Prevention](recipes/09-web-security/sql-injection-prevention.md) — building queries from user input, filters, sorting, reporting, or admin search.
- [SSRF and Safe URL Fetching](recipes/09-web-security/ssrf-and-safe-url-fetching.md) — the app fetches URLs supplied by users, webhooks, integrations, importers, URL previews, or image processors.
- [Webhook Signature Verification](recipes/09-web-security/webhook-signature-verification.md) — receiving webhooks from payment providers, identity providers, SaaS tools, or partner systems.
- [XSS and Content Security Policy](recipes/09-web-security/xss-and-content-security-policy.md) — rendering web pages, user content, rich text, markdown, templates, or script-heavy frontends.

## 10-backups-dr
- [Backup and Restore](recipes/10-backups-dr/backup-and-restore.md) — protecting databases, object storage, configuration, search indexes, queues, and critical app state.
- [Point in Time Recovery](recipes/10-backups-dr/point-in-time-recovery.md) — recovering from accidental deletion, corruption, bad deploy, or ransomware within a time window.
- [Tenant Level Restore](recipes/10-backups-dr/tenant-level-restore.md) — a single tenant/customer needs recovery without rolling back the whole system.

## 11-observability
- [Audit Logging](recipes/11-observability/audit-logging.md) — tracking security-sensitive or business-critical actions.
- [Health Readiness and Liveness Checks](recipes/11-observability/health-readiness-and-liveness-checks.md) — running web apps/workers behind load balancers, orchestrators, or uptime monitors.
- [Metrics and Golden Signals](recipes/11-observability/metrics-and-golden-signals.md) — monitoring production services, APIs, workers, queues, and integrations.
- [Structured Logging and Correlation IDs](recipes/11-observability/structured-logging-and-correlation-ids.md) — handling HTTP requests, jobs, messages, integrations, admin actions, or security events.

## 12-deployment-release
- [Blue Green and Canary Deploy](recipes/12-deployment-release/blue-green-and-canary-deploy.md) — reducing release risk by shifting traffic gradually or switching between two environments.
- [Database-Compatible Deploy](recipes/12-deployment-release/database-compatible-deploy.md) — deploying app changes that depend on schema/data changes.
- [Release Checklist](recipes/12-deployment-release/release-checklist.md) — shipping production changes.

## 13-performance-resilience
- [Bulkheads and Backpressure](recipes/13-performance-resilience/bulkheads-and-backpressure.md) — one workload or dependency failure could exhaust shared resources.
- [Cache Aside](recipes/13-performance-resilience/cache-aside.md) — a read-heavy expensive value can tolerate bounded staleness.
- [Timeouts Retries and Circuit Breakers](recipes/13-performance-resilience/timeouts-retries-and-circuit-breakers.md) — calling external services, databases, queues, caches, or internal HTTP APIs.

## 14-integrations-webhooks
- [External API Client](recipes/14-integrations-webhooks/external-api-client.md) — calling vendors or internal services over HTTP/RPC.
- [Transactional Email](recipes/14-integrations-webhooks/transactional-email.md) — sending account, security, billing, receipt, password reset, or product emails.
- [Webhook Sender](recipes/14-integrations-webhooks/webhook-sender.md) — notifying external customers/partners about events in your app.

## 15-files-media
- [Direct to Object Storage Upload](recipes/15-files-media/direct-to-object-storage-upload.md) — users upload large or many files.
- [Signed URL Private Download](recipes/15-files-media/signed-url-private-download.md) — serving private files from object storage/CDN.

## 16-admin-multitenancy-privacy
- [Admin Impersonation](recipes/16-admin-multitenancy-privacy/admin-impersonation.md) — support staff need to view or act as a user to debug issues.
- [Break Glass Access](recipes/16-admin-multitenancy-privacy/break-glass-access.md) — emergency production access is needed during incidents.
- [Data Classification](recipes/16-admin-multitenancy-privacy/data-classification.md) — adding new fields, logs, analytics, events, exports, or integrations.
- [User Data Export and Deletion](recipes/16-admin-multitenancy-privacy/user-data-export-and-deletion.md) — users, tenants, or regulations require access, portability, deletion, or anonymization workflows.

## 17-supply-chain
- [CI CD Hardening](recipes/17-supply-chain/ci-cd-hardening.md) — configuring automated builds, tests, deployments, package publishing, or infrastructure changes.
- [Dependency Update Workflow](recipes/17-supply-chain/dependency-update-workflow.md) — adding or updating libraries, packages, frameworks, build plugins, or actions.
- [SBOM Provenance and Build Integrity](recipes/17-supply-chain/sbom-provenance-and-build-integrity.md) — building deployable artifacts, containers, libraries, or regulated/customer-distributed software.

## 18-testing
- [Authorization Test Matrix](recipes/18-testing/authorization-test-matrix.md) — adding or changing roles, permissions, tenant boundaries, admin actions, exports, or object routes.
- [Backup Restore Test](recipes/18-testing/backup-restore-test.md) — validating backup and disaster recovery capabilities.
- [Idempotency and Retry Test](recipes/18-testing/idempotency-and-retry-test.md) — testing operations that may be retried: APIs, jobs, webhooks, payments, messages, external calls.
- [Migration Test](recipes/18-testing/migration-test.md) — schema/data migrations may affect production data.

## 19-frontend
- [Form Validation and Submission](recipes/19-frontend/form-validation-and-submission.md) — building forms for create/update/login/reset/admin actions.
- [Frontend Auth Guard](recipes/19-frontend/frontend-auth-guard.md) — hiding routes or UI from unauthenticated/unauthorized users.
- [Loading Empty Error and Optimistic States](recipes/19-frontend/loading-empty-error-and-optimistic-states.md) — building frontend screens backed by APIs.

## 20-time-locale-money
- [Decimal Money Amounts](recipes/20-time-locale-money/decimal-money-amounts.md) — handling prices, payments, invoices, credits, taxes, balances, or currency conversion.
- [UTC Storage and User Timezones](recipes/20-time-locale-money/utc-storage-and-user-timezones.md) — storing timestamps, scheduling jobs, filtering by date, displaying dates, or billing/reporting by period.

## 21-pattern-catalog
- [CQRS and Event Sourcing Caution](recipes/21-pattern-catalog/cqrs-and-event-sourcing-caution.md) — there is a strong need for separate write/read models, audit/replay, temporal queries, or high-scale projections.
- [Command and Query Handlers](recipes/21-pattern-catalog/command-and-query-handlers.md) — use cases need clearer separation between state-changing commands and read-only queries.
- [Factory Strategy and Policy Object](recipes/21-pattern-catalog/factory-strategy-and-policy-object.md) — behavior genuinely varies by type/provider/tenant and direct conditionals have become hard to read.
- [State Machine](recipes/21-pattern-catalog/state-machine.md) — an entity has explicit states and only certain transitions are valid.
