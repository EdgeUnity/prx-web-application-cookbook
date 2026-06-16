---
id: file-upload-security
title: "File Upload Security"
category: "Web Security Basics"
tags: [file-upload, media, security]
security_critical: true
overengineering_risk: medium
---

# File Upload Security

**Category:** Web Security Basics  
**Use when:** users upload files, images, documents, CSVs, archives, or media.

## Problem

Uploads can carry malware, parser exploits, XSS, storage abuse, path traversal, and private data leakage.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Upload to isolated object storage, validate size/type/content, generate server-side names, scan when needed, process asynchronously, and serve downloads through controlled URLs.

## Implementation Steps

1. Set size limits before accepting upload.
2. Generate server-side object key.
3. Validate extension and detected content type.
4. Store outside app web root.
5. Scan/process asynchronously.
6. Serve through signed or authorized download path.

## Implementation Sketch

```text
request_upload(user, file_metadata):
  require_authorized(user, "upload")
  validate_size_and_declared_type(file_metadata)
  upload = create_pending_upload(user.id, file_metadata)
  return signed_upload_url(upload.id)

process_upload(upload_id):
  verify_actual_type(upload_id)
  scan_for_malware(upload_id)
  mark_available(upload_id)
```

## Security Checklist

- Do not trust client MIME type.
- Do not serve user uploads from the same origin as app HTML when active content is possible.
- Strip dangerous metadata where relevant.
- Prevent path traversal and archive bombs.

## Testing Checklist

- Oversized file rejected.
- Wrong content type rejected.
- Private file requires authorization.
- Dangerous filenames cannot affect paths.

## Operational Checklist

- Monitor upload volume and failures.
- Quarantine scan failures.
- Retention/deletion jobs cover file storage.

## Common Mistakes

- Saving original filename as path.
- No size limits.
- Serving HTML/SVG uploads from app domain.
- Image processing without sandbox or limits.

## Agent Instructions

- Use existing storage/upload helpers; do not add a custom file server unless required.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
