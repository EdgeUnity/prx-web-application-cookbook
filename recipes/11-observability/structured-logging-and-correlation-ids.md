---
id: structured-logging-and-correlation-ids
title: "Structured Logging and Correlation IDs"
category: "Observability"
tags: [logging, observability, correlation]
security_critical: false
overengineering_risk: low
---

# Structured Logging and Correlation IDs

**Category:** Observability  
**Use when:** handling HTTP requests, jobs, messages, integrations, admin actions, or security events.

## Problem

Plain text logs without request/job correlation make incidents slow and painful.

## Do Not Use When

- The signal is not actionable and has no owner.
- Existing logs, metrics, or traces already answer the operational question.
- Adding instrumentation would expose sensitive data.

## Simple Default Pattern

Emit structured logs with request_id/correlation_id, actor/tenant/resource IDs where safe, event name, status, latency, and error class.

## Implementation Steps

1. Generate or accept request ID at boundary.
2. Propagate to downstream calls/jobs/messages.
3. Log structured events.
4. Redact secrets/PII.
5. Return request ID in error responses.

## Implementation Sketch

```text
{
  "level": "info",
  "event": "project.created",
  "request_id": "req_123",
  "tenant_id": "tenant_1",
  "actor_id": "user_1",
  "project_id": "proj_1",
  "duration_ms": 42
}
```

## Security Checklist

- Do not log passwords, tokens, API keys, secret config, raw authorization headers, or sensitive payloads.
- Consider hashing/truncating identifiers if logs leave controlled environments.

## Testing Checklist

- Request ID present in logs and response headers.
- Sensitive fields redacted.
- Job logs include correlation/message ID.

## Operational Checklist

- Define retention by log type.
- Search dashboards for request ID.
- Alert on error-rate symptoms, not every single exception.

## Common Mistakes

- Logging full request/response bodies.
- No correlation through jobs.
- Different request ID names per service.
- Logs only around failures.

## Agent Instructions

- Add log fields, not string concatenation.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
