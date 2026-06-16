---
id: frontend-auth-guard
title: "Frontend Auth Guard"
category: "Frontend Web Patterns"
tags: [frontend, auth, routing]
security_critical: false
overengineering_risk: medium
---

# Frontend Auth Guard

**Category:** Frontend Web Patterns  
**Use when:** hiding routes or UI from unauthenticated/unauthorized users.

## Problem

Frontend auth guards improve UX but do not secure data or actions.

## Do Not Use When

- Server-side behavior or security is missing; fix that first.
- The state is static and has no user interaction.
- The pattern would duplicate existing component conventions.

## Simple Default Pattern

Use frontend guards for navigation and UX only. Server must enforce authentication and authorization for every API/data request.

## Implementation Steps

1. Load current user/session state.
2. Redirect unauthenticated users.
3. Hide UI for unavailable actions.
4. Handle expired sessions.
5. Ensure API rejects unauthorized requests independently.

## Implementation Sketch

```text
route_guard(route, session):
  if not session.authenticated:
    redirect_to_login(return_to=route)
  elif not session.can_view(route):
    show_not_found_or_forbidden()
  else:
    render_route()
```

## Security Checklist

- Never rely on hidden buttons or routes for authorization.
- Do not store sensitive tokens in localStorage unless threat model accepts it.
- Handle logout/session expiry cleanly.

## Testing Checklist

- Unauthenticated user redirected.
- API rejects forbidden action even if UI calls it.
- Expired session prompts reauth.
- Role changes reflected after refresh.

## Operational Checklist

- Track auth-related frontend errors.
- Avoid leaking private page data in initial HTML.

## Common Mistakes

- Server endpoint trusts frontend role.
- Protected data preloaded before auth check.
- Logout only clears UI state.
- LocalStorage tokens exposed to XSS.

## Agent Instructions

- Any frontend auth guard must be paired with server-side auth tests.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
