# Curlee Bundles (Manifest-Carrying Artifacts)

Curlee bundles package a **manifest** plus a **bytecode payload** into a single portable artifact.

MVP note: today, `curlee run --bundle ...` uses the bundle primarily as a **policy input** (capabilities + import pins) while still compiling the provided source entry file. The bytecode payload is validated when the bundle is loaded, but it is not yet the execution source-of-truth for `curlee run`.

---

## Schema (v1)

Bundles are plain UTF-8 text files with a fixed header and key/value lines.

```
CURLEE_BUNDLE_V1
version=1
bytecode_hash=<fnv1a64-hex>
capabilities=<capability>,<capability>,...
imports=<path>:<hash>,<path>:<hash>,...
proof=<optional proof or claim id>
bytecode=<base64 bytecode>
```

### Fields

- `version`
  - Bundle format version. The reader rejects unsupported versions.
- `bytecode_hash`
  - Deterministic hash of the raw bytecode.
  - Current algorithm: **FNV-1a 64-bit**, hex-encoded (lowercase, 16 chars).
- `capabilities`
  - Declarative list of required capabilities (e.g., `io:stdout`, `net:none`).
  - Execution is capability-scoped; ambient authority is forbidden.
- `imports`
  - Import pins (`path:hash`) used to forbid dynamic resolution.
  - Every imported module is pinned to an expected hash.
- `proof`
  - Optional proof or claim reference (placeholder in MVP).
  - In MVP, this field is informational and not consumed by the runtime.
- `bytecode`
  - Base64-encoded bytecode payload.

---

## Proven vs. enforced (MVP)

Curlee separates **proof obligations** from **runtime enforcement**:

- **Proven** (compile/verification time):
  - Contract obligations (`requires` / `ensures`) are discharged against the declared logic fragment.
  - A program that cannot be proven within the supported fragment is rejected.

- **Enforced** (runtime / loader):
  - **Bundle integrity**: `version`, `bytecode_hash`, and `bytecode` are validated when the bundle is loaded.
  - **Capabilities**: in bundle mode, the manifest capability set must be granted at runtime.
  - **Import pins**: in bundle mode, module resolution must match the pinned hashes; dynamic resolution is forbidden.
  - **Fuel**: execution is resource-bounded and deterministic (today the CLI uses a fixed fuel budget; see [[Running Programs]]).

### Manifest fields → enforcement mapping (v1)

- `version`: enforced by the bundle loader (`read_bundle` rejects unsupported versions).
- `bytecode_hash` + `bytecode`: enforced by the bundle loader (hash mismatch / invalid base64 hard-error).
- `capabilities`: enforced by `curlee run --bundle` (missing required capability hard-error).
- `imports`: enforced by `curlee run --bundle` during import resolution (unpinned or mismatched pins hard-error).
- `proof`: not enforced in MVP (reserved for future proof-carrying workflows).

---

## Notes

- The bundle reader validates `version`, `bytecode_hash`, and `bytecode` before executing.
- The manifest is treated as **authoritative**; mismatches are hard errors.
- Future versions may add richer proofs or signatures; the `version` gate ensures safe evolution.
