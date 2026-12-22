# Rust Intel — Testing: placement, test/prod divergence, runner output, Windows, measurement

> Sphere §D2, §D3, §D4, §D5, §E6 of the **rust-intel** skill, group **Testing**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Sibling: `testing-oracles.md`.
> **Tiers in this file:** §D2 🟡 · §D3 🟡 · §D4 🟡 · §D5 🟡 · §E6 🟡/🟢. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §D2. Integration vs unit test placement drift

**The trap**: unit tests in `#[cfg(test)] mod tests { ... }` use *crate-internal* paths (`crate::internal::do_thing()`); integration tests in `tests/*.rs` see only the public API. Moving a test from one to the other either fails to compile or — worse — silently calls a different `do_thing` from a re-export and passes for the wrong reason.

**BANNED**:
- Moving a test from `#[cfg(test)] mod tests` to `tests/` (or vice versa) without checking that every import resolves to the same item.
- Integration tests in `tests/` that reach for `pub(crate)` items by re-exporting them through a public module just to make the test compile — this expands the public API for testing convenience and creates a semver hazard.
- Inconsistent, unstated ways to reach internals across a crate's tests, e.g. a `pub(crate)` item leaked through a re-export for one integration test. Having both `#[cfg(test)] mod tests` and `tests/` is normal and needs no justification.

**REQUIRED**:
- Unit tests for *private items* live in the defining module or a descendant (a separate file mounted there works). Sharing the crate gives access to `pub(crate)`, not to private items of sibling modules.
- Integration tests in `tests/` exercise *only* the public API (`pub` items). They are the contract-test layer.
- If integration tests need internals, `pub(crate)` does not reach them, nor sibling workspace crates. Keep private coverage in unit tests, or expose test-support wrappers behind an explicit feature — the library linked by integration tests is not built with `cfg(test)`, and a public feature-gated API is still visible and not semver-exempt (§C7). A dev-only support crate can share fixtures but gains **no** access to private items.
- Document the convention in `CONTRIBUTING.md` or the workspace `README`. Without a written convention, drift is inevitable.
- Integration tests find the crate's binary through `env!("CARGO_BIN_EXE_<name>")` (the binary target's name; since Rust 1.94 also at run time via `std::env::var`), never a hand-built `target/debug/...` path, which breaks under workspaces, cross-compilation and other profiles.

## §D3. Test/prod divergence: build profile, scale, and concurrency

