---
id: api-key-management
title: "API Key Management"
category: "Passwords and Secrets"
tags: [api-keys, secrets, authorization]
security_critical: true
overengineering_risk: high
---

# API Key Management

**Category:** Passwords and Secrets  
**Use when:** external clients, integrations, or internal services need programmatic access.

## Problem

API keys become permanent bearer credentials unless scoped, hashed, rotated, and monitored.

## Do Not Use When

- A managed identity or secret platform already owns this concern.
- The value is not actually secret or credential material.
- There is no owner, rotation, revocation, or recovery path.

## Simple Default Pattern

Issue prefix+secret keys, store only hash of secret, scope permissions, show full key once, support expiration, rotation, revocation, and usage logs.

## Implementation Steps

1. Define key owner and scopes.
2. Generate high-entropy secret.
3. Store hash and display prefix.
4. Show full key once.
5. Authenticate by hash lookup.
6. Authorize by scope and tenant.
7. Log usage metadata.
8. Support revoke/rotate.

## Suggested Data Shape

```sql
CREATE TABLE api_keys (
  id UUID PRIMARY KEY,
  owner_id UUID NOT NULL,
  prefix TEXT NOT NULL UNIQUE,
  secret_hash TEXT NOT NULL,
  scopes TEXT[] NOT NULL,
  expires_at TIMESTAMP NULL,
  revoked_at TIMESTAMP NULL,
  last_used_at TIMESTAMP NULL
);
```

## Implementation Sketch

```text
create_api_key(owner, scopes, expires_at):
  raw_key = random_secret()
  store(hash(raw_key), owner, scopes, expires_at)
  audit("api_key.created", owner.id)
  return raw_key  # shown once

authenticate_api_key(raw_key):
  record = find_by_hash(hash(raw_key))
  require_active(record)
  return principal(record.owner_id, record.scopes)
```

## Security Checklist

- Store only hash of API key secret.
- Rate-limit per key.
- Scope keys narrowly.
- Do not allow keys to manage their own scopes unless intended.
- Redact keys in logs.

## Testing Checklist

- Revoked/expired keys rejected.
- Wrong scope rejected.
- Key secret shown only at creation.
- Hash lookup works.

## Operational Checklist

- Usage dashboard.
- Unused key review.
- Expiration/rotation reminders.
- Emergency revoke path.

## Common Mistakes

- Storing plaintext keys.
- One key per tenant shared forever.
- No scopes.
- No usage logging.
- Key leaks through URL query strings.

## Agent Instructions

- Do not treat API key authentication as authorization; scopes and object checks still matter.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
