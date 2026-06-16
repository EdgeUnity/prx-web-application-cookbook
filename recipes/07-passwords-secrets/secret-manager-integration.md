---
id: secret-manager-integration
title: "Secret Manager Integration"
category: "Passwords and Secrets"
tags: [secrets, configuration, security]
security_critical: true
overengineering_risk: high
---

# Secret Manager Integration

**Category:** Passwords and Secrets  
**Use when:** applications need database credentials, API keys, signing keys, webhook secrets, or encryption keys.

## Problem

Secrets leak through source control, logs, CI, local files, screenshots, frontend bundles, and build artifacts.

## Do Not Use When

- A managed identity or secret platform already owns this concern.
- The value is not actually secret or credential material.
- There is no owner, rotation, revocation, or recovery path.

## Simple Default Pattern

Store secrets in a managed secret store or platform secret mechanism. Load at runtime, restrict access, rotate, and redact.

## Implementation Steps

1. Inventory required secrets.
2. Assign owner and rotation policy.
3. Store in secret manager.
4. Grant least privilege by runtime identity.
5. Load at startup or on demand.
6. Redact values in logs/errors.
7. Document rotation procedure.

## Implementation Sketch

```text
startup():
  config = load_non_secret_config()
  secrets = secret_manager.fetch_required(config.secret_names)
  validate_required(secrets)
  start_app(config, secrets)

use_secret(name):
  return secret_provider.current(name)
```

## Security Checklist

- Never commit secrets.
- Never expose secrets to frontend bundles.
- Use separate secrets per environment.
- Audit secret reads/changes.
- Use short-lived credentials where possible.

## Testing Checklist

- Startup fails clearly when required secret missing.
- Redaction prevents secret appearing in logs.
- Local dev uses sample values or developer-specific secrets.

## Operational Checklist

- Rotate secrets on schedule and after suspected exposure.
- Track owner, purpose, creation, expiry.
- Test emergency revocation.

## Common Mistakes

- Shared long-lived API keys.
- .env files committed.
- Secrets printed in config dumps.
- No tested rotation path.
- One production secret used by all services.

## Agent Instructions

- When adding a secret, also add owner, storage location, rotation notes, and redaction test.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
