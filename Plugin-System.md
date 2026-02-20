# Plugin System

ZeroTrace supports pluggable engines.

To add a new engine:

1. Create folder under engines
2. Implement:

```c
const zt_erase_engine_t my_engine;
```

3. Register inside registry.c
4. Rebuild

> Future versions will support dynamic runtime loading.

---