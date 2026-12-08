# SyncNest Protobuf

This repository is the source of truth for SyncNest Protobuf schemas shared
across repositories. Consumer repositories include it as a Git submodule and
generate their own language bindings.

```text
desktop/v1/*.proto         Desktop protocols
```

Validate schema changes with:

```bash
buf lint
```
