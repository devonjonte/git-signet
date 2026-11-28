# Contributing

Before opening a pull request or landing a commit, run the full landing gate and causal check:

```sh
python3 tools/land.py
python3 tools/causal_check.py --base origin/main
```

(During development with uncommitted edits, pass `--skip-clean-check` to `tools/land.py`.)

## Causal Testing (SSF Manual Ch. 2)

`git-signet` follows the Servil Software Factory Manual ([Chapter 1: Philosophy, Strategy, Style](https://github.com/servil-software-factory/.github/blob/main/manual/01-philosophy.md) and [Chapter 2: Causal Testing](https://github.com/servil-software-factory/.github/blob/main/manual/02-causal-testing.md)):

- For bug fixes and behavior changes, write your regression test against the public API so `tools/causal_check.py` can prove that the new test fails at runtime on `BASE` and passes on `HEAD`.
- Add a `Causal-Mode:` trailer when a commit is not a standard bug fix:
  - `Causal-Mode: fix` (default) — affected tests fail at runtime on `BASE` and pass on `HEAD`
  - `Causal-Mode: api` — new public API (compile error on `BASE` allowed; verify semantically via cross-family fault planting)
  - `Causal-Mode: perf` — pure optimization (tests stay green; pair with work counters or benchmarks)
  - `Causal-Mode: refactor` — pure cleanup, deletion, docs, or tooling change
- Pair with handcrafted planted-fault controls in `tools/controls.py` whenever adding a new verification invariant.

## Conventions

- Keep `#![forbid(unsafe_code)]`, zero `debug_assert!`, zero `cast_possible_truncation` allows, and zero `Drop` impls in `src/`.
- Run tests with `cargo nextest run --locked` (each test runs in its own isolated process).
- Keep dependencies minimal (`signet` and strictly single-threaded `blake3-servil-core` only).
- Follow the project vocabulary: **signet** (`Signet`), **signet ID** (`SignetId`), **imprint** (`Imprint`, noun & verb), **digest-bound name**, **signet-bound name**.
