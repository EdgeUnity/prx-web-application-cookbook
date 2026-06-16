---
id: utc-storage-and-user-timezones
title: "UTC Storage and User Timezones"
category: "Time Locale and Money"
tags: [time, timezone, scheduling]
security_critical: false
overengineering_risk: low
---

# UTC Storage and User Timezones

**Category:** Time Locale and Money  
**Use when:** storing timestamps, scheduling jobs, filtering by date, displaying dates, or billing/reporting by period.

## Problem

Timezone bugs break billing, reports, reminders, and date filters, especially around daylight saving and month boundaries.

## Do Not Use When

- The data has no temporal, currency, locale, or scheduling behavior.
- An existing domain type already enforces the rule.
- A custom date/money type would bypass platform or library guarantees.

## Simple Default Pattern

Store instants in UTC. Store user/tenant timezone separately for display and schedules. Use half-open intervals for ranges.

## Implementation Steps

1. Store created_at/updated_at as UTC instants.
2. Store timezone ID like `Asia/Tokyo`, not offset, for schedules.
3. Convert at display boundary.
4. Use `[start, end)` date ranges.
5. Test DST and month-end.

## Implementation Sketch

```text
# Date filter for user's local day:
local_start = datetime(2026, 6, 15, tzinfo=user_tz)
local_end = local_start + timedelta(days=1)
utc_start = local_start.astimezone(UTC)
utc_end = local_end.astimezone(UTC)
WHERE occurred_at >= utc_start AND occurred_at < utc_end
```

## Security Checklist

- Avoid using client-provided timezone for authorization or billing without storing validated user preference.
- Logs should use UTC for incident correlation.

## Testing Checklist

- DST transition.
- Month/year boundary.
- User timezone display.
- Half-open range no duplicates/misses.

## Operational Checklist

- Use UTC in logs/metrics.
- Document timezone of scheduled jobs.

## Common Mistakes

- Store local time without timezone.
- Use offsets instead of timezone IDs for recurring events.
- Inclusive end dates.
- Server local timezone assumptions.

## Agent Instructions

- When adding date filters, use half-open intervals.

## References

- [Twelve-Factor App](https://12factor.net/)
