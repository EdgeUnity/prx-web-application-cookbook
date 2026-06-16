---
id: timeouts-retries-and-circuit-breakers
title: "Timeouts Retries and Circuit Breakers"
category: "Performance and Resilience"
tags: [resilience, timeouts, retries, circuit-breaker]
security_critical: false
overengineering_risk: high
---

# Timeouts Retries and Circuit Breakers

**Category:** Performance and Resilience  
**Use when:** calling external services, databases, queues, caches, or internal HTTP APIs.

## Problem

Default network timeouts are often too long or infinite. Retries without limits cause cascading failure.

## Do Not Use When

- The bottleneck or failure mode has not been measured.
- The pattern would mask a correctness problem.
- Retries, caches, or breakers would create stale data or duplicate side effects.

## Simple Default Pattern

Set explicit timeouts, retry only safe/idempotent operations with jitter, and use a circuit breaker or fast-fail when a dependency is unhealthy.

## Implementation Steps

1. Set connect and total timeout below caller timeout.
2. Classify retryable errors.
3. Use exponential backoff with jitter.
4. Limit attempts and total elapsed time.
5. Add circuit breaker for recurring failures.
6. Return degraded response if possible.

## Implementation Sketch

```text
timeout: 3s
max_attempts: 3
backoff: 100ms, 300ms, 900ms + jitter
retry_on: timeout, 502, 503, 504, rate_limited
do_not_retry: 400, 401, 403, validation_error
```

## Security Checklist

- Do not retry auth failures.
- Avoid including credentials in retry logs.
- Fail closed for security-critical dependencies.

## Testing Checklist

- Timeout path returns controlled error.
- Retry only retryable failures.
- Circuit opens after threshold.
- Idempotent side effect not duplicated.

## Operational Checklist

- Monitor dependency latency/errors, retry rate, circuit state.
- Alert on sustained open circuits.

## Common Mistakes

- No timeouts.
- Retrying POST payment without idempotency.
- Caller timeout shorter than downstream total retry time.
- Circuit breaker hides permanent config error.

## Agent Instructions

- When adding a network call, include timeout and failure handling in the same change.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
