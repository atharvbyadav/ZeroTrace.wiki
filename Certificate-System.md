# Certificate System

ZeroTrace generates structured JSON certificates.

Example:

```json
{
  "zerotrace_version": "2.0",
  "device": "test.img",
  "size_bytes": 10485760,
  "engine": "overwrite",
  "start_time": "...",
  "end_time": "..."
}
```

---

## What It Proves

- Device path
- Size
- Engine used
- Execution timestamps
- Tool version

---

## Why JSON?

> - Machine-readable
> - Easy audit
> - REST compatible
> - Convertible to PDF

---