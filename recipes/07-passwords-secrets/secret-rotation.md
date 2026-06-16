---
id: secret-rotation
title: "Secret Rotation"
category: "Passwords and Secrets"
tags: [secrets, rotation, operations]
security_critical: true
overengineering_risk: high
---

# Secret Rotation

**Category:** Passwords and Secrets  
**Use when:** changing database passwords, API keys, signing keys, webhook secrets, or encryption keys with minimal downtime.

## Problem

Many systems can create secrets but cannot safely rotate them, leading to stale credentials and risky emergency responses.

## Do Not Use When

- A managed identity or secret platform already owns this concern.
- The value is not actually secret or credential material.
- There is no owner, rotation, revocation, or recovery path.

## Simple Default Pattern

Support overlapping old/new secrets, deploy consumers first, rotate producers second, verify, then revoke old.

## Implementation Steps

1. Identify consumers/producers.
2. Add support for multiple active secrets when needed.
3. Deploy code/config that can read new secret.
4. Switch producer/provider to new secret.
5. Verify traffic uses new secret.
6. Revoke old secret.
7. Record completion.

## Implementation Sketch

```text
rotate_secret(name):
  new_version = secret_manager.create_version(name)
  deploy_read_old_write_new(name, new_version)
  verify_clients_use(new_version)
  disable_old_version_after_grace_period(name)
  audit("secret.rotated", name)
```

## Security Checklist

- Limit overlap window.
- Audit all changes.
- Avoid emailing/chatting secret values.
- Rotate immediately after exposure.

## Testing Checklist

- App accepts new secret.
- Webhook verification accepts old+new during transition if needed.
- Old secret rejected after revocation.

## Operational Checklist

- Runbook includes owner, commands, rollback, validation queries.
- Monitor auth failures during rotation.
- Schedule periodic rotation where required.

## Common Mistakes

- Big-bang rotation with no rollback.
- No inventory of consumers.
- Old secrets left active forever.
- Rotation not tested until incident.

## Agent Instructions

- When adding a secret, include how to rotate it.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
