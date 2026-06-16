---
id: metrics-and-golden-signals
title: "Metrics and Golden Signals"
category: "Observability"
tags: [metrics, sre, observability]
security_critical: false
overengineering_risk: low
---

# Metrics and Golden Signals

**Category:** Observability  
**Use when:** monitoring production services, APIs, workers, queues, and integrations.

## Problem

Metrics often track what is easy rather than what users feel.

## Do Not Use When

- The signal is not actionable and has no owner.
- Existing logs, metrics, or traces already answer the operational question.
- Adding instrumentation would expose sensitive data.

## Simple Default Pattern

Start with latency, traffic, errors, and saturation for user-facing systems. Add business and dependency metrics where they explain user impact.

## Implementation Steps

1. Define service-level user-visible operations.
2. Measure request/job volume.
3. Measure success/error counts.
4. Measure latency percentiles.
5. Measure saturation: queue depth, worker utilization, DB pool, CPU/memory.
6. Create alerts tied to action.

## Implementation Sketch

```text
http_requests_total{route,method,status}
http_request_duration_seconds{route,method}
queue_depth{queue}
job_failures_total{job_name}
external_api_duration_seconds{provider,operation}
```

## Security Checklist

- Avoid labels with raw user IDs, emails, tokens, or high-cardinality sensitive values.
- Protect metrics endpoints.

## Testing Checklist

- Metrics emitted on success and failure.
- Labels bounded and documented.
- Health checks do not fake success when dependencies are down.

## Operational Checklist

- Dashboard golden signals.
- Alert on burn rate/SLO symptoms.
- Review noisy alerts.

## Common Mistakes

- Averages only, no percentiles.
- High-cardinality labels.
- No queue/dependency metrics.
- Alerts nobody owns.

## Agent Instructions

- When adding a critical endpoint/job, add or reuse relevant metrics.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
