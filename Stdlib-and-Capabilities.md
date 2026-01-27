# Curlee stdlib + builtins (MVP design)

This document defines the MVP boundary between **builtins** and **stdlib modules**, and shows
how capability-bearing APIs work without ambient authority (see [[Glossary]]).

## Goals

- Keep the runtime minimal and deterministic.
- Preserve verification-first guarantees: no hidden effects.
- Require explicit capabilities for any I/O or system effects.

## Builtins vs stdlib

### Builtins (compiler/VM level)

Builtins are minimal, hard-coded operations needed to bootstrap the language:

- `print(...)` (temporary builtin for MVP demos)
- string concatenation semantics (define now, implement later)
- arithmetic ops (`+`, `-`, `*`, comparisons)

**Rules:**

- Builtins are **not** allowed to perform ambient I/O unless explicitly passed a capability.
- Builtins should be deterministic and side-effect free by default.

### Stdlib modules (imported)

Stdlib modules are regular Curlee modules that expose APIs gated by capabilities.

Example modules (planned):

- `std.io` (text I/O via explicit handles)
- `std.fs` (file system via explicit handles)
- `std.net` (network via explicit handles)

Stdlib modules are loaded using the same deterministic import rules as user modules.

## Capability-bearing APIs

Any effectful API requires a capability value (opaque token) passed explicitly.

Example (intended syntax):

```curlee
import std.io;

fn main(io: cap std.io) -> Unit {
  std.io.print(io, "hello");
}
```

Notes:

- `cap std.io` is a capability type.
- Capabilities are **not** constructible in user code.
- The host/runner supplies capabilities explicitly at entry points.

## Module format + loading (MVP)

- Modules are resolved using `import` (see wiki/Modules-and-Imports.md).
- Stdlib modules live under a fixed root (e.g. `<repo>/stdlib/` or an installed path).
- No network access or dynamic resolution.

## String concatenation policy (MVP)

- `String + String` is allowed and deterministic.
- `String + Int` is **not** allowed (no implicit conversion).
- Formatting should go through explicit stdlib APIs (future).

## Status

- This is a design-only milestone.
- Implementation will follow in later issues.
