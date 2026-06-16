---
id: cache-aside
title: "Cache Aside"
category: "Performance and Resilience"
tags: [cache, performance]
security_critical: false
overengineering_risk: medium
---

# Cache Aside

**Category:** Performance and Resilience  
**Use when:** a read-heavy expensive value can tolerate bounded staleness.

## Problem

Caching can improve performance but easily leaks data, returns stale values, or creates stampedes.

## Do Not Use When

- The bottleneck or failure mode has not been measured.
- The pattern would mask a correctness problem.
- Retries, caches, or breakers would create stale data or duplicate side effects.

## Simple Default Pattern

Read from cache; on miss read source of truth; store with TTL; invalidate/update on writes where required. Scope keys by tenant/user/permission where data is not public.

## Implementation Steps

1. Define cacheable value and staleness tolerance.
2. Choose key with tenant/user scope.
3. Set TTL.
4. Use request coalescing/lock for hot misses if needed.
5. Invalidate on writes or accept TTL staleness.
6. Measure hit rate.

## Implementation Sketch

```text
key = f"tenant:{tenant_id}:project:{project_id}:summary"
value = cache.get(key)
if value is None:
    value = compute_summary(project_id)
    cache.set(key, value, ttl=300)
return value
```

## Security Checklist

- Do not cache personalized data under public/shared keys.
- Include authorization-relevant dimensions in key.
- Avoid storing secrets in cache.

## Testing Checklist

- Tenant/user A cannot receive B's cached data.
- Cache miss/hit behavior.
- Invalidation or TTL behavior.

## Operational Checklist

- Monitor hit rate, evictions, latency, stale errors.
- Protect cache from stampedes.

## Common Mistakes

- Key missing tenant/user.
- No TTL.
- Caching auth decisions without invalidation.
- Retry storm on cache outage.

## Agent Instructions

- Do not add cache until there is a performance need or clear expensive computation.

## References

- [Google SRE Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/)
