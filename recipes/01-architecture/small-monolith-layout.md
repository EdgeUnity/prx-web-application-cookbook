---
id: small-monolith-layout
title: "Small Monolith Layout"
category: "Architecture"
tags: [architecture, monolith, simplicity]
security_critical: false
overengineering_risk: high
---

# Small Monolith Layout

**Category:** Architecture  
**Use when:** starting or simplifying a web app where one deployable is enough.

## Problem

Small teams often split apps into services too early. A small monolith keeps deploy, auth, data consistency, and debugging simple until real scaling or ownership pressure appears.

## Do Not Use When

- Independent teams need separate deployment cadences now.
- Regulatory or blast-radius requirements require hard service boundaries.
- A subsystem has fundamentally different runtime needs.

## Simple Default Pattern

Use one application with clear internal modules: web/controller layer, application/use-case layer, domain logic, persistence, integrations, and workers.

## Implementation Steps

1. Create a shallow directory layout with obvious module names.
2. Keep framework glue at the edges.
3. Put business rules in use-case/domain modules.
4. Keep background jobs in the same repo but separate process entrypoint.
5. Add boundaries with imports and tests before creating services.

## Implementation Sketch

```text
src/
  app/
    web/             # routes/controllers, request parsing, response formatting
    domain/          # business rules and domain types
    use_cases/       # commands/actions the app performs
    persistence/     # database access and transactions
    integrations/    # external API clients
    workers/         # background jobs
    config/          # typed runtime config
tests/
  unit/
  integration/
  e2e/
migrations/
docs/
```

## Security Checklist

- Make auth and authorization reusable inside the monolith rather than per-controller copy/paste.
- Avoid shared mutable globals for request/user state.

## Testing Checklist

- Unit-test domain/use-case logic without booting the web framework.
- Integration-test routes with real auth boundaries.

## Operational Checklist

- Run web and worker processes from the same build artifact when possible.
- Keep one deploy pipeline until there is a real need to split.

## Common Mistakes

- Splitting services before you have stable module boundaries.
- Putting all logic in controllers.
- Creating a huge `utils` package.
- Sharing database tables with future services before ownership is clear.

## Agent Instructions

- Do not introduce microservices to make code look cleaner.
- If a file is too large, split by responsibility inside the monolith first.

## References

- [Twelve-Factor App](https://12factor.net/)
