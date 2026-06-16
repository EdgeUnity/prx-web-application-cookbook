# Start Here

Use this cookbook when adding, reviewing, or simplifying web application behavior.

## Fast Path

1. Open [`ROUTE_BY_TASK.md`](ROUTE_BY_TASK.md).
2. Pick the closest task.
3. Open only the listed recipes that apply.
4. Apply [`guidance/BASELINE_CHECKS.md`](guidance/BASELINE_CHECKS.md) when the task touches security, data, auth, deployment, messaging, integrations, backups, or operations.
5. Ship the smallest secure implementation that satisfies the current need.

## Pick the Right Recipe

A good cookbook does not ask you to cook everything. It helps you pick the right recipe for the occasion.

- simple feature: one primary recipe;
- feature crossing boundaries: two or three recipes;
- high-risk auth/security/data change: recipe plus baseline plus review checklist;
- multi-step refactor or design: use the master router.

## When Multiple Recipes Apply

Many web app changes cross boundaries. A payment webhook may require:

- `09-web-security/webhook-signature-verification.md`
- `03-api-design/idempotency-keys.md`
- `05-messaging-async/inbox-and-idempotent-consumer.md`
- `11-observability/audit-logging.md`
- `18-testing/idempotency-and-retry-test.md`

Prefer a small implementation that satisfies all relevant safety properties.

## Standard Review Questions

- What behavior changes?
- What behavior is preserved?
- What user, tenant, and object authorization is required?
- What happens on retry, duplicate delivery, or double-submit?
- What happens when an external dependency is down?
- What appears in logs, metrics, traces, and audit logs?
- How do we back up, restore, rotate, revoke, or delete the data/secrets involved?
