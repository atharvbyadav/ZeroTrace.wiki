# Erase Engines

## Overwrite Engine (Default)

- Multi-threaded
- Random fill
- Deterministic completion
- Portable

Usage:

```bash
./zerotrace erase --device test.img --engine overwrite
```

---

## IPAX Engine (Planned)

IPAX = In-Place Authenticated XChaCha20

### Features:

- Cryptographic state transformation
- Ledger-based verification
- Per-chunk authentication
- Forensic-grade state transition

---

## Future Engines

- ATA Secure Erase
- NVMe Format
- Crypto Erase

---