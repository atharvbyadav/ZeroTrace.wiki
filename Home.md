# ZeroTrace

ZeroTrace is a cryptographically verifiable data erasure toolkit designed for:

- Enterprise IT asset disposal
- Forensics workflows
- Regulatory compliance
- Privacy-focused users

It provides:

✔ Multi-threaded overwrite engine  
✔ Pluggable erase engines  
✔ Cryptographically signed certificates  
✔ Tamper-proof verification  
✔ Engine plugin architecture  
✔ Future IPAX integration  

---

## Core Philosophy

ZeroTrace does not just erase.

It **proves** erasure.

---

## Quick Example

```bash
./zerotrace keygen
./zerotrace erase --device test.img
./zerotrace sign --cert zerotrace_cert.json --key zt_priv.pem
./zerotrace verify --cert zerotrace_cert.json --key zt_pub.pem
```

---

## Project Status

Stable Core ✔
Plugin Architecture ✔
IPAX Integration (In Progress)
GUI (Planned)
REST API (Planned)
