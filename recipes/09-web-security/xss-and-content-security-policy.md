---
id: xss-and-content-security-policy
title: "XSS and Content Security Policy"
category: "Web Security Basics"
tags: [xss, csp, frontend-security]
security_critical: true
overengineering_risk: medium
---

# XSS and Content Security Policy

**Category:** Web Security Basics  
**Use when:** rendering web pages, user content, rich text, markdown, templates, or script-heavy frontends.

## Problem

XSS lets attackers run code in the user’s browser, steal sessions/tokens, and perform actions as the user.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Use autoescaping templates/frameworks, avoid dangerous HTML sinks, sanitize allowed rich text, and add CSP as defense-in-depth.

## Implementation Steps

1. Keep framework autoescape enabled.
2. Avoid raw HTML insertion.
3. Sanitize rich text with a proven allowlist sanitizer.
4. Set CSP with nonces/hashes where feasible.
5. Keep tokens out of JS-readable storage when possible.

## Implementation Sketch

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-<random-per-response>';
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
```

## Security Checklist

- Use per-response nonces if inline scripts are required.
- Do not store session tokens in localStorage without explicit risk acceptance.
- Sanitize markdown/rich text server-side or at trusted render boundary.

## Testing Checklist

- Injected script in user content does not execute.
- CSP present on HTML responses.
- Dangerous HTML sinks are linted or reviewed.

## Operational Checklist

- Report CSP violations to a monitored endpoint if practical.
- Track XSS/security regressions.

## Common Mistakes

- Turning off escaping for convenience.
- Regex-based HTML sanitization.
- CSP with unsafe-inline as permanent policy.
- Rendering user upload from app origin.

## Agent Instructions

- Do not add raw HTML rendering unless the recipe includes sanitizer and tests.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
