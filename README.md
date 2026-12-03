# SyncNest Protobuf

This repository is the source of truth for SyncNest Protobuf schemas.
Consumer repositories include it as a Git submodule and generate their own
language bindings.

```text
syncnest/v1/                         Existing SyncNest public APIs
syncnest/desktop/drive/v1/           Desktop drive APIs
```

Validate schema changes with:

```bash
buf lint
```
