---
id: rate-limiting-and-abuse-controls
title: "Rate Limiting and Abuse Controls"
category: "Web Security Basics"
tags: [rate-limit, abuse, security]
security_critical: true
overengineering_risk: medium
---

# Rate Limiting and Abuse Controls

**Category:** Web Security Basics  
**Use when:** protecting login, password reset, signup, APIs, expensive searches, webhooks, exports, or messaging endpoints.

## Problem

Unbounded actions invite brute force, scraping, spam, resource exhaustion, and cost attacks.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Rate-limit by the most relevant actor dimensions: user/account, tenant, API key, IP, device, endpoint, and cost unit.

## Implementation Steps

1. Define abuse case.
2. Choose identity dimensions.
3. Choose fixed/sliding/token bucket.
4. Return clear retry response.
5. Add allowlist/blocklist only with review.
6. Measure false positives.

## Implementation Sketch

```text
limit_key = f"login:{normalized_email}:{client_ip_prefix}"
if not limiter.allow(limit_key, limit=5, window="10m"):
    raise TooManyRequests(retry_after=600)
```

## Security Checklist

- Do not rely on IP only for login/account abuse.
- Protect unauthenticated endpoints more aggressively.
- Avoid rate-limit bypass through alternate routes.

## Testing Checklist

- Limit triggers after threshold.
- Separate users/tenants don't block each other accidentally.
- Headers/retry response correct.

## Operational Checklist

- Dashboard limit hits and top offenders.
- Emergency block/allow controls with audit.
- Review false positives.

## Common Mistakes

- Global limit that harms all users.
- No limit on password reset emails.
- No cost-based limit for exports/search.
- Limits stored only in process memory across many servers.

## Agent Instructions

- Add abuse controls when adding endpoints that send email, create accounts, authenticate, export data, or call expensive services.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
