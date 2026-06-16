---
id: dependency-update-workflow
title: "Dependency Update Workflow"
category: "Supply Chain and Dependencies"
tags: [dependencies, supply-chain, security]
security_critical: true
overengineering_risk: high
---

# Dependency Update Workflow

**Category:** Supply Chain and Dependencies  
**Use when:** adding or updating libraries, packages, frameworks, build plugins, or actions.

## Problem

Dependencies introduce vulnerabilities, license obligations, maintenance risk, and transitive supply-chain exposure.

## Do Not Use When

- No dependency, build, release, or runtime component changes.
- Existing automated controls already cover the risk.
- The team cannot assign ownership or an emergency patch path.

## Simple Default Pattern

Prefer existing dependencies. For new dependencies, check maintenance, license, security posture, size, transitive tree, and replacement cost. Update with tests and lockfile changes.

## Implementation Steps

1. Ask whether standard library/existing dependency is enough.
2. Review package source/maintainers/activity.
3. Check license and known vulnerabilities.
4. Pin/lock version.
5. Run tests.
6. Record why dependency is needed.

## Implementation Sketch

```text
update_dependency(package, version):
  inspect_changelog_and_risk()
  update_lockfile()
  run_tests_and_vulnerability_scan()
  deploy_canary_if_risky()
  record_owner_and_rollback()
```

## Security Checklist

- Scan direct and transitive dependencies.
- Pin GitHub Actions/build plugins.
- Avoid install scripts from untrusted packages.
- Use least-privilege CI tokens.

## Testing Checklist

- Run test suite after update.
- Add regression test for behavior relying on dependency.
- Check bundle size/performance if frontend.

## Operational Checklist

- Track dependency owner.
- Set update cadence.
- Have emergency patch path.

## Common Mistakes

- Adding package for tiny helper.
- Ignoring transitive dependencies.
- Unpinned CI actions.
- No license review.
- Dependency with no maintainer.

## Agent Instructions

- Do not add a new dependency unless the benefit is immediate and significant.

## References

- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
