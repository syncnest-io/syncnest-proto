# SyncNest Protobuf

This repository is the source of truth for SyncNest Protobuf schemas.
Consumer repositories include it as a Git submodule and generate their own
language bindings.

```text
desktop/v1/auth/           Desktop authentication protocols
desktop/v1/drive/          Desktop drive protocols
web/v1/admin/              Web administration protocols
```

Validate schema changes with:

```bash
buf lint
```
