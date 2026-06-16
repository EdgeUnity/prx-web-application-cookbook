---
id: modular-monolith-boundaries
title: "Modular Monolith Boundaries"
category: "Architecture"
tags: [architecture, modular-monolith, boundaries]
security_critical: false
overengineering_risk: high
---

# Modular Monolith Boundaries

**Category:** Architecture  
**Use when:** a monolith is correct, but the codebase needs clearer internal ownership.

## Problem

A monolith fails when every module reaches into every other module. Modular boundaries preserve monolith simplicity while making the code easier to evolve.

## Do Not Use When

- A local function or module is clearer than a new layer.
- There is only one call site and no real boundary to protect.
- The pattern would make control flow harder to follow.

## Simple Default Pattern

Define modules by business capability, not technical layer alone. Each module owns its data access, use cases, and internal helpers; other modules call public functions only.

## Implementation Steps

1. Identify business capabilities.
2. Create public module entrypoints.
3. Move private implementation behind those entrypoints.
4. Prevent cross-module imports into private internals.
5. Add tests around public behavior.

## Implementation Sketch

```text
src/modules/
  billing/
    public.py
    models.py
    use_cases.py
    repository.py
    _stripe_client.py
  accounts/
    public.py
    models.py
    use_cases.py
    repository.py

# Allowed:
from modules.billing.public import create_invoice

# Avoid:
from modules.billing._stripe_client import ...
```

## Security Checklist

- Keep authorization policy close to the public use case.
- Do not let modules bypass tenant/user checks by importing repositories directly.

## Testing Checklist

- Test module public APIs.
- Add import-boundary checks if the language/tooling supports them.

## Operational Checklist

- Track module-level owners for risky areas like billing, identity, and admin.

## Common Mistakes

- Recreating distributed-system complexity inside one repo.
- Creating shared abstractions every module must use.
- Letting database tables become the only boundary.

## Agent Instructions

- When refactoring, prefer module public APIs over cross-module internal imports.
- Do not add a service registry; direct imports are clearer.

## References

- [Twelve-Factor App](https://12factor.net/)
