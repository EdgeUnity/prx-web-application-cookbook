---
id: factory-strategy-and-policy-object
title: "Factory Strategy and Policy Object"
category: "Pattern Catalog"
tags: [patterns, factory, strategy, policy]
security_critical: false
overengineering_risk: high
---

# Factory Strategy and Policy Object

**Category:** Pattern Catalog  
**Use when:** behavior genuinely varies by type/provider/tenant and direct conditionals have become hard to read.

## Problem

These patterns are useful but often overused before there is real variation.

## Do Not Use When

- A direct function or simple conditional is clearer.
- There is only one real implementation or state.
- The pattern would hide business behavior behind generic machinery.

## Simple Default Pattern

Start with direct conditionals. Extract strategy/policy only when there are multiple active variants or a policy is complex and central.

## Implementation Steps

1. Identify real variants.
2. Name interface by behavior, not implementation.
3. Keep factory mapping explicit.
4. Keep strategies small.
5. Test each variant and default/unknown case.

## Implementation Sketch

```text
POLICIES = {
    "standard": StandardBillingPolicy(),
    "enterprise": EnterpriseBillingPolicy(),
}

def billing_policy_for(plan_type):
    try:
        return POLICIES[plan_type]
    except KeyError:
        raise UnknownPlanType(plan_type)
```

## Security Checklist

- Policy objects used for authorization/billing must be tested with deny/failure cases.
- Do not let tenant/user input select arbitrary class names.

## Testing Checklist

- Each variant behavior.
- Unknown variant fails safely.
- Factory mapping explicit.

## Operational Checklist

- Document owner for each variant.
- Track stale variants.

## Common Mistakes

- Factory for one implementation.
- Dynamic class loading from user input.
- Interface explosion.
- Strategy hiding simple logic.

## Agent Instructions

- Do not introduce factory/strategy until the second real implementation exists.

## References

- Project conventions and local implementation patterns.
