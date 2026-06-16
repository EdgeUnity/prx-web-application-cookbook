# Security Review Checklist

Use for changes touching auth, identity, secrets, payments, files, admin, tenant data, exports, webhooks, or integrations.

- [ ] Authentication flow is explicit.
- [ ] Authorization is checked for the specific object/action.
- [ ] Tenant isolation is tested.
- [ ] Inputs are validated at the server boundary.
- [ ] Output encoding or parameterization is context-appropriate.
- [ ] Secrets/tokens/passwords are not logged.
- [ ] Sessions/tokens rotate or revoke on credential changes.
- [ ] Idempotency exists for retryable writes.
- [ ] Webhooks are signed and replay-protected.
- [ ] File uploads/downloads are authorized and scoped.
- [ ] Admin/support actions are audited.
- [ ] Data retention/export/delete implications are handled.
- [ ] Monitoring and alerting cover the risky path.
