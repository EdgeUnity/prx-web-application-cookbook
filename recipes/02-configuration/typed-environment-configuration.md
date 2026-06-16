---
id: typed-environment-configuration
title: "Typed Environment Configuration"
category: "Configuration"
tags: [config, environment, startup]
security_critical: false
overengineering_risk: medium
---

# Typed Environment Configuration

**Category:** Configuration  
**Use when:** loading runtime settings for a web app, worker, job runner, or CLI.

## Problem

Stringly-typed configuration causes production bugs: missing variables, wrong booleans, invalid URLs, weak defaults, and staging/prod drift.

## Do Not Use When

- The value is a secret; use secret management instead.
- The value is not environment-specific or runtime-dependent.
- A flag/config entry has no owner, expiry, or cleanup plan.

## Simple Default Pattern

Read config from environment or platform secret/config mechanisms, validate and coerce it at startup, then pass a typed config object.

## Implementation Steps

1. List required and optional settings.
2. Validate required settings at process startup.
3. Coerce types: URLs, integers, booleans, durations, enums.
4. Fail fast on invalid config.
5. Expose sanitized config summary for debugging.

## Implementation Sketch

```text
@dataclass(frozen=True)
class AppConfig:
    database_url: str
    redis_url: str
    session_cookie_secure: bool
    request_timeout_seconds: int

def load_config(env):
    return AppConfig(
        database_url=require(env, "DATABASE_URL"),
        redis_url=require(env, "REDIS_URL"),
        session_cookie_secure=parse_bool(env.get("SESSION_COOKIE_SECURE", "true")),
        request_timeout_seconds=parse_int(env.get("REQUEST_TIMEOUT_SECONDS", "10"), min=1, max=60),
    )
```

## Security Checklist

- Treat secrets as secret references or secret values, not normal config to print.
- Default secure options to on in production.
- Reject unknown environment names if behavior changes by environment.

## Testing Checklist

- Test missing required config fails startup.
- Test boolean/duration parsing.
- Test production security defaults.

## Operational Checklist

- Print a sanitized startup config summary.
- Document all required settings in the repo.
- Keep staging close to production.

## Common Mistakes

- Silent fallback to local defaults in production.
- Logging full config objects.
- Using unchecked strings for durations/booleans.
- Feature flags with no owner/removal date.

## Agent Instructions

- Do not add a config framework just to read five variables.
- Do not hide required config behind defaults.

## References

- [Twelve-Factor App](https://12factor.net/)
