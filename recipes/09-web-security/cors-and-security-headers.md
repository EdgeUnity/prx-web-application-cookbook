---
id: cors-and-security-headers
title: "CORS and Security Headers"
category: "Web Security Basics"
tags: [cors, headers, browser-security]
security_critical: true
overengineering_risk: medium
---

# CORS and Security Headers

**Category:** Web Security Basics  
**Use when:** serving browser apps, public APIs used by browsers, embedded apps, or cross-origin clients.

## Problem

Incorrect CORS and missing browser security headers can expose credentials, enable clickjacking, or weaken XSS defenses.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Set explicit allowed origins, never wildcard with credentials, and add baseline security headers for HTML/API responses.

## Implementation Steps

1. List real browser origins.
2. Allow exact origins only.
3. Set credentials only when needed.
4. Return Vary: Origin for dynamic origin responses.
5. Set security headers centrally.
6. Test preflight and credential behavior.

## Implementation Sketch

```text
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Vary: Origin

Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Frame-Options or CSP frame-ancestors
Referrer-Policy: strict-origin-when-cross-origin
```

## Security Checklist

- Do not use `*` with credentials.
- CORS is not authorization.
- Use frame-ancestors to prevent clickjacking.
- Set HSTS only when HTTPS is ready for all subdomains.

## Testing Checklist

- Disallowed origin rejected.
- Allowed origin works.
- Credentialed requests do not allow wildcard.
- Headers present on HTML and sensitive responses.

## Operational Checklist

- Track CORS failures after frontend/domain changes.
- Document approved origins and owners.

## Common Mistakes

- Reflecting any Origin header.
- Assuming CORS protects server-to-server APIs.
- Wildcard origins in production.
- Headers missing on error responses.

## Agent Instructions

- Do not loosen CORS to fix a frontend bug; identify the correct origin and credential mode.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
