---
id: password-hashing-and-policy
title: "Password Hashing and Policy"
category: "Passwords and Secrets"
tags: [passwords, hashing, nist]
security_critical: true
overengineering_risk: medium
---

# Password Hashing and Policy

**Category:** Passwords and Secrets  
**Use when:** creating, changing, storing, or validating passwords.

## Problem

Weak password policy and insecure storage create credential compromise risk.

## Do Not Use When

- A managed identity or secret platform already owns this concern.
- The value is not actually secret or credential material.
- There is no owner, rotation, revocation, or recovery path.

## Simple Default Pattern

Allow long passwords, block common/compromised passwords, avoid composition rules, rate-limit attempts, and hash with a modern slow password hashing function plus salt.

## Implementation Steps

1. Set minimum length appropriate to account type.
2. Allow long passwords and paste.
3. Check against breached/common password blocklist.
4. Hash using Argon2id/bcrypt/scrypt/PBKDF2 per platform guidance.
5. Store algorithm/cost for rehash upgrades.
6. Rate-limit verification attempts.

## Implementation Sketch

```text
password_hash = password_hasher.hash(password)
# Stored value should include algorithm/version/salt/cost/hash.
# On login:
if password_hasher.verify(password, stored_hash):
    if password_hasher.needs_rehash(stored_hash):
        accounts.update_hash(user.id, password_hasher.hash(password))
```

## Security Checklist

- Never store plaintext or reversible passwords.
- Do not truncate passwords silently.
- Do not require periodic password change without compromise/risk reason.
- Do not log password values.

## Testing Checklist

- Hash verify succeeds/fails correctly.
- Rehash migration path works.
- Common/breached password blocked.
- Long password accepted.

## Operational Checklist

- Monitor hash verification latency.
- Plan cost-factor upgrades.
- Have emergency forced reset process.

## Common Mistakes

- SHA/MD5/fast hashes.
- Password composition rules as main defense.
- Max length too small.
- Password in logs.
- No rehash upgrade.

## Agent Instructions

- Use a vetted password hashing library; never implement hashing primitives.

## References

- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
