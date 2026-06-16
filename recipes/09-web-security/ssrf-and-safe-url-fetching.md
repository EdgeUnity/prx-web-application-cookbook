---
id: ssrf-and-safe-url-fetching
title: "SSRF and Safe URL Fetching"
category: "Web Security Basics"
tags: [ssrf, url-fetching, security]
security_critical: true
overengineering_risk: medium
---

# SSRF and Safe URL Fetching

**Category:** Web Security Basics  
**Use when:** the app fetches URLs supplied by users, webhooks, integrations, importers, URL previews, or image processors.

## Problem

SSRF lets attackers make the server access internal networks, metadata services, or protected resources.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Avoid arbitrary server-side URL fetching. If required, allowlist destinations or enforce strict URL parsing, DNS/IP checks, protocol limits, redirects policy, and network egress controls.

## Implementation Steps

1. Ask whether server-side fetching is necessary.
2. Allowlist hostnames when possible.
3. Reject private/link-local/internal IPs.
4. Resolve DNS safely and re-check after redirects.
5. Limit protocols to http/https.
6. Set timeouts and size limits.
7. Fetch through egress proxy if available.

## Implementation Sketch

```text
fetch_user_url(url):
  parsed = parse_and_validate(url)
  require_scheme(parsed, ["https"])
  ip = resolve_once(parsed.host)
  reject_private_or_metadata_ip(ip)
  response = http_get(parsed, timeout=short, max_bytes=limit)
  return safe_extract(response)
```

## Security Checklist

- Block metadata service addresses.
- Reject file://, gopher://, ftp:// and unexpected schemes.
- Limit redirects and validate each target.
- Do not send internal credentials to user-supplied URLs.

## Testing Checklist

- Private IP URL rejected.
- DNS rebinding-like host rejected where testable.
- Redirect to internal address rejected.
- Large/slow response aborted.

## Operational Checklist

- Log attempted blocked destinations.
- Monitor egress anomalies.
- Use network policy/firewall to enforce blocks.

## Common Mistakes

- Regex URL validation.
- Checking hostname but not resolved IP.
- Following redirects blindly.
- URL previewer with internal network access.

## Agent Instructions

- Do not add URL fetching from user input without SSRF controls.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
