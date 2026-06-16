# Baseline Checks

This file is shared on purpose. Recipe files list recipe-specific deltas; this file holds the common security, testing, and operational checks so agents do not spend tokens reading the same baseline text in every recipe.


Apply these to every recipe. Individual recipes should list only the checks that are specific to that pattern.

## Security

- Authorize the specific user, tenant, object, and action; do not rely only on routes, UI hiding, or controller names.
- Validate input at trust boundaries and encode output at the sink.
- Keep secrets, tokens, credentials, private data, and sensitive payloads out of logs, analytics, frontend bundles, error reports, traces, and screenshots.
- Use least privilege for users, services, jobs, CI/CD, and data stores.
- Prefer well-maintained framework or platform controls over custom security code.
- Fail closed when identity, authorization, validation, signature, or policy checks are uncertain.

## Testing

- Test the success path and at least one realistic failure path.
- Test authorization and tenant boundaries when user, tenant, organization, or object data is involved.
- Test retry, duplicate submission, and idempotency when the recipe can create side effects.
- Test validation failures with user-safe errors.
- Test rollback, migration, recovery, or cleanup paths when the change affects persistent data.
- Prefer narrow tests for the changed behavior over broad brittle end-to-end tests.

## Operations

- Log enough context to debug without logging secrets or sensitive payloads.
- Include correlation/request IDs where a user action crosses services, jobs, queues, or vendors.
- Track useful metrics for volume, failures, latency, saturation, retries, lag, and queue depth where relevant.
- Alert only on symptoms that need action and have an owner.
- Document rollback, recovery, rotation, replay, restore, or manual repair steps for production-impacting changes.
- Define data retention, deletion, and cleanup behavior when persistent records are introduced.
