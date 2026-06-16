---
id: signed-url-private-download
title: "Signed URL Private Download"
category: "Files and Media"
tags: [files, downloads, signed-url]
security_critical: true
overengineering_risk: medium
---

# Signed URL Private Download

**Category:** Files and Media  
**Use when:** serving private files from object storage/CDN.

## Problem

Private file downloads often bypass app authorization when URLs are predictable or long-lived.

## Do Not Use When

- The file is never user-supplied, shared, or persistent.
- Existing file handling already enforces size, type, malware, and access controls.
- You cannot validate, scan, authorize, or revoke access.

## Simple Default Pattern

Authorize through app first, then issue short-lived signed URL scoped to object and action.

## Implementation Steps

1. Resolve file metadata by ID and tenant.
2. Authorize actor for file read.
3. Generate short-lived signed URL.
4. Log/audit if sensitive.
5. Optionally proxy for very sensitive files.

## Implementation Sketch

```text
request_download(user, file_id):
  file = require_authorized_file(user, file_id)
  return storage.signed_get_url(file.storage_key, ttl=short)
```

## Security Checklist

- Do not expose raw bucket paths if not needed.
- Short expiry.
- Include content-disposition safely.
- Ensure object path is tenant-scoped.
- Revoke/delete object when access removed if URLs may remain valid briefly.

## Testing Checklist

- Unauthorized user cannot get signed URL.
- Expired URL fails.
- Wrong tenant file rejected.
- Filename cannot inject headers.

## Operational Checklist

- Track download volume.
- Audit sensitive exports/downloads.
- Set CDN/object logs retention if needed.

## Common Mistakes

- Public bucket for private files.
- Long-lived signed URLs.
- Guessable paths.
- Authorization only in frontend.

## Agent Instructions

- Before issuing a file URL, check object-level authorization.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
