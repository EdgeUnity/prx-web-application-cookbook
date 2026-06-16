---
id: direct-to-object-storage-upload
title: "Direct to Object Storage Upload"
category: "Files and Media"
tags: [files, uploads, object-storage]
security_critical: true
overengineering_risk: medium
---

# Direct to Object Storage Upload

**Category:** Files and Media  
**Use when:** users upload large or many files.

## Problem

Proxying large uploads through app servers increases load and failure modes.

## Do Not Use When

- The file is never user-supplied, shared, or persistent.
- Existing file handling already enforces size, type, malware, and access controls.
- You cannot validate, scan, authorize, or revoke access.

## Simple Default Pattern

Server authorizes and creates a short-lived upload URL/policy; client uploads directly; server receives completion event or confirms object before use.

## Implementation Steps

1. Authorize upload intent.
2. Create file record in pending state.
3. Generate short-lived upload URL with size/type limits where supported.
4. Client uploads directly.
5. Confirm object exists and validate metadata/scan.
6. Mark active.

## Implementation Sketch

```text
create_upload(user, metadata):
  require_authorized(user, "upload")
  validate_size_type_and_purpose(metadata)
  upload = create_pending_upload(user.id, metadata)
  return storage.signed_put_url(upload.storage_key, ttl=short)

complete_upload(upload_id):
  verify_object_exists(upload_id)
  scan_and_mark_available(upload_id)
```

## Security Checklist

- Scope object path by tenant/user.
- Use short expiry.
- Limit content size/type.
- Do not make pending uploads publicly readable.
- Scan before trusted processing.

## Testing Checklist

- Unauthorized user cannot get upload URL.
- Wrong tenant path rejected.
- Pending file not downloadable.
- Oversized/wrong type blocked where supported.

## Operational Checklist

- Monitor pending uploads and cleanup abandoned objects.
- Track storage usage by tenant.

## Common Mistakes

- Client chooses final storage path.
- Upload URL lasts forever.
- Pending files served as trusted.
- No cleanup for abandoned uploads.

## Agent Instructions

- Do not build custom multipart upload logic if storage provider already supports it.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
