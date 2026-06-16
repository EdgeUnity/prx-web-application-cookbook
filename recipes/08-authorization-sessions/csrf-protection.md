---
id: csrf-protection
title: "CSRF Protection"
category: "Authorization and Sessions"
tags: [csrf, sessions, browser-security]
security_critical: true
overengineering_risk: medium
---

# CSRF Protection

**Category:** Authorization and Sessions  
**Use when:** browser session cookies authenticate state-changing requests.

## Problem

Browsers attach cookies automatically. Without CSRF protection, another site may trigger authenticated state-changing requests.

## Do Not Use When

- The operation has no authenticated user, session, tenant, or object state.
- The framework already provides this control and only needs configuration.
- A simpler explicit check is clearer than a generic policy engine.

## Simple Default Pattern

Use SameSite cookies plus server-validated CSRF tokens for cookie-authenticated unsafe methods. Do not rely on CORS alone.

## Implementation Steps

1. Identify unsafe methods: POST/PATCH/PUT/DELETE.
2. Generate CSRF token bound to session.
3. Embed token in forms or require custom header.
4. Validate token server-side.
5. Exempt only endpoints that cannot use cookies and have another auth/signature model.

## Implementation Sketch

```text
render_form(session):
  token = csrf.issue(session.id)
  return form(hidden_csrf=token)

handle_post(request):
  require_same_site_cookie_policy()
  require_csrf_token(request.session.id, request.form.csrf)
  perform_state_change()
```

## Security Checklist

- SameSite is defense-in-depth, not always a complete replacement.
- Do not accept CSRF tokens from cookies alone without binding/double-submit safeguards.
- Protect login/logout and account-change actions.

## Testing Checklist

- Unsafe method without token rejected.
- Valid token accepted.
- Cross-site form post rejected.
- Token rotates with session where appropriate.

## Operational Checklist

- Track CSRF failures by route to detect broken clients or attacks.

## Common Mistakes

- CORS mistaken for CSRF protection.
- GET endpoints with side effects.
- CSRF disabled globally for API convenience.
- Tokens logged in URLs.

## Agent Instructions

- If using cookie auth, add CSRF handling when adding a state-changing endpoint.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
