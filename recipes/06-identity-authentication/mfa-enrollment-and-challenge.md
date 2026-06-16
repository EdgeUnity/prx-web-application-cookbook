---
id: mfa-enrollment-and-challenge
title: "MFA Enrollment and Challenge"
category: "Identity and Authentication"
tags: [mfa, identity, authentication]
security_critical: true
overengineering_risk: high
---

# MFA Enrollment and Challenge

**Category:** Identity and Authentication  
**Use when:** requiring stronger authentication for sensitive accounts or step-up actions.

## Problem

MFA improves security but weak enrollment/reset workflows can become the easiest path to account takeover.

## Do Not Use When

- A trusted identity provider already owns this flow.
- The recovery, session, and threat model are not defined.
- You cannot test token/session edge cases safely.

## Simple Default Pattern

Support phishing-resistant methods where possible, require reauthentication for enrollment, provide recovery codes, and audit resets.

## Implementation Steps

1. Require fresh authentication before enrolling MFA.
2. Verify the new factor before marking active.
3. Generate recovery codes once and store hashed.
4. Challenge on risky login or protected action.
5. Make reset a controlled workflow.

## Implementation Sketch

```text
enroll_mfa(user, factor):
  require_recent_login(user)
  secret = create_factor_secret(factor)
  require_successful_challenge(user, secret)
  save_factor(user.id, secret)
  audit("mfa.enrolled", user.id)

challenge(user, action):
  if action.requires_step_up:
    require_valid_factor(user)
```

## Security Checklist

- Prefer passkeys/security keys for high-risk users.
- Do not allow support to disable MFA without audit/approval.
- Rate-limit MFA challenges.
- Rotate sessions after enrollment or reset.

## Testing Checklist

- Cannot enroll without fresh auth.
- Unverified factor cannot satisfy MFA.
- Recovery code is single-use.
- MFA reset revokes sessions.

## Operational Checklist

- Audit enroll, challenge success/failure, recovery code use, reset.
- Monitor MFA fatigue patterns.

## Common Mistakes

- MFA reset weaker than login.
- SMS as only factor for high-risk accounts.
- No recovery path.
- Support bypass with no audit.

## Agent Instructions

- Do not add MFA UI only; the server must enforce step-up state.

## References

- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
