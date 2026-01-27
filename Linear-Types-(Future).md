# Linear/ownership types (future design)

This document sketches a **future** linear/ownership type system for Curlee.
It is **not implemented** and is out of scope for the MVP.

## Goals

- Prevent misuse of single-use resources (files, sockets, capabilities).
- Preserve deterministic, verification-first execution.
- Make ownership transfer explicit and machine-checkable.

## Core ideas

- **Linear values** must be used exactly once.
- **Owned values** can be moved but not copied.
- **Borrowed references** can be read without consuming ownership.

## Interaction with capabilities

Capabilities are already opaque and explicit in Curlee. Linear types would refine them:

- `cap std.fs` could be **linear**, forcing explicit transfer and preventing accidental reuse.
- A function that consumes a capability must return a new capability (or end the effect).

## Possible surface syntax (illustrative)

```curlee
fn open(path: String, fs: cap std.fs) -> (File, cap std.fs) {
  // returns a File plus a refreshed capability
}

fn close(file: File, fs: cap std.fs) -> cap std.fs {
  // consumes File and returns capability
}
```

## Ownership rules (draft)

- Move-by-default for linear values.
- Copy is disallowed for linear values.
- Borrowing requires explicit `&` and is read-only in MVP.
- Dropping linear values without consuming them is an error.

## Status

- Design-only milestone.
- Requires updates to wiki/Verification-Scope.md before implementation.
