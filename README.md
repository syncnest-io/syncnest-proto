# SyncNest Protobuf

This repository is the source of truth for SyncNest Protobuf schemas.
Consumer repositories include it as a Git submodule and generate their own
language bindings.

```text
desktop/                    Desktop client protocols
web/                        Web administration protocols
```

Validate schema changes with:

```bash
buf lint
```