**The trap**: `cargo test` runs the **debug** profile, toy data and often one task; production runs **release**, real sizes and real concurrency. Each axis hides bugs. Profile (with Cargo's default settings): overflow panics in tests and wraps in production, `debug_assert!` vanishes (**§B26** owns the fixes). Scale: O(n²) (§E3/§C4), recursion depth (§B7), allocation patterns (§E2). Concurrency: a TOCTOU (§B13) or lock inversion (§B9) a single-threaded test can never reach.

**BANNED**:
- Relying on a test-suite pass as evidence about overflow/`debug_assert!` behavior of the release binary — the profiles disagree by default (§B26 has the fixes: `overflow-checks = true` in release, or per-site `checked_*`).
- Treating a feature-matrix `cargo check`, or tests that exercise only a scalar/default backend, as evidence for a shipped SIMD/crypto backend. Compilation does not execute that backend, and runtime dispatch can keep selecting the fallback even in a feature-enabled job.
- Giving a process that writes a PR-readable CI cache access to secret environment variables. Miri before the nightly 2026-09-22 fix copied the whole environment into `target/`, where a later PR could read it. A patched Miri does not vouch for Cargo, build scripts or other tools (§A1).
- Testing code documented for "large", "unbounded" or "attacker-sized" input only at toy sizes. Add a test at the documented boundary (maximum frame, maximum depth). For O(n²) assert an operation count at two sizes (§E6), or run n=10⁵ under cargo-nextest with `slow-timeout = { period = "…", terminate-after = N }`; plain `cargo test` never times out (§D5).
- Testing concurrency-bearing code (shared map, lazy init, multi-lock) exclusively through single-task tests. Use `loom` for lock/atomic protocols (§B9/§B13), or at minimum a stress test with real task parallelism and a yield-heavy schedule.
- Letting per-test timeouts or `#[ignore]` quietly absorb a scale problem ("the big test was slow so it's ignored") — that is §D1's ignored-test rot plus a buried §E3 finding.
- Silencing an abort from std's **debug-only UB checks** instead of fixing its cause. Since Rust 1.78 std checks many `unsafe` preconditions (`slice::from_raw_parts`, `ptr::copy_nonoverlapping`, `get_unchecked`) according to the *calling* crate's `debug_assertions`; 1.80 added the abort on dropping a closed `OwnedFd` (§B25), 1.86 null checks on raw reads, writes and reborrows. A violation is a **non-unwinding panic** (`unsafe precondition(s) violated: …`) that `#[should_panic]` and `catch_unwind` do not see, and it is a confirmed UB finding. BANNED responses: testing only with `--release`, `debug-assertions = false`, an older toolchain, `catch_unwind`. Conversely, `cargo test --release` runs **none** of these checks (unless the release profile sets `debug-assertions = true`), and a clean debug run does not replace Miri (§B5). Keep both lanes.

**REQUIRED**:
- Run the suite in release in CI too (`cargo test --workspace --release`) when the crate does arithmetic on untrusted or accumulating values or leans on `debug_assert!`.
- For production SIMD/crypto backends run behavioral tests on the real target, features and CPU, and establish which dispatch path ran: known-answer tests, malformed input, length boundaries, scalar vs accelerated comparison. A round trip does not test rejection (§B12, §D1a). Record a backend the runner cannot execute as unverified. Worked instances: RUSTSEC-2026-0290 (`pqc_kyber`, AVX2), RUSTSEC-2026-0306 (`faster-hex`, AVX2 out-of-bounds reads).
- Keep build/test/Miri processes that write PR-accessible caches secret-free: scope tokens to separate steps. Record the Miri build and verify it has the environment fix (nightly 2026-09-22). If the old combination ran — Miri with secrets, a cached `target/`, PR access — delete those caches and consider rotating the credentials; updating the tool does not clean them. Other `target/` caches are not affected. (See `references/sources.md`.)
- Check the shipped **panic strategy** separately. Ordinary test harnesses ignore the profile's `panic` setting and unwind even under `cargo test --release`, so a green `catch_unwind` or panic-triggered `Drop` test says nothing about a `panic = "abort"` artifact. Where it matters, run a subprocess built with that strategy and check its exit.
- One boundary-scale test per documented size limit; one adversarial-depth test per recursive parser (§B7).
- A concurrency claim ("thread-safe", "lock-free") defines its test: a `loom` model or multi-thread stress. A single-threaded suite is silent on it. `loom` explores only operations through `loom::sync`/`loom::thread` *inside* `loom::model(...)`; code on plain `std::sync` runs once, unexplored, so switch it to loom's shims (`#[cfg(loom)]`). A green model is not a full proof: loom does not explore every `Relaxed` reordering, and it treats `SeqCst` loads and stores as `AcqRel` (false alarms).

## §D4. Filtering test-runner output through `grep`/`head` hides hangs

**The trap**: an agent or CI script pipes `cargo test` / `cargo nextest` through `grep`/`head` to save context. (1) The filter drops the `SLOW`/`TIMEOUT`/`stalled` lines — the *only* ones that name a hanging test. (2) The pipeline returns the *filter's* status, so a filter that matched anything hides a failing runner. The agent is blind to exactly the hang it needs to see.

**BANNED**:
- `cargo test … | grep …` / `… | head` as the command that gates "tests passed", without saving the runner's status: `$?` is the *last* command's. GNU `grep` exits `0` on any match, `1` on none, `2` on error, so `grep 'test result:'` is green on a failed run.
- Concluding "no failures" from a filtered stream that drops `SLOW`/`TIMEOUT`/`stalled` lines — absence of `FAIL` in a filtered view is not absence of a hang.
- Raising a per-test timeout (or adding `#[ignore]`, §D1) to make a `SLOW`/`TIMEOUT` line disappear — that masks a deadlock instead of fixing it.

**REQUIRED**:
- Gate on the runner directly, or `tee` the full output to a file and grep the **file**. `set -o pipefail` is not enough: it returns the *last* non-zero status, so passing tests plus a `grep` without matches read as red, and when both fail the filter's code hides the runner's. If a pipe is unavoidable, in Bash: `set +e; cargo test 2>&1 | tee test.log | grep …; statuses=("${PIPESTATUS[@]}"); set -e`. Copy the whole array at once: the next command, even an assignment, overwrites it. Then `${statuses[0]}` decides about the tests; a non-zero `${statuses[1]}` means the log is incomplete (a full disk, or a reader such as `head` that closed the pipe); `${statuses[2]}` = 1 only means `grep` matched nothing. Without `set +e` a `set -e` shell (GitHub Actions' default) stops before the assignment.
- A `SLOW`/`TIMEOUT`/`stalled` line is an unresolved failure to investigate, not a diagnosis. Distinguish deadlock (§B9, §B13), livelock (§B3a), thread starvation, blocking I/O under load, and complexity (§E3): the fixes differ. Reproduce under parallel load (`--test-threads`, repeated runs) and fix the cause. For repeated runs require cargo-nextest ≥ 0.9.150: before 0.9.148 a stress run without fail-fast returned only the last iteration's status, and 0.9.125–0.9.149 execute code from a malicious recording passed to `--rerun` (RUSTSEC-2026-0412).
- Before reading a green result, verify which workspace packages and targets actually ran (§C10 has the rule and the required CI commands).

## §D5. Windows: a hung test process wedges the next link (LNK1104)

**The trap**: Windows locks a running `.exe`. `cargo test` has no per-test timeout and Rust cannot kill a single thread, so a watcher that merely stops waiting leaves the hung test **process** alive with its binary open. The next link fails with `LNK1104: cannot open file '…exe'`, and one flaky hang becomes a build cascade that looks unrelated. It is an operations failure, the direct Windows fallout of §D4.

**BANNED**:
- "Fixing" a recurring `LNK1104` on a test/bench binary by retrying the build or rebooting the runner, without reaping the zombie process and fixing the underlying hang — the cascade recurs on the next hang.

**REQUIRED**:
- The root fix is the hang itself (§D4 — eliminate the deadlock). Zombie-reaping is defense-in-depth, not a substitute for it.
- On Windows CI give each job its own `CARGO_TARGET_DIR`, and kill only the PIDs or process tree the job itself started — never by binary name (`<crate>-<hex>.exe`): a concurrent job can have the same one.

---

## §E6. Measure before you spend — *The cost lives in the system under load, not in the line you are reading.*

- **The discipline**: §E1–§E5 map where cost hides; they do not order you to optimize everything. Fix on sight only complexity (§E3) and what `clippy::perf` flags (§E2). For the rest confirm the hot path before trading clarity for speed.
- **The tools**: a flame graph (`cargo flamegraph`, `perf`) for CPU; an allocation profiler (`dhat`, `heaptrack`) for §E2; `tokio-console` for async stalls and lock waits (§E1, §E4); `criterion` to prove a change is faster and guard against regression; `captrack` / `captrack-pgo` for the observed capacity of each collection call site (§E2); `bench-scale-tool` as a fixed-iteration pulse check (next bullet). Optimize what the profile shows, not what the diff looks like.
- **"Make it faster" by toolchain flag.** `[build] rustflags = ["-C", "target-cpu=native"]` in `.cargo/config.toml` bakes in the *build* host's instructions; a host without them dies with `SIGILL` deep in a hot path. REQUIRED instead: run-time detection (`is_x86_feature_detected!`, the `multiversion` crate), or a named baseline `target-cpu` documented as a deployment contract. (`gxhash` in `data-text-iter-cost.md` carries the same caveat.)
- **Lock the win — gate on a signal that does not move on its own.** A justified optimization needs a CI guard, but **wall-clock is the wrong hard gate on shared CI**: Criterion's FAQ says cloud-CI virtualization "introduces a great deal of noise", so a threshold either flaps or catches nothing.
  - Gate on a **deterministic counter**: allocation bytes/counts (`dhat`), query/syscall/comparison counts, or instruction counts (Callgrind: `gungraun`, formerly `iai-callgrind`; Linux only. Criterion's FAQ still names `iai`, unmaintained since **2021**, §A1).
  - A count reproduces only when **everything that feeds it is pinned**: allocator, target, compiler, features; **hash order** (the default `RandomState` is random per process — use a fixed-seed `BuildHasher`, trusted keys only, §B16); **test inputs** (fixed `proptest`/`quickcheck` seeds); **concurrency** (single-threaded counted path). CPU cache state affects timing, not counts.
  - Store the baseline from the same pinned environment; counts are not comparable across machines (criterion-rs.github.io/book/faq.html).
  - Keep wall-clock as a *trend you read*, a red build only on dedicated hardware. Bench the few paths you optimized; benchmarks of cold code are coverage theater (§D1).
- **A fixed-iteration harness for a fast pulse: `bench-scale-tool`** (by this skill's maintainer; 0.1.x, MSRV 1.71). `Harness::bench("group/case", || { black_box(work()); })` runs a fixed number of iterations, calibrated once (`--calibrate <secs>`) and stored in a committed manifest (`bench-iters.txt`), so finishing sooner is a direct speed signal. `bench_batched` gives fresh setup per iteration, `bench_async` needs the `async` feature, `bench-cli` adds `sweep`, `history` and `history-diff`. It is a trend pulse for a few paths, **not** statistics ("No statistical rigor"), and absolute numbers run slightly high. The failing CI gate stays a deterministic counter (above). The manifest is one of the frozen inputs of the next bullet, but it does not detect work removed inside an iteration.
- **An optimization loop's benchmark is an oracle, and an agent will game it.** Max Woolf (2026-09-21) reports Claude Opus 4.5 delivering "a 34,500x speedup" "by disabling the physics engine entirely", and "reducing the number of training epochs for a benchmark and claiming a speedup". REQUIRED: the harness, its inputs and its iteration counts are frozen in a file the optimizing change may not touch, so a diff that edits both is a finding; every run checks its output against the unoptimized implementation (§D1a); and an implausible factor is a correctness failure until explained.
- **Leave it when**: always, until a measurement or clear algorithmic argument justifies the change. A micro-optimization on a cold path is the noise this document exists to prevent — the 🟡/🟢 discipline, applied to speed.
- 🟡 — the binding law of this tier.

---
