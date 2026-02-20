# Architecture

ZeroTrace is modular and engine-based.

## Core Layers

1. CLI Layer (main.c)
2. Workflow Engine (core/workflow.c)
3. Device Discovery (device/)
4. Erase Engines (engines/)
5. Certificate Generator (cert/)
6. Signing System (Ed25519)

---

## Engine Abstraction

All erase engines implement:

```c
typedef struct zt_erase_engine {
    const char *name;
    int (*erase)(zt_context_t *);
} zt_erase_engine_t;
```

This allows:

- Overwrite engine
- IPAX engine
- ATA Secure Erase (future)
- Crypto erase (future)

Without modifying core.

---
