---
id: background-job
title: "Background Job"
category: "Messaging and Async Work"
tags: [jobs, async, workers]
security_critical: false
overengineering_risk: high
---

# Background Job

**Category:** Messaging and Async Work  
**Use when:** work is slow, retryable, scheduled, or not required for the immediate HTTP response.

## Problem

Doing slow work in requests causes timeouts. Moving work to jobs without ownership/idempotency causes duplicate or lost work.

## Do Not Use When

- Synchronous code is fast and reliable enough for the user request.
- The operation cannot be made idempotent.
- The team cannot monitor retries, lag, dead letters, or replay.

## Simple Default Pattern

Create a named job with explicit payload, idempotency key, retry policy, timeout, and observability.

## Implementation Steps

1. Define the job purpose and payload.
2. Keep payload small: IDs not full records.
3. Make handler idempotent.
4. Set timeout and retry/backoff.
5. Emit logs/metrics.
6. Handle cancellation/shutdown.

## Implementation Sketch

```text
enqueue("send_welcome_email", {"user_id": user.id}, key=f"welcome:{user.id}")

def handle_send_welcome_email(job):
    user = users.get(job.payload["user_id"])
    if emails.already_sent("welcome", user.id):
        return
    email_client.send_welcome(user.email)
    emails.mark_sent("welcome", user.id)
```

## Security Checklist

- Authorize before enqueueing or store sufficient actor context for authorization at execution.
- Do not put secrets or large PII payloads in job bodies.
- Validate job payloads like external input.

## Testing Checklist

- Handler is idempotent.
- Retry behavior for temporary failures.
- Poison message goes to DLQ or failure table.

## Operational Checklist

- Track queue depth, job latency, failures, retries, dead letters.
- Implement graceful worker shutdown.

## Common Mistakes

- Full objects in job payloads.
- No idempotency.
- Infinite retries.
- No owner for failed jobs.
- Jobs bypass authorization/tenant scope.

## Agent Instructions

- Do not introduce a queue if the task can finish reliably inside the request and has no retry/latency need.

## References

- [Twelve-Factor App](https://12factor.net/)
