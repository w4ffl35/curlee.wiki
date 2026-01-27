# Modules and imports (MVP plan)

This document defines the **minimal, deterministic** module/import story for Curlee.

## Status

- `import ...;` exists as a **reserved syntax** and is parsed.
- Parser enforces that **imports must appear before any functions** in a file.
- Resolver now performs **local, deterministic** resolution:
  - resolves relative to the importing file’s directory
  - expects `<path>.curlee` (e.g., `import foo.bar;` → `foo/bar.curlee`)
  - missing modules produce a diagnostic

This is intentional: Curlee should not “guess” meaning for unresolved modules.

## Syntax (locked for MVP)

Top-level imports only:

```curlee
import foo;
import foo.bar;
```

- `import` must appear at the top level.
- `import` declarations must appear **before any** `fn` declarations.
- The module path is a dotted identifier sequence.
- A trailing `;` is required.

## Intended semantics (when expanded)

This is the minimal intended behavior; later TODO items will turn it on.

- **Deterministic resolution**: module resolution must not depend on network access or ambient state.
- **Search paths**: resolution uses an explicit set of import roots (e.g. `--import-root` flags), plus a default root for the current project.
  - Note: the current resolver behavior is “importing file directory only”. Additional roots (like the CLI entry file directory) should be introduced only via an explicit, deterministic rule.
- **File mapping**: `import foo.bar;` maps to `foo/bar.curlee` (and/or `foo/bar/index.curlee` if we add that rule later).
- **No dynamic imports**: importing must be static and fully known at `check` time.
- **No implicit side effects**: importing does not execute code; it only makes declarations available for checking.

## Non-goals (MVP)

- Packages/registries
- Version solving
- Incremental compilation
- Cyclic dependency handling beyond clear diagnostics
