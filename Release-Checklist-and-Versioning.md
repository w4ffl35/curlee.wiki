# Release Checklist and Versioning

This page defines Curlee’s **release process** and **tag/versioning policy**.

It exists to make releases repeatable and confidence-building.

---

## 1) What “out of MVP” means

The first non-MVP release is about *stability + product shape*, not a large feature expansion.

Curlee is considered “out of MVP” when:

- The **supported fragment** is clearly defined and treated as stable:
  - [[Stability and Supported Fragment]] (syntax + runnable subset + stability promises)
  - [[Verification Scope]] (decidable logic fragment)
- The **CLI surface** is stable enough for automation:
  - `curlee check`, `curlee run`, `--help`, exit codes
  - `curlee --version` is stable and script-friendly
- Execution is **deterministic** and **resource-bounded** (fuel): see [[Running Programs]].
- Capability/interop boundaries are explicit and tested (see [[Stdlib and Capabilities]] and [[Running Programs]]).
- CI runs an end-to-end confidence loop (smoke harness) on PRs.

---

## 2) Versioning and tag naming

Curlee uses git tags for releases.

### MVP tags

During MVP, release tags may use an explicit suffix:

- `vMAJOR.MINOR.PATCH-mvp`

This makes it obvious that the release is still in the MVP stabilization phase.

### Non-MVP tags

The first non-MVP release tag must **not** include `-mvp`:

- `vMAJOR.MINOR.PATCH`

### When to bump

Curlee is currently `0.x` (pre-1.0). We still aim to follow a semver-like discipline:

- **Patch** (`0.x.PATCH`): bugfixes and internal changes that do not break the supported fragment.
- **Minor** (`0.MINOR.x`): new features and improvements; may include breaking changes while pre-1.0.
- **Major** (`MAJOR.x.y`): reserved for the eventual 1.0+ era.

Any change that breaks the supported fragment must be documented as a breaking change (see [[Stability and Supported Fragment]]).

---

## 3) Minimal release checklist

### 3.1 Preflight

- Ensure `develop` is green and ready to merge.
- Ensure wiki pages are in sync with behavior:
  - [[Stability and Supported Fragment]]
  - [[Verification Scope]]
  - [[Running Programs]]
  - [[Bundles]] (if bundle behavior changed)

### 3.2 Local verification (recommended commands)

From a clean checkout:

```bash
cmake --preset linux-debug
cmake --build --preset linux-debug
ctest --preset linux-debug --output-on-failure

# End-to-end smoke (runs a fast CLI workflow + key goldens)
bash scripts/smoke.sh --both

# Coverage quality gate (line/function/branch)
bash scripts/coverage.sh --fail-under 100 --fail-under-branch 100 --fail-under-function 100
```

### 3.3 Tag workflow gate (enforced)

Tag-triggered releases (`v*`) are blocked unless the release preflight passes in GitHub Actions.

The preflight validates:

- `ctest --preset linux-debug --output-on-failure`
- `bash scripts/smoke.sh --both`
- `bash scripts/coverage.sh --fail-under 100 --fail-under-branch 100 --fail-under-function 100`

If any preflight step fails, artifact packaging/publication does not run.

### 3.4 Cut the release

- Merge `develop` → `master` via PR.
- From `master`, create and push the release tag:

```bash
git checkout master
git pull --ff-only

git tag -a vMAJOR.MINOR.PATCH -m "Curlee vMAJOR.MINOR.PATCH"
git push origin vMAJOR.MINOR.PATCH
```

- Create the GitHub release notes.

---

## 4) Release notes template

Release notes should include:

- **Highlights** (supported fragment / key fixes)
- **Breaking changes** (if any)
- **Verification commands** (copy/paste):
  - `cmake --preset linux-debug`
  - `cmake --build --preset linux-debug`
  - `ctest --preset linux-debug --output-on-failure`
  - `bash scripts/smoke.sh --both`
  - `bash scripts/coverage.sh --fail-under 100 --fail-under-branch 100 --fail-under-function 100`
- **Issues included** (links)

---

## 5) Artifacts (optional)

Curlee can be released as:

- **Source-only** (always supported)
- **With Linux artifacts** (optional): binaries built from the `linux-release` preset

If publishing artifacts, include checksums in the release notes.
