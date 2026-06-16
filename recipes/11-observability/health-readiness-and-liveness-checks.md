---
id: health-readiness-and-liveness-checks
title: "Health Readiness and Liveness Checks"
category: "Observability"
tags: [health-checks, readiness, operations]
security_critical: false
overengineering_risk: medium
---

# Health Readiness and Liveness Checks

**Category:** Observability  
**Use when:** running web apps/workers behind load balancers, orchestrators, or uptime monitors.

## Problem

A process can be alive but unable to serve traffic because dependencies, migrations, or config are broken.

## Do Not Use When

- The signal is not actionable and has no owner.
- Existing logs, metrics, or traces already answer the operational question.
- Adding instrumentation would expose sensitive data.

## Simple Default Pattern

Separate liveness from readiness. Liveness says process should be restarted. Readiness says process can receive traffic. Add deep synthetic checks for user-visible flows.

## Implementation Steps

1. Implement cheap liveness endpoint.
2. Implement readiness endpoint checking required local state and critical dependencies.
3. Avoid expensive dependency checks on every probe.
4. Add synthetic external check for end-to-end behavior.
5. Document failure meanings.

## Implementation Sketch

```text
GET /health/live   -> 200 if process event loop/thread is alive
GET /health/ready  -> 200 if app is initialized and can serve traffic
GET /health/deep   -> protected or internal synthetic check
```

## Security Checklist

- Do not expose secret config or dependency details publicly.
- Protect deep health endpoints.
- Rate-limit public health endpoints if needed.

## Testing Checklist

- Readiness fails before startup complete.
- Readiness fails when required dependency unavailable if that means no traffic should be sent.
- Liveness does not fail for every downstream blip.

## Operational Checklist

- Use readiness for deploy/load balancer.
- Use liveness carefully to avoid restart loops.
- Monitor synthetic checks.

## Common Mistakes

- One health endpoint does everything.
- Health always returns 200.
- Public health leaks versions/secrets.
- Liveness depends on flaky downstream service.

## Agent Instructions

- Do not make liveness call the database unless process should restart when DB is down.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
