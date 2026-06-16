# Agent Usage Examples

## Implement a new API endpoint

```text
Use the cookbook. Relevant recipes:
- recipes/03-api-design/rest-endpoint-shape.md
- recipes/03-api-design/request-validation-and-error-responses.md
- recipes/08-authorization-sessions/object-level-authorization.md
- recipes/11-observability/structured-logging-and-correlation-ids.md

Implement the smallest endpoint that follows local patterns. Add tests for success, validation failure, unauthorized/forbidden, and tenant isolation.
```

## Add a webhook receiver

```text
Use:
- recipes/09-web-security/webhook-signature-verification.md
- recipes/05-messaging-async/inbox-and-idempotent-consumer.md
- recipes/18-testing/idempotency-and-retry-test.md

Do not process unsigned requests. Do not assume exactly-once delivery.
```

## Refactor an overengineered area

```text
Use the relevant recipe and preserve behavior. Remove speculative layers. Keep the PR small. Do not create new frameworks, registries, or service locators.
```
