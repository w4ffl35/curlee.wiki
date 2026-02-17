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

- `print(expr)` (MVP builtin; see capability gating below)
- string concatenation via `String + String`
- arithmetic ops (`+`, `-`, `*`, comparisons)

**Rules:**

- Builtins must not have ambient authority. If a builtin triggers an effect (like stdout), the
  VM/runner enforces an explicit capability check.
- Builtins should be deterministic and side-effect free by default.

### Stdlib modules (imported)

Stdlib modules are regular Curlee modules that expose APIs gated by capabilities.

Minimal v1 modules (defined):

- `std.math`
  - `fn add1(x: Int) -> Int`
  - `fn sub1(x: Int) -> Int`
- `std.io`
  - `fn identity_int(value: Int, out: cap io.stdout) -> Int`
- `std.python`
  - `fn call0(p: cap python.ffi) -> Unit`

Reference implementation lives under `stdlib/v1/std/` in the repository.

Stdlib modules are loaded using the same deterministic import rules as user modules.

## Capability-bearing APIs

Any effectful API requires a capability value (opaque token) passed explicitly.

Example (v1 syntax):

```curlee
fn main(out: cap io.stdout) -> Unit {
  print("hello");
  return;
}
```

Notes:

- `cap <name>` is a capability type, where `<name>` is a dotted identifier path like `io.stdout`.
- Capability values are **not** constructible in user code.
- The host/runner supplies authority via CLI flags (`curlee run --cap ...`).

## V1 capability model (implemented)

Curlee uses **explicit capability tokens** to prevent ambient authority.

### Syntax

- Capability types are written as `cap <qualified-name>`.
- Qualified names are dotted identifiers: `io.stdout`, `python.ffi`, `python.sandbox`.
- Whitespace is not allowed around dots in qualified names (e.g. `cap io. stdout` is rejected).

### Typing rules

- Capability values are opaque and only flow via variables/parameters/returns.
- Effectful operations require a capability-typed value to be in scope:
  - `print(expr)` requires a value of type `cap io.stdout`.
  - `python_ffi.call()` requires a value of type `cap python.ffi`.
- If a required capability value is not in scope, type checking fails with a precise-span error:
  - `missing capability value '<cap>' (add a parameter of type cap <cap>)`

### Unsafe boundary

- Python interop is also gated by `unsafe { ... }` at the source level.
- So `python_ffi.call()` has three gates:
  1. inside `unsafe { ... }`,
  2. a `cap python.ffi` value in scope,
  3. host grant `--cap python.ffi` at runtime.

### Runtime representation

- Capability values are represented as `Unit` at runtime (they carry no data).
- Runtime authority is enforced by the VM using the host capability set passed in from the CLI.

Entry points:

- The runnable entry point may take capability parameters.
- `main` parameters are restricted to capability types in runnable code; the runtime synthesizes
  default capability values for those parameters.

### CLI grants (`curlee run --cap`)

- `curlee run --cap <name>` grants a host capability string exactly matching the capability type
  name (e.g. `io.stdout`, `python.ffi`).
- `curlee run` checks required vs granted capabilities before execution and emits an error at the
  use site when a capability is not granted.

### Bundling

- Bundles declare required capabilities in the manifest (see [[Bundles]]).
- Bundle execution is rejected deterministically if a required capability is not granted.

### Current MVP behavior (implemented)

- The VM `Print` instruction is gated by the `io.stdout` capability.
- The CLI/runner grants capabilities explicitly (e.g. `curlee run --cap io.stdout ...`).
- `print(expr)` compiles to `Print` and returns `Unit`.

## Minimal stdlib signatures (v1)

These signatures are part of the v1 baseline surface and should remain stable unless explicitly revised:

```curlee
// std/math.curlee
fn add1(x: Int) -> Int
fn sub1(x: Int) -> Int

// std/io.curlee
fn identity_int(value: Int, out: cap io.stdout) -> Int

// std/python.curlee
fn call0(p: cap python.ffi) -> Unit
```

Safety constraints for these modules:

- `std.io.identity_int` requires explicit `cap io.stdout` in its signature.
- `std.python.call0` requires explicit `cap python.ffi` and uses `unsafe` for the FFI call.
- No ambient capabilities are introduced by stdlib imports.

## Module format + loading (MVP)

- Modules are resolved using `import` (see [[Modules-and-Imports]]).
- Deterministic, local-only resolution: imports resolve relative to the entry source file /
  entry directory (no implicit stdlib search path yet).
- Import cycles are rejected.
- No network access or dynamic resolution.

## String concatenation policy (MVP)

- `String + String` is allowed and deterministic.
- `String + Int` is **not** allowed (no implicit conversion).
- Formatting should go through explicit stdlib APIs (future).

## Status

- Implemented:
  - `print(expr)` as a builtin that emits `Print` (capability-gated by `io.stdout`).
  - string literals in the emitter (minimal escape decoding).
  - `String + String` concatenation.
