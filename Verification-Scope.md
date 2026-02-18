# Curlee Verification Scope (MVP)

This document pins down what **Curlee proves** (and what it does *not* prove) in the first verification milestone.

Curlee’s long-term goal (per GEMINI_CONVERSATION.md) is “verification-first” development: code should not run unless it satisfies its *declared contracts*.

The MVP is intentionally conservative: we only support a **small, decidable** logic fragment and clear rules for when verification succeeds/fails.

---

## 0) Goals

MVP verification should:

- Reject obvious unsafe/invalid calls (e.g. `divide(10, 0)` when `divide` requires `denominator != 0`).
- Support **function contracts** (`requires` / `ensures`) and **refinements** (`where`) as machine-checkable facts (see [[Glossary]]).
- Produce actionable diagnostics (point to contract, show model / counterexample when available).
- Be deterministic and fast enough to run on every edit.
- Never guess: if a contract/refinement cannot be interpreted within scope, compilation fails with a clear diagnostic.

---

## 1) Non-goals (MVP)

MVP does *not* attempt:

- Whole-program termination proofs.
- Full memory safety proofs.
- Linear/ownership types.
- Temporal logic constraints (e.g., `eventually(...)`, `never(...)`).
- Quantifiers (`forall`, `exists`), induction, or higher-order reasoning.
- Rich string theory (beyond “opaque String type” and equality, if even that).
- Producing a portable cryptographic proof certificate (Proof-Carrying Code) that is independent of the verifier.

(We can evolve toward these later, but they dramatically increase complexity.)

---

## 2) Threat model / meaning of “proven”

In MVP, “proven” means:

- Curlee translates contracts/refinements into Z3 constraints.
- Curlee uses Z3 to decide whether a call/return obligation holds.
- If Z3 says the obligation can be violated, Curlee rejects the program.

This is a **trust-the-solver** model (common in practice). For multi-agent sovereignty we will later define how to ship and verify bundles; MVP focuses on the *local* correctness gate.

---

## 3) Contract surface syntax (MVP)

### 3.1 Function contracts

Contracts attach to functions:

```curlee
fn divide(numerator: Int, denominator: Int) -> Int
  [ requires denominator != 0;
    ensures result * denominator == numerator; ]
{
  return numerator / denominator;
}
```

Rules:

- `requires <pred>`: 0+ clauses allowed.
- `ensures <pred>`: 0+ clauses allowed.
- `result` is a reserved identifier in `ensures` and refers to the returned value.

### 3.2 Refinements

Refinements can appear on:

- variable bindings
- function parameters

Examples:

```curlee
let x: Int where x > 0 = 5;

fn takes_pos(x: Int where x > 0) -> Int {
  return x;
}
```

---

## 4) Logic fragment (MVP)

MVP supports **quantifier-free linear integer arithmetic + booleans** (roughly: QF_LIA) plus equality.

### 4.1 Types in logic

- `Int` maps to Z3 Int.
- `Bool` maps to Z3 Bool.
- `String` is *not* part of the logic initially (either unsupported in contracts or only equality).
- `Vec` is treated as a non-scalar/uninterpreted signature type in MVP; predicate reasoning over
  vector contents/indices is out of scope.

### 4.2 Struct field references in verification expressions (MVP)

The verifier supports **in-scope struct field references** (for example `p.x`) in expression-level obligations (call-site checks, return/ensures checks), with these limits:

- Only fields with scalar logical types (`Int`, `Bool`) are lowered.
- The base value must be an in-scope struct binding (parameter or local `let`).
- Non-scalar fields (for example nested non-`Int`/`Bool` payloads) are out of scope for expression lowering and are rejected with a hard error.

For locals initialized by a struct literal, scalar field initializers are reflected into verification facts for that binding (e.g., `let p: Point = Point{ x: 1 }` contributes `p.x == 1` in scope).

### 4.3 Predicate grammar (informal)

Allowed in `requires` / `ensures` / `where`:

