---
id: input-validation-and-output-encoding
title: "Input Validation and Output Encoding"
category: "Web Security Basics"
tags: [security, validation, encoding]
security_critical: true
overengineering_risk: medium
---

# Input Validation and Output Encoding

**Category:** Web Security Basics  
**Use when:** handling untrusted input or rendering output into HTML, JavaScript, SQL, shell, URLs, templates, CSV, or logs.

## Problem

Injection bugs happen when untrusted input crosses a boundary without validation and context-appropriate encoding/parameterization.

## Do Not Use When

- The framework/platform already provides the control and it is correctly enabled.
- The data cannot cross a trust boundary or be influenced by a user/vendor.
- A custom mechanism would be weaker than a standard library or platform feature.

## Simple Default Pattern

Validate inputs at boundaries. Use parameterized APIs for interpreters. Encode output for the destination context.

## Implementation Steps

1. Identify all trust boundaries.
2. Validate type/range/format/allowlist.
3. Normalize after validation.
4. Use parameterized SQL/commands/templates.
5. Encode for HTML/JS/URL/CSS/CSV context.

## Implementation Sketch

```text
handle_request(raw):
  input = schema.validate(raw)
  result = use_case(input)
  return encode_for_response(result)

render_html(value):
  return html_escape(value)
```

## Security Checklist

- Allowlist rather than blocklist where possible.
- Do not concatenate input into SQL/shell/templates.
- Use framework escaping by default.
- Be careful with CSV formula injection.

## Testing Checklist

- Malicious strings are treated as data.
- Template rendering escapes user content.
- SQL query uses parameters.
- CSV export neutralizes formulas if needed.

## Operational Checklist

- Log validation failure counts, not full malicious payloads if sensitive.

## Common Mistakes

- Frontend-only validation.
- One generic sanitizer for all contexts.
- Disabling template autoescape.
- Building shell commands with strings.

## Agent Instructions

- Use the safest framework primitive available; do not write custom sanitizer unless the recipe explicitly calls for it.

## References

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
