---
id: account-recovery
title: "Account Recovery"
category: "Identity and Authentication"
tags: [identity, recovery, security]
security_critical: true
overengineering_risk: high
---

# Account Recovery

**Category:** Identity and Authentication  
**Use when:** users need to regain access after lost password, MFA device, passkey, or SSO change.

## Problem

Account recovery is often weaker than login and becomes the easiest account takeover route.

## Do Not Use When

- A trusted identity provider already owns this flow.
- The recovery, session, and threat model are not defined.
- You cannot test token/session edge cases safely.

## Simple Default Pattern

Separate recovery by account type/risk. Use short-lived single-use tokens, recovery codes, step-up, admin approval for high-risk accounts, and session revocation after recovery.

## Implementation Steps

1. Classify account risk.
2. Define recovery factors allowed.
3. Generate one-time recovery proof.
4. Verify proof and risk signals.
5. Change credential/factor.
6. Revoke old sessions/tokens.
7. Audit and notify.

## Implementation Sketch

```text
request_recovery(email):
  user = find_user_by_email(email)
  if user:
    token = create_one_time_token(user.id, short_ttl)
    send_recovery_message(user.email, token)
  return generic_success()

complete_recovery(token, new_factor):
  user = verify_one_time_token(token)
  update_recovery_target(user, new_factor)
  revoke_old_sessions(user.id)
  audit("account.recovered", user.id)
```

## Security Checklist

- Do not reveal account existence during recovery request.
- Revoke sessions after credential or MFA reset.
- Notify user of recovery actions.
- Require approval for admin/high-risk account recovery.

## Testing Checklist

- Token single-use and expiry.
- Recovery revokes sessions.
- MFA reset cannot be performed without required proof.
- Support/admin recovery is audited.

## Operational Checklist

- Monitor recovery volume and failure rates.
- Alert on recovery for privileged accounts.
- Have support scripts/checklists.

## Common Mistakes

- Support can reset MFA without approval.
- Password reset does not revoke sessions.
- Recovery emails leak private info.
- Tokens logged or reused.

## Agent Instructions

- Do not add a recovery shortcut for tests/admins in production code.

## References

- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