- boolean connectives: `&&`, `||`, `!`
- comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`
- integer ops: `+`, `-`, `*` (restricted), and numeric literals

Restrictions (MVP):

- No division/mod in contracts (unless we decide a safe encoding).
- No non-linear arithmetic (the moment you allow `x * y` where both are unknown, you’re in QF_NIA).

### 4.4 Enum matching in MVP

Enum values are supported for type checking, including `match` exhaustiveness checks.

Verifier scope boundary for `match`:

- `match` branch selection is **not** lowered as symbolic case-splitting facts.
- No payload-discriminant facts are introduced automatically.
- The verifier still checks call/return obligations inside each arm under the existing in-scope facts.

This keeps the verification fragment decidable and deterministic while allowing typed enum pattern syntax.

We can support **`k * x`** where `k` is a literal integer and `x` is an Int expression (linear), but we should reject `x * y` when both are symbolic.

### 4.5 Out-of-scope constructs (hard errors)

If a `requires` / `ensures` / `where` predicate uses features outside this scope, Curlee must:

- Emit a diagnostic pointing at the unsupported construct.
- Refuse to run/verify (do not silently drop or weaken the predicate).

Examples that are out of scope in MVP:

- Refinements/predicates over `Vec` values.
- Quantified/vector-global properties (e.g. "all elements are >= 0").

---

## 5) Verification semantics (MVP)

Curlee performs checks as *proof obligations*.

### 5.1 Facts / assumptions

At any program point we maintain a set of logical facts (assumptions), derived from:

- parameter refinements (`where`) in the current function
- local `let` refinements
- active function `requires` assumptions for the current function
- control-flow conditions (optional MVP+; see below)

### 5.2 Call-site rule (requires)

When calling `f(args...)`, Curlee must prove:

- current facts imply `f.requires` with parameters substituted

Formally, if current facts are $F$ and callee requires is $R$, we check:

$$ F \Rightarrow R $$

Implementation check:

- Ask Z3 if $F \wedge \neg R$ is satisfiable.
  - If SAT: there exists a model / counterexample → reject with diagnostic + model.
  - If UNSAT: obligation holds → call allowed.

### 5.3 Return rule (ensures)

For each `return e;` inside `f`, Curlee must prove:

$$ F \Rightarrow E[result := e] $$

(where $E$ is the conjunction of `ensures` clauses).

### 5.4 Refinement rule (where)

`x: Int where P(x)` means: after `x` is in scope, we assume $P(x)$.

If `where` references identifiers other than the refined variable, those must be in scope and well-typed.

---

## 6) Control flow facts (MVP vs next)

### MVP (simple)

- Path sensitivity for `if` and `while` conditions:
  - `if (cond) { ... } else { ... }`: then-branch assumes `cond`, else-branch assumes `!cond` when `cond` can be lowered to a Bool fact.
  - `while (cond) { ... }`: the loop body assumes `cond` when `cond` can be lowered to a Bool fact.
- `while` loops are **opaque** in MVP:
  - Curlee does not (yet) support explicit loop invariants.
  - Curlee does not attempt to reason about iteration counts or discover inductive invariants.
  - Facts learned inside the loop body do not “flow out” after the loop.
  - Curlee does not attempt to prove termination; ensures are partial-correctness (if the function returns, they must hold).

This is enough for early contract demos but will reject many provable programs.

### Next (recommended)

- Path sensitivity for `if`:
  - then-branch adds `cond` as a fact
  - else-branch adds `!cond` as a fact
- Loops:
  - Add explicit loop invariants (new syntax) and verify them.
  - Optionally add more precise reasoning about loop exits.

---

## 7) Diagnostic requirements

When a proof obligation fails, diagnostics should include:

- Primary span (see [[Glossary]]): the call site or return expression.
- Note span: the contract clause (`requires` / `ensures`) that failed.
- Optional: a small model / counterexample rendered in terms of Curlee variables.

---

## 8) Multi-agent sovereignty notes (future)

For “proof-carrying tasks”, we eventually want to ship:

- a bundle: bytecode + manifest + declared capabilities + build hash (see [[Glossary]])
- verification metadata sufficient for a remote agent to re-check

MVP does not require Z3 proof certificates; it requires the receiver to re-run verification deterministically.

---

## 9) Acceptance tests (MVP)

Add tests that demonstrate:

- Call-site requires failure with a model / counterexample:
  - `divide(10, 0)` rejected.
- Simple refinement propagation:
  - `x: Int where x > 0` allows a call requiring `x != 0`.
- Ensures checking at return:
  - `ensures result >= 0` fails for `return -1`.
