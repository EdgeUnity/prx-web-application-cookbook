# Pull Request Checklist

## Recipe Usage

- [ ] Relevant cookbook recipe(s) identified.
- [ ] `Do Not Use When` checked.
- [ ] Implementation uses the simplest sufficient pattern.
- [ ] No speculative abstraction added.

## Security

- [ ] Authentication/authorization reviewed.
- [ ] Object-level and tenant-level access checked.
- [ ] Inputs validated and outputs encoded.
- [ ] Secrets are not logged, committed, or exposed.
- [ ] Sensitive actions audited.

## Reliability

- [ ] Idempotency handled for retries/duplicates.
- [ ] Timeouts/retries are bounded.
- [ ] Failure modes are explicit.
- [ ] Backups/restore/deletion impact considered.

## Tests

- [ ] Success path.
- [ ] Failure path.
- [ ] Authorization/tenant path.
- [ ] Retry/idempotency path where relevant.
- [ ] Migration/restore path where relevant.

## Operations

- [ ] Logs/metrics/traces added or confirmed.
- [ ] Rollback or roll-forward path documented.
- [ ] Feature flags have owner/removal plan.
- [ ] New data/secrets have owner and lifecycle notes.
