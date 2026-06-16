---
id: singleton-for-process-wide-resources
title: "Singleton for Process-Wide Resources"
category: "Architecture"
tags: [singleton, architecture, dependencies]
security_critical: false
overengineering_risk: high
---

# Singleton for Process-Wide Resources

**Category:** Architecture  
**Use when:** one immutable or long-lived process-wide resource is genuinely shared: logger, metrics client, config object, connection pool, or clock provider.

## Problem

Singletons can remove repeated setup code, but they often become hidden mutable global state.

## Do Not Use When

- The value changes per request, user, tenant, test, or job.
- The object contains mutable business state.
- The singleton makes tests order-dependent.
- You are hiding a dependency only to avoid passing it explicitly.

## Simple Default Pattern

Use a singleton only for process-wide infrastructure. Keep business state out. Make initialization explicit and fail fast.

## Implementation Steps

1. List why the resource is process-wide.
2. Initialize once at startup.
3. Expose a tiny accessor or pass the resource into modules that need it.
4. For tests, provide reset/override only in test support code.
5. Document lifetime and thread/process behavior.

## Implementation Sketch

```text
_config = None

def init_config(env):
    global _config
    if _config is not None:
        raise RuntimeError("config already initialized")
    _config = load_and_validate_config(env)

def get_config():
    if _config is None:
        raise RuntimeError("config not initialized")
    return _config
```

## Security Checklist

- Do not store current user, tenant, request, or auth claims in a singleton.
- Do not store secrets in a way that causes accidental repr/logging.
- Protect singleton initialization from partial states.

## Testing Checklist

- Test startup failure for missing config.
- Test that request-specific state is not stored globally.
- Reset singleton state between tests only in test utilities.

## Operational Checklist

- Make startup validation fail fast.
- Log initialization status without printing secrets.

## Common Mistakes

- Singleton as a service locator.
- Singleton with mutable business cache and no invalidation.
- Thread-local request state masquerading as singleton.
- Global auth context.

## Agent Instructions

- Before adding a singleton, explain why explicit dependency passing is worse for this case.
- Do not create a generic container for one singleton.

## References

- [Twelve-Factor App](https://12factor.net/)
