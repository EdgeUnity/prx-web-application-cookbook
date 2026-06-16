---
id: sbom-provenance-and-build-integrity
title: "SBOM Provenance and Build Integrity"
category: "Supply Chain and Dependencies"
tags: [sbom, provenance, build, supply-chain]
security_critical: true
overengineering_risk: high
---

# SBOM Provenance and Build Integrity

**Category:** Supply Chain and Dependencies  
**Use when:** building deployable artifacts, containers, libraries, or regulated/customer-distributed software.

## Problem

Teams need to know what is in a build and prove where it came from.

## Do Not Use When

- No dependency, build, release, or runtime component changes.
- Existing automated controls already cover the risk.
- The team cannot assign ownership or an emergency patch path.

## Simple Default Pattern

Generate SBOMs, pin dependencies, produce build provenance/attestations where supported, sign artifacts, and retain build metadata.

## Implementation Steps

1. Generate SBOM during CI.
2. Pin dependency versions.
3. Record source commit and build environment.
4. Sign artifact/container if supported.
5. Store provenance metadata.
6. Scan artifact before deploy.

## Implementation Sketch

```text
build_release():
  install_from_lockfile()
  generate_sbom()
  build_artifact()
  attach_provenance()
  sign_artifact()
  publish_to_trusted_registry()
```

## Security Checklist

- Protect CI signing keys.
- Use ephemeral/least-privilege build credentials.
- Prevent unreviewed code from releasing artifacts.

## Testing Checklist

- SBOM generated and attached.
- Artifact source commit matches build.
- Unsigned artifacts rejected where policy requires.

## Operational Checklist

- Retain SBOM/provenance with releases.
- Monitor deployed versions for newly disclosed CVEs.

## Common Mistakes

- SBOM only for source, not final artifact.
- Build can fetch floating dependencies.
- Signing key exposed to PR builds.
- No mapping from deploy to commit.

## Agent Instructions

- When changing CI build, preserve SBOM/provenance steps.

## References

- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
