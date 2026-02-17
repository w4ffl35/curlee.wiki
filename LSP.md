# Curlee LSP (v1 commitments)

Curlee ships a minimal Language Server Protocol (LSP) server.

## v1 feature commitments

Curlee v1 explicitly commits to these LSP features:

- `textDocument/publishDiagnostics` (parse/type/resolve diagnostics on open/change)
- `textDocument/hover`
- `textDocument/definition`

Capabilities advertised by `initialize` are intentionally minimal and stable for v1:

- `textDocumentSync = 1` (full-document sync)
- `hoverProvider = true`
- `definitionProvider = true`

### Out of scope for v1

Curlee v1 does **not** commit to these editor features:

- completion
- rename
- semantic tokens
- code actions

These may be added in a future version, but are not part of the v1 stability promise.

## Formatter stability and compatibility policy (v1)

`curlee fmt` is the supported formatter entrypoint for v1.

v1 policy:

- Formatting output for supported inputs is intended to be stable across v1 patch/minor releases.
- Formatting is idempotent: formatting an already-formatted file should not change it.
- `curlee fmt --check` is the compatibility-safe CI mode:
   - exits non-zero when formatting changes are needed,
   - exits zero when the file is already in canonical format.

If formatter output needs to change in a user-visible way, that should be treated as a compatibility-affecting change and called out in release notes.

## Hover behavior

- Hovering an expression shows its inferred type.
- Hovering a function call shows the callee signature, its `requires` clauses, parameter refinements, and a short obligations summary (instantiated at the call site when possible).

## Build

```bash
cmake --preset linux-debug
cmake --build --preset linux-debug --target curlee_lsp
```

## Run

The server speaks LSP over stdio:

```bash
./build/linux-debug/curlee_lsp
```

Configure your editor to launch the executable above as an LSP server.

## Manual test recipe

1. Start the server in a terminal:
   ```bash
   ./build/linux-debug/curlee_lsp
   ```
2. Send an `initialize` request over stdin:
   ```
   Content-Length: 65

   {"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
   ```
3. Open a Curlee document:
   ```
   Content-Length: 142

   {"jsonrpc":"2.0","method":"textDocument/didOpen","params":{"textDocument":{"uri":"file:///tmp/test.curlee","text":"fn main() { return 1 + 2; }"}}}
   ```
4. Request hover:
   ```
   Content-Length: 136

   {"jsonrpc":"2.0","id":2,"method":"textDocument/hover","params":{"textDocument":{"uri":"file:///tmp/test.curlee"},"position":{"line":0,"character":20}}}
   ```

You should receive JSON-RPC responses with capability info (see [[Glossary]]), diagnostics, and hover content.
