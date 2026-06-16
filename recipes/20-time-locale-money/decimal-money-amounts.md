---
id: decimal-money-amounts
title: "Decimal Money Amounts"
category: "Time Locale and Money"
tags: [money, currency, billing]
security_critical: false
overengineering_risk: medium
---

# Decimal Money Amounts

**Category:** Time Locale and Money  
**Use when:** handling prices, payments, invoices, credits, taxes, balances, or currency conversion.

## Problem

Floating point money calculations create rounding errors and billing disputes.

## Do Not Use When

- The data has no temporal, currency, locale, or scheduling behavior.
- An existing domain type already enforces the rule.
- A custom date/money type would bypass platform or library guarantees.

## Simple Default Pattern

Use integer minor units for single-currency amounts or decimal fixed-point types with explicit currency and rounding rules.

## Implementation Steps

1. Represent amount and currency together.
2. Avoid binary floats.
3. Define rounding mode.
4. Store tax/discount calculation inputs.
5. Make idempotent payment operations.
6. Audit changes.

## Implementation Sketch

```text
@dataclass(frozen=True)
class Money:
    amount_minor: int  # cents, yen, etc. according to currency metadata
    currency: str      # ISO 4217 code

invoice_total = sum(line.amount_minor for line in lines)
```

## Security Checklist

- Do not trust client-provided prices/totals.
- Recompute totals server-side.
- Audit manual billing adjustments.

## Testing Checklist

- Rounding examples.
- Currency mismatch rejected.
- Client tampering with amount ignored/rejected.
- Idempotent charge test.

## Operational Checklist

- Reconciliation reports.
- Audit billing changes.
- Monitor payment failures/duplicates.

## Common Mistakes

- Float for currency.
- Amount without currency.
- Client-calculated total trusted.
- No rounding policy.
- Payment retry without idempotency.

## Agent Instructions

- Never use floating point for money.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
