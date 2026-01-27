# Curlee Bundles (Proof-Carrying Artifacts)

Curlee bundles package executable bytecode together with a manifest that captures the *verifiable* claims used to gate execution (see [[Glossary]] for bundle/manifest, capabilities, and fuel).

Bundles are designed to be **portable, deterministic, and re-verifiable**. A consumer never trusts a bundle blindly; it **re-checks the manifest and bytecode hash** before running.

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
  - Optional proof or claim reference (e.g., a solver certificate).
- `bytecode`
  - Base64-encoded bytecode payload.

---

## Proven vs. enforced (MVP)

Curlee separates **proof obligations** from **runtime enforcement**:

- **Proven** (compile/verification time):
  - Contract obligations (`requires` / `ensures`) are discharged against the declared logic fragment.
  - Bundles may carry a proof reference in `proof` (optional in MVP).

- **Enforced** (runtime / loader):
  - **Capabilities**: execution is permitted only with the declared capability set.
  - **Fuel**: execution is resource-bounded and deterministic.
  - **Import pins**: in verified mode, module resolution must match the pinned hashes; dynamic resolution is forbidden.

---

## Notes

- The bundle reader validates `version`, `bytecode_hash`, and `bytecode` before executing.
- The manifest is treated as **authoritative**; mismatches are hard errors.
- Future versions may add richer proofs or signatures; the `version` gate ensures safe evolution.
