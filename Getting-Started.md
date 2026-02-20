# Getting Started

## Requirements

- Linux
- GCC
- OpenSSL (libcrypto)

## Build

```bash
make clean
make
```

## Generate Test Disk

```bash
dd if=/dev/zero of=test.img bs=1M count=10
```

## Run Erase

```bash
./zerotrace erase --device test.img
```

## Generate Keys

```bash
./zerotrace keygen
```

## Sign Certificate

```bash
./zerotrace sign \
  --cert zerotrace_cert.json \
  --key zt_priv.pem
```

## Verify Certificate

```bash
./zerotrace verify \
  --cert zerotrace_cert.json \
  --key zt_pub.pem
```

---