# Signing and Verification

ZeroTrace uses Ed25519 signatures.

## Generate Keys

```bash
./zerotrace keygen
```

Sign

```bash
./zerotrace sign \
  --cert zerotrace_cert.json \
  --key zt_priv.pem
```

Verify

```bash
./zerotrace verify \
  --cert zerotrace_cert.json \
  --key zt_pub.pem
```

---

## Files Required for Verification

```bash
zerotrace_cert.json
signature.bin
zt_pub.pem
```

Private key is never shared.

---
