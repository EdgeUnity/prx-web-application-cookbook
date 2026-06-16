---
id: bulkheads-and-backpressure
title: "Bulkheads and Backpressure"
category: "Performance and Resilience"
tags: [resilience, backpressure, bulkhead]
security_critical: false
overengineering_risk: high
---

# Bulkheads and Backpressure

**Category:** Performance and Resilience  
**Use when:** one workload or dependency failure could exhaust shared resources.

## Problem

Without isolation, one slow endpoint, tenant, queue, or provider can starve the whole app.

## Do Not Use When

- The bottleneck or failure mode has not been measured.
- The pattern would mask a correctness problem.
- Retries, caches, or breakers would create stale data or duplicate side effects.

## Simple Default Pattern

Limit concurrency and queue sizes per workload/dependency/tenant. Fail fast or shed load before the whole system collapses.

## Implementation Steps

1. Identify shared bottleneck.
2. Create separate pools/queues/limits for risky workloads.
3. Set max concurrency and queue length.
4. Return retryable response when overloaded.
5. Monitor saturation.

## Implementation Sketch

```text
handle_work(request):
  if queue_depth_too_high(): reject_or_degrade()
  with semaphore(limit_for_dependency):
    call_dependency(timeout=short)

worker_loop():
  process_at_configured_concurrency()
  stop_accepting_when_shutdown_requested()
```

## Security Checklist

- Do not let one tenant consume all shared workers.
- Rate-limit unauthenticated or expensive workloads.

## Testing Checklist

- Limit reached causes controlled failure.
- Other workloads continue under one dependency failure.
- High-volume tenant does not starve others if tenant isolation required.

## Operational Checklist

- Dashboard saturation: pools, queues, CPU/memory, DB connections.
- Alert on sustained saturation.

## Common Mistakes

- One unbounded queue for everything.
- No per-tenant limits.
- Increasing worker count until DB collapses.
- No timeout on queue wait.

## Agent Instructions

- Do not solve saturation only by adding retries.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
