---
id: oidc-authorization-code-with-pkce
title: "OIDC Authorization Code with PKCE"
category: "Identity and Authentication"
tags: [oidc, oauth, sso, identity]
security_critical: true
overengineering_risk: high
---

# OIDC Authorization Code with PKCE

**Category:** Identity and Authentication  
**Use when:** adding social login, enterprise SSO, or federated authentication through an identity provider.

## Problem

OAuth/OIDC bugs commonly come from missing state/nonce validation, accepting wrong issuer/audience, insecure redirect handling, or old flows.

## Do Not Use When

- A trusted identity provider already owns this flow.
- The recovery, session, and threat model are not defined.
- You cannot test token/session edge cases safely.

## Simple Default Pattern

Use Authorization Code flow with PKCE. Validate state, nonce, issuer, audience, signature, expiry, and redirect URI. Map external identity to a local account deliberately.

## Implementation Steps

1. Register exact redirect URIs.
2. Generate state, nonce, and PKCE verifier per login attempt.
3. Redirect to provider.
4. Validate callback state.
5. Exchange code server-side.
6. Validate ID token claims/signature.
7. Link or create local account.
8. Create local session.

## Implementation Sketch

```text
callback:
  require state == stored_state
  exchange code with code_verifier
  fetch/validate provider keys
  validate id_token:
    iss == configured_issuer
    aud includes client_id
    exp/iat acceptable
    nonce == stored_nonce
    signature valid
  local_user = link_identity(provider, sub)
  create_session(local_user)
```

## Security Checklist

- Do not use implicit flow for new browser apps.
- Validate issuer and audience for every token.
- Use provider `sub` plus issuer as stable identity; email alone is not identity.
- Protect against tenant/provider mix-up.

## Testing Checklist

- Invalid state rejected.
- Wrong issuer/audience rejected.
- Expired token rejected.
- Email change does not take over another account.
- Multi-tenant provider config mix-up test.

## Operational Checklist

- Audit identity link/unlink events.
- Monitor callback failures by reason.
- Have runbook for provider key rotation/outage.

## Common Mistakes

- Treating OAuth access token as login proof without OIDC validation.
- Skipping nonce.
- Wildcard redirect URIs.
- Linking accounts by unverified email.
- Using one global provider config for all tenants.

## Agent Instructions

- Use a mature OIDC client library; do not hand-roll JWT/OIDC validation.

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 9700 OAuth 2.0 Security BCP](https://datatracker.ietf.org/doc/rfc9700/)
