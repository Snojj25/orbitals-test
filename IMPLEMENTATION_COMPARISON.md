# Orbitals AMM Implementations Comparison

This compares the four repositories in this workspace against Paradigm's Orbital AMM spec ([paper](https://www.paradigm.xyz/2025/06/orbital)).

## Executive summary

1. **`orbital`**: best partial spec alignment for sphere-segment math and wad/floor accounting, but incomplete for full torus and boundary execution.
2. **`orbital-pool`**: broadest end-to-end ambition (pool + helper + API + frontend), but currently has critical correctness and ABI drift issues.
3. **`orbswap`**: mostly a different AMM design; not Orbital-spec conformant.
4. **`Orbital-Onchain`**: no implementation artifacts to evaluate.

## Side-by-side matrix

| Repo | Orbital spec alignment | Core math approach | Tick/consolidation model | Test maturity | Documentation quality | Current risk |
|---|---|---|---|---|---|---|
| `orbital` | Partial, strongest among 4 for segment math | Sphere-segment solve with `S/Q`, `m`, `mu` floor | Tick bitmap/nav exists, boundary path effectively disabled | Medium unit coverage, no fuzz/invariant | Honest status README | Medium-High (incomplete features) |
| `orbital-pool` | Partial, attempts full torus pipeline | Consolidated interior/boundary + external torus/quadratic helper | Explicit interior/boundary ticks and segmentation loop | Very low (no Solidity tests in repo) | Rich but stale/misaligned in places | High (critical bugs + integration drift) |
| `orbswap` | Low (different model) | Custom super-ellipse/Vasily variant | No Orbital-style tick system | Low (mostly smoke tests) | Minimal technical mapping | High (math/accounting issues) |
| `Orbital-Onchain` | None | N/A | N/A | None | Informal notes only | Not assessable |

## Key differences

### 1) How close each is to Orbital paper formulas

- **Closest**: `orbital` for the segment-level sphere mechanics and reserve-floor handling.
- **Most complete in architecture intent**: `orbital-pool`, but execution correctness is currently weaker due bugs/mismatches.
- **Not Orbital**: `orbswap` uses unrelated invariant logic.
- **No code**: `Orbital-Onchain`.

### 2) Tick and trade-segmentation handling

- `orbital`: has tick navigation and segmented `swapExactIn`, but full boundary mode is not activatable and no `swapExactOut`.
- `orbital-pool`: has explicit segmentation and tick status flips, but contains critical implementation defects in removal/update paths.
- `orbswap`: no Orbital tick-consolidation mechanism.
- `Orbital-Onchain`: no implementation.

### 3) Math implementation style

- `orbital`: all-Solidity math libraries, explicit wad scaling and deterministic quote/simulate flow.
- `orbital-pool`: Solidity orchestration with external Stylus/Rust helper for heavy math.
- `orbswap`: inline Solidity math with several fixed-point inconsistencies.

### 4) Integration maturity

- `orbital`: focused smart-contract prototype.
- `orbital-pool`: broad integration surface (API, frontend, subgraph), but significant ABI/version drift between layers.
- `orbswap`: mostly contract-level prototype.
- `Orbital-Onchain`: idea-stage notes.

### 5) Verification maturity

- `orbital`: strongest test footprint in this set.
- `orbswap`: limited tests and weak invariant checks.
- `orbital-pool`: no on-chain tests in repository.
- `Orbital-Onchain`: no tests.

## What appears "correct enough" vs "not yet"

### Most credible current base

- **`orbital`** is the best base if the goal is to continue toward strict Orbital compliance.

### Highest rewrite pressure

- **`orbital-pool`** needs bug fixes plus ABI unification before results are trustworthy.
- **`orbswap`** needs either a full spec-realignment plan or a clear statement that it is intentionally a different AMM.

### Non-reviewable as implementation

- **`Orbital-Onchain`** until source code and tests are added.

## Validation note

In this environment, full compile/test verification was blocked for Foundry projects because git submodules are missing and outbound network access is unavailable to fetch dependencies. So this comparison is based on static code analysis, repository structure, and documented interfaces.

## Document index

- `/Users/snojj25/Desktop/505/Apps/orbitals/orbital/README_ANALYSIS.md`
- `/Users/snojj25/Desktop/505/Apps/orbitals/orbswap/README_ANALYSIS.md`
- `/Users/snojj25/Desktop/505/Apps/orbitals/Orbital-Onchain/README_ANALYSIS.md`
- `/Users/snojj25/Desktop/505/Apps/orbitals/orbital-pool/README_ANALYSIS.md`
