---
id: passkeys-webauthn
title: "Passkeys WebAuthn"
category: "Identity and Authentication"
tags: [passkeys, webauthn, identity, authentication]
security_critical: true
overengineering_risk: high
---

# Passkeys WebAuthn

**Category:** Identity and Authentication  
**Use when:** adding phishing-resistant authentication or step-up for high-value accounts.

## Problem

Passkeys reduce password and phishing risk but require careful challenge handling, origin/RP ID validation, credential storage, and recovery design.

## Do Not Use When

- A trusted identity provider already owns this flow.
- The recovery, session, and threat model are not defined.
- You cannot test token/session edge cases safely.

## Simple Default Pattern

Use a WebAuthn library. Store public credential ID, public key, sign counter/backup state if exposed by library, user handle, and RP ID. Challenges must be random, short-lived, and single-use.

## Implementation Steps

1. Generate registration challenge server-side.
2. Verify attestation/registration response with correct RP ID and origin.
3. Store credential public data.
4. Generate authentication challenge.
5. Verify assertion signature, challenge, origin, RP ID, and user binding.
6. Create session/step-up result.

## Implementation Sketch

```text
begin_registration(user):
  challenge = create_challenge(user.id)
  return public_key_options(challenge)

finish_registration(user, response):
  credential = verify_attestation(response, expected_challenge, rp_id)
  store_public_key(user.id, credential)

login(response):
  credential = verify_assertion(response, expected_challenge, rp_id)
  create_session(credential.user_id)
```

## Security Checklist

- Validate origin and RP ID.
- Make challenges single-use and expiring.
- Allow multiple credentials per user.
- Design account recovery to be at least as strong as normal login.

## Testing Checklist

- Registration rejects wrong origin/RP ID.
- Authentication challenge cannot be reused.
- Credential for user A cannot authenticate user B.
- Recovery path audited.

## Operational Checklist

- Audit credential add/remove/use.
- Monitor failed assertion reasons.
- Support user device replacement.

## Common Mistakes

- Treating passkey as frontend-only.
- No recovery strategy.
- Only one credential per user.
- Skipping origin validation.
- Storing private keys server-side.

## Agent Instructions

- Do not implement WebAuthn protocol primitives yourself; use maintained libraries.

## References

- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/)
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
