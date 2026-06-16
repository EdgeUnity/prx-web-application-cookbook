# Operational Review Checklist

- [ ] Logs include request/job/message correlation IDs.
- [ ] Logs avoid secrets and sensitive payloads.
- [ ] Metrics cover latency, traffic, errors, and saturation where applicable.
- [ ] External calls have timeouts and bounded retries.
- [ ] Queue/job behavior has retry, DLQ, and idempotency.
- [ ] Backups/restore coverage updated for new persistent state.
- [ ] Secret rotation path documented for new secrets.
- [ ] Rollback or roll-forward path documented.
- [ ] Health/readiness impact understood.
- [ ] Owner/on-call impact clear.
