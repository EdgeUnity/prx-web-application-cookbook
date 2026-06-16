---
id: ci-cd-hardening
title: "CI CD Hardening"
category: "Supply Chain and Dependencies"
tags: [ci-cd, supply-chain, security]
security_critical: true
overengineering_risk: high
---

# CI CD Hardening

**Category:** Supply Chain and Dependencies  
**Use when:** configuring automated builds, tests, deployments, package publishing, or infrastructure changes.

## Problem

CI/CD systems often have broad secrets and production deploy rights, making them high-value targets.

## Do Not Use When

- No dependency, build, release, or runtime component changes.
- Existing automated controls already cover the risk.
- The team cannot assign ownership or an emergency patch path.

## Simple Default Pattern

Use protected branches, least-privilege tokens, environment approvals, pinned actions/images, isolated untrusted PR builds, and audited deployments.

## Implementation Steps

1. Map workflows and secrets.
2. Limit secrets to needed jobs/environments.
3. Pin actions/images.
4. Use protected branch/review rules.
5. Separate build/test/deploy permissions.
6. Require approvals for production.
7. Audit releases.

## Implementation Sketch

```text
pipeline:
  checkout_pinned_sources()
  install_from_locked_dependencies()
  run_tests_and_scans()
  build_artifact()
  sign_or_attest_artifact()
  deploy_with_least_privilege()
```

## Security Checklist

- Never expose production secrets to untrusted PRs.
- Use OIDC/federated short-lived deploy credentials where available.
- Restrict who can modify workflows.
- Pin third-party actions by commit SHA where appropriate.

## Testing Checklist

- PR from fork cannot access secrets.
- Deploy requires approval.
- Workflow changes require review.

## Operational Checklist

- Review CI secrets regularly.
- Monitor failed/blocked deploys.
- Have incident path for compromised pipeline.

## Common Mistakes

- One all-powerful CI token.
- Secrets available to every job.
- Unpinned actions.
- No review on workflow file changes.
- Deploy from any branch.

## Agent Instructions

- Do not loosen CI permissions to fix a failing build; identify the missing specific permission.

## References

- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
