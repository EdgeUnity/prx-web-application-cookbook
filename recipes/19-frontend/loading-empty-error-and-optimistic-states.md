---
id: loading-empty-error-and-optimistic-states
title: "Loading Empty Error and Optimistic States"
category: "Frontend Web Patterns"
tags: [frontend, ux, resilience]
security_critical: false
overengineering_risk: high
---

# Loading Empty Error and Optimistic States

**Category:** Frontend Web Patterns  
**Use when:** building frontend screens backed by APIs.

## Problem

Apps feel broken when loading, empty, error, and retry states are not designed.

## Do Not Use When

- Server-side behavior or security is missing; fix that first.
- The state is static and has no user interaction.
- The pattern would duplicate existing component conventions.

## Simple Default Pattern

For each data view, define loading, empty, success, error, permission denied, and stale/retry states. Use optimistic UI only for reversible/idempotent actions.

## Implementation Steps

1. List states.
2. Render skeleton/loading.
3. Render empty state with action if applicable.
4. Render error with retry/help.
5. For optimistic update, keep rollback snapshot.
6. Handle duplicate submit and out-of-order responses.

## Implementation Sketch

```text
load_screen():
  show_loading_state()
  result = fetch_data()
  if result.error: show_recoverable_error()
  elif result.items.empty: show_empty_state()
  else: render_items(result.items)

optimistic_update(action):
  apply_temporary_state()
  rollback_if_server_rejects()
```

## Security Checklist

- Do not display data from unauthorized failed responses.
- Permission denied should not leak private object details.
- Avoid exposing internal error details.

## Testing Checklist

- Each state renders.
- Optimistic failure rolls back.
- Out-of-order response handled.
- Permission denied state safe.

## Operational Checklist

- Track frontend error and retry rates.
- Add user-visible request ID for support when useful.

## Common Mistakes

- Spinner forever.
- Optimistic irreversible payment/delete without confirmation.
- Raw backend error displayed.
- No expired-session state.

## Agent Instructions

- When adding a screen, include non-happy states before finishing.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
