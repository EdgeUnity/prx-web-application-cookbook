---
id: adapter-for-external-services
title: "Adapter for External Services"
category: "Architecture"
tags: [adapter, integrations, architecture]
security_critical: false
overengineering_risk: high
---

# Adapter for External Services

**Category:** Architecture  
**Use when:** wrapping a third-party API, payment provider, email vendor, identity provider, storage service, or queue client.

## Problem

Vendor SDK calls scattered through business logic make retries, errors, tests, and vendor replacement hard.

## Do Not Use When

- A local function or module is clearer than a new layer.
- There is only one call site and no real boundary to protect.
- The pattern would make control flow harder to follow.

## Simple Default Pattern

Create one small adapter per external service. Translate app requests into vendor calls and vendor responses/errors back into app-level results.

## Implementation Steps

1. Define the app-level operation names.
2. Wrap the vendor SDK in a narrow module.
3. Normalize errors.
4. Apply timeout/retry policy.
5. Expose fake/test implementation if needed.

## Implementation Sketch

```text
class EmailClient:
    def send_password_reset(self, *, to, reset_url):
        try:
            provider.send_template("password_reset", to=to, data={"url": reset_url})
        except ProviderRateLimited as e:
            raise TemporaryEmailFailure(str(e)) from e
        except ProviderRejected as e:
            raise PermanentEmailFailure(str(e)) from e
```

## Security Checklist

- Do not pass raw user input into vendor templates without validation/encoding.
- Keep API keys in secret storage.
- Redact provider responses before logging.

## Testing Checklist

- Unit-test business logic with a fake adapter.
- Integration-test adapter against sandbox when available.
- Test temporary and permanent failures.

## Operational Checklist

- Expose metrics for vendor latency, failures, retries, and rate limits.
- Document fallback behavior for vendor outage.

## Common Mistakes

- Wrapping every internal module with an adapter.
- Leaking vendor response models through the app.
- Retrying non-idempotent vendor calls blindly.

## Agent Instructions

- Do not build a plugin system unless there are multiple active providers now.

## References

- [Twelve-Factor App](https://12factor.net/)
