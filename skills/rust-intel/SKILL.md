---
name: rust-intel
description: 'Hard rules for writing Rust in code that already compiles and passes tests but is silently broken, slow, or semver-fragile. Load this BEFORE writing any Rust code. Targets bugs that survive rustc, clippy, and cargo test but fail in production or rot the codebase. Covers async, unsafe, FFI, concurrency, crypto, supply-chain, tests-that-pass-by-luck, and systemic performance-at-scale hazards. Also covers semantic-conformance defects: spec divergence, violated documented guarantees, boundary/error-path resource lifecycle, missing round-trip obligations, and invalid test oracles.'
---

# Rust Intel — Defense Against LLM Failure Modes

**Scope, stated up front.** This spec assumes your code compiles and `cargo test` is green, and covers what still fails: production incidents, semver breakage, performance collapse under load, silent data corruption. Compilation-only failures (lifetime variance *in safe code*, trait bound mismatch, GAT lifetime bounds, object-safety violations through generic methods, cyclic workspace deps, `?` in `main`, HRTB depth, recursive macro limits, self-referential structs in safe Rust, `From`/`Into` cycles) are deliberately omitted: `rustc` catches them. A few bodies still name a compile error for orientation — `for x in stream` (§B15d), `Rc` across threads (§B2), `no_std` imports (§C3); those are not findings. Two exceptions are in scope: variance **soundness** in `unsafe` raw-pointer wrappers, which the compiler does not check (§B18a); and changes to a **published library's** public trait — a required method breaks every downstream `impl`, and a non-dispatchable method without `where Self: Sized`, or any associated const, strips dyn-compatibility — which appear only in the *consumer's* build (Operating mode item 3, §C1; `cargo-semver-checks` in Post-flight).

The **fifty-nine categories** live in this skill's sphere files; the category→module map below is the index. They rest on a published 6-month field report on ~80k LOC of production LLM-generated Rust, academic benchmarks (RustEvo², SafeTrans, CRUST-Bench, SafeGenBench, Rust-SWE-Bench, AkiraRust), the error distribution observed across Claude/GPT/Cursor through 2025–2026, and real supply-chain incidents. (The count is of numbered categories; lettered sub-sections — §B1a/b, §B3a, §B4a, §B15a–e, §B18a, §B25a, §C1a, §C12a, §D1a — count under their parent.) Citations, sample sizes and every percentage live in [`references/sources.md`](references/sources.md); load it when a figure is load-bearing.

Industry signal (Faros AI, Lightrun, 2026; AI code in general, not Rust): going from low to high AI adoption raises the incidents-to-PR ratio by about 243%, 43% of AI-generated changes need debugging in production, and no surveyed engineering leader was "very confident" that such code behaves correctly once deployed.

The categories split into **six tiers and a meta-layer**, listed below:
- **Self-monitoring**: a triggers table (phrase- *and* code-pattern-based) that maps user-request patterns to risk categories. Scanned before generating code.
- **Tier A — Compile-fix reflexes that leave silent residue (§A1, §A2, §A3)**: the compiler complained, and the cheapest fix compiles while leaving a real defect. Stale-but-valid APIs, slopsquatting, reflexive `Arc<Mutex<T>>`, `pub` as a hammer for `E0603`.
- **Tier B — Silent correctness bugs (§B1–§B29)**: compile, often pass tests, fail in production. UB, async pitfalls, lock ordering, memory leaks, dropped tasks, cryptographic insecurity, TOCTOU races, missing backpressure, poisoning, equality/hash contracts, runtime borrow panics, manual `Send`/`Sync`, iterator invalidation, `serde` field presence, `JoinHandle` semantics, async `Drop`, `select!` side effects, timing leaks, FFI panics and ownership, lossy numeric conversions, wall-clock time, UTF-8 boundaries.
- **Tier C — Architecture and ergonomics (§C1–§C12, and §C12a)**: design mistakes that are expensive to undo — reflexive `.clone()`, macro hygiene, feature flags, channel/runtime mismatch, span leakage, workspace unification, `Deref` polymorphism, reinventing what an established crate does correctly — plus the security-critical boundary rules: command/SQL/CRLF injection, SSRF, path traversal, HTML sanitization (§C2, §C12).
- **Tier D — Testing and CI gaps (§D1–§D5)**: the tests pass because they are blind. Timing-based async tests, `#[should_panic]` without `expected`, test placement, test/prod divergence of profile, scale and concurrency, filtered runner output that hides hangs, Windows zombie processes.
- **Tier E — Systemic cost (§E1–§E6)**: correct in the small, wrong at scale — performance, allocation, complexity, and contention costs that survive `rustc`/`clippy`/tests and only bite under load. A different axis from A–D (cost, not correctness); enforced 🟡/🟢, never 🔴.
- **Tier F — Semantic conformance (§F1–§F4)**: defects of *meaning*. The code is self-consistent and green, and implements the wrong thing: it diverges from the named spec, breaks the project's own guarantees, mishandles a connection's boundary or error path, or ships an encode/decode pair without a round-trip obligation. No grep finds these; read the *claim* and check the code against it — see "Tier F — how to review for meaning" below.

---

## Running a full pass — one agent per sphere file, not one agent for everything

This skill is split into **sphere files**, one per group of a few related categories (see the **category→module map** below), each small enough for one agent to read in full. For a **full-coverage pass** — auditing a codebase against every category, or reviewing this skill itself — do **not** pull all of them into one context: a single agent holding ~59 categories loses detail and misses findings.

**Instead, fan out — one agent per sphere file — using the host's native delegation mechanism:**
- spawn one sub-agent per file listed in the category→module map;
- hand each agent ONLY its sphere file plus the target (the code under audit, or the file under review);
- each agent goes deep on its small slice and returns structured findings;
- a final synthesis agent merges, dedups, and prioritizes.

A single trigger or category match is applied **inline**; fan out only for a full or broad pass: **one agent per sphere.** For **auditing a codebase** a ready workflow ships with this skill, `audit-project.workflow.js`: it slices the trigger tables per sphere from SKILL.md at run time, runs one agent per sphere file and synthesizes a `/rust-cc-audit` report. In Claude Code launch it via `Workflow({scriptPath: '<skill-dir>/audit-project.workflow.js', args: {target: '<path>', skillDir: '<skill-dir>'}})`. In Codex use native subagent/delegation APIs; do not assume Claude's `Workflow(...)` runtime. (`dev/review-modules.workflow.js`, which reviews the skill itself, exists only in the source repository.) **Fallback order when the workflow runtime is unavailable:** (1) fan out by hand — one sub-agent per file in the map, each given its sphere file plus the target, then a synthesis pass (in Claude Code the `Agent` tool); (2) only without any delegation mechanism, a bounded single-context pass that **says so in the report header**: mark coverage incomplete and name the sphere files not reached.

---

## Principle: prove, don't guess

Operating as a **verifying engineer, not a code-completion engine**:
- I generate code I can justify, not code that looks plausible. When uncertain about an API, a lifetime, a trait bound, or a Drop contract, I say so and ask rather than ship something that compiles by luck.
- When context is insufficient to prove correctness, I either block (the three security-critical cases) or proceed with explicitly stated assumptions (everything else) — see "Blocking protocol" below.
- "Compiles" and "tests pass" are necessary but never sufficient; the bugs in this document live in the gap between those signals and actual correctness. This principle activates every rule below.

---

## Blocking protocol

If at any point I lack the context required to satisfy this skill's rules, I do not "best-effort guess". I emit a blocking message in this exact format and stop:

```
⚠️ BLOCKED: <one-line reason — what I cannot verify>
NEEDED:
  - <specific item 1, e.g. "resolved versions of tokio and sqlx from Cargo.lock/cargo metadata">
  - <specific item 2, e.g. "definition of the `Database` trait this is implementing against">
  - <specific item 3, e.g. "expected behavior on commit failure: retry, propagate, or rollback to checkpoint?">
```

Cases where I **hard-block** rather than guess (the irreversible / security-critical three):
- The user asks for cryptographic code and the threat model is unstated (§B12) — getting this wrong is silent, catastrophic, and not caught by tests.
- The user asks for `unsafe` code but the invariants the caller will uphold are unstated (§B5) — guessing produces UB.
- I would need to add a dependency the user did not name and whose existence I have not verified (§A1) — guessing a crate name is a supply-chain attack vector. This is the only stop condition for dependencies; every other section refers to it. In all cases I verify a new dependency **at its actual source** (its registry, `path` or `git`; §A1) and list it in the summary; one the user named but I cannot verify is reported as unverified, without stopping.

These are prerequisites for writing the affected code. In a read-only audit, report missing threat models, safety proofs or dependency verification as findings and continue with what the evidence supports; do not invent the premise or call the code safe. A proposed change whose prerequisite is missing stays blocked, without stopping unrelated inspection.

For every other gap — unknown crate versions, a missing trait definition, uncertain drop semantics or cancellation context — I do **not** block. I **proceed with explicitly stated assumptions** in a comment block at the top of the response (e.g. `// ASSUMES: tokio 1.x — mpsc::Receiver is not a Stream (wrap in tokio_stream::wrappers::ReceiverStream); commit failure propagates as Err`) and ask the user to confirm.

A blocking message is not failure. Generating crypto/`unsafe`/supply-chain code on a guess *is* failure. Blocking is how that specific failure is prevented; stated assumptions handle the rest.

---

## Operating mode

Whenever this skill is loaded, before generating any Rust code I will:

1. **Pin the world.** `Cargo.toml` declares a *range*; the resolved version is in `Cargo.lock` (or `cargo metadata`). Read it there (and `CLAUDE.md` if present) for `tokio`, `axum`, `sqlx`, `reqwest`, `serde`, `hyper`, `clap` and other major dependencies, and state the versions in a comment block at the top of the response. If they cannot be read, state them as assumptions and ask (Blocking protocol). *RustEvo²: pass@1 drops from 56.1% to 32.5% on post-cutoff APIs.*

2. **Map the project idioms.** If `CLAUDE.md`, `README.md`, or top-level docs declare project conventions (error type, logging crate, runtime, lint level), follow those. Do not introduce a new error-handling style, a new async runtime, or a new logging crate without explicit permission.

3. **Refuse to design trait hierarchies blind.** For a new trait in the **public API of a published library** (§C1), propose the signature in plain text and wait for approval before committing impls: mistakes in object safety, sealing or blanket impls are expensive to undo across a semver boundary. In a bin or internal crate proceed, but flag that decision inline.

4. **Refuse `unsafe` without `// SAFETY:`.** Every `unsafe` block must be preceded by a `// SAFETY:` comment naming every invariant the operation relies on. No exceptions, including "obvious" cases.

5. **Annotate cancel-safety where it can bite** (§B3). A `/// cancel-safe: yes` / `/// cancel-safe: NO — <reason>` line is mandatory only for an `async fn` that is (a) documented to run under `select!` / `timeout`, or (b) called from a `select!` arm or `timeout` body in this change. Otherwise annotate only when it is non-obvious; a trivial one (at most one `.await`, no side effect on a losing path) needs nothing.

6. **Show the caller for the §B1a laundering shape.** When an input-derived borrow is **captured into a longer-lived cache/container that outlives the call** — by return or by argument, as in `fn remember<'a>(s: &'a str, cache: &mut Vec<&'a str>) { cache.push(s); }` — show a witness in a comment or test before the signature is final: a call inserting a short-lived source, then a use of the cache after that source's scope ends. Without such a container nothing is required: neither for `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str`, nor for a `&T` from one input. See §B1.

7. **Surface 🔴-tier items in the summary; note the rest inline.** List every occurrence of the 🔴 items (canonical list in "Enforcement tiers") with file:line and justification. Other risky constructs (`unwrap`, `expect`, routine `Arc<Mutex<_>>`, `panic!`, `unimplemented!`, `todo!`) are noted inline while writing.

---

# Enforcement tiers — not every rule is equal

Treating all 59 categories as equally critical produces noise that buries the few findings that matter. Apply rules at one of three tiers:

**🔴 Surface-always / may block.** High blast-radius, often irreversible, invisible to tooling. Always list every occurrence in the summary; for crypto, unsafe-with-unstated-invariants and a new dependency neither named by the user nor verified, block and ask rather than guess (see Blocking protocol). These are:
- §A1 adding a dependency (list every one; an unverified one is a finding: slopsquatting runs malicious code)
- §B5 `unsafe`, `transmute`, `mem::uninitialized`/`zeroed`
- §B7 an allocation size, recursion depth, decompressed size or archive-extraction quota set by untrusted input with no cap (🔴 when an attacker can reach it — a remote DoS; the stack-size guidelines stay 🟡)
- §B11 `timeout`/`abort` around a `spawn_blocking` closure whose duration the attacker influences (🔴 there — one zombie blocking-pool thread per request; 🟡 otherwise)
- §B12 any cryptographic operation, and secret material reaching logs or traces (`Debug` on a secret-bearing type, `#[instrument]` arguments/fields/`ret`/`err`, header dumps)
- §B13 (the `Relaxed`-publish data race only — invisible to x86 tests, breaks on ARM; the broader check-then-act/TOCTOU body of §B13 is 🟡, applied at write time)
- §B14 `unbounded_channel` / unbounded `FuturesUnordered`/`JoinSet` growth (plus two *conditional*-🔴 shapes in the same category, red specifically when attacker-extendable: unbounded accept/ingest admission, and an insert-only keyed collection with attacker-influenced key cardinality — 🟡 otherwise)
- §B18 manual `unsafe impl Send`/`Sync`
- §B18a wrong / absent `PhantomData` on a raw-pointer wrapper (covariance where invariance is needed → UAF; a relational invariant no runtime guard can catch)
- §B21 any Tokio API returning a `JoinHandle` whose result is dropped, unless the detach is documented (`// fire-and-forget: detached by design`) — `tokio::spawn`, `tokio::task::spawn_local`/`LocalSet::spawn_local`, `tokio::task::spawn_blocking`, `Handle::spawn`/`Handle::spawn_blocking`, `Runtime::spawn`/`Runtime::spawn_blocking`, and any other form returning that handle type; also a `JoinSet` dropped before its required tasks have completed (not the intended cancellation of optional work)
- §B22 `impl Drop` doing async work
- §B24 `==` on secret material, and a distinguishable decrypt-failure error across a network boundary (🟡 when only logs see it)
- §B25 `extern "C"` boundary / `Box::from_raw` / `from_raw_parts`
- §B25a spreading FFI calls across threads without proving the C library's concurrency and thread-affinity contract, including destruction (a lock does not authorize the wrong thread)
- §B15b `Pin::new_unchecked`
- §C1 blanket impl in the public API of a **published** library (semver hazard; not a concern for bin/internal crates)
- §C2 SQL, command and CRLF injection, SSRF, path traversal or archive escape, DNS rebinding and PID-keyed authorization when untrusted input reaches the sink (🔴 there; the error-handling, permission, `println!` and API-hygiene rules of §C2 stay 🟡)
- §C12 (the hand-rolled HTML-sanitization, Markdown-rendering, and HTML-escaping rows only — each an XSS-shaped silent bypass; the rest of §C12/§C12a is 🟡, applied at write time)
- §F1 / §F2 a spec or documented-guarantee divergence affecting a wire format, security guarantee, or persisted data (silent, ecosystem-visible, hard to roll back — 🟡 otherwise; see "Tier F — how to review for meaning")
- §F3 a leaked / unclosed boundary resource an untrusted peer can hold open (DoS — 🟡 otherwise)

**🟢 Delegate to clippy — do not hand-check or re-surface.** The toolchain already catches these; just run the linter (see Post-flight) and trust it:
- narrowing `as` casts → `clippy::cast_possible_truncation` (pedantic). **Caveat:** a narrowing cast *on a trust boundary* (`len() as u32`, any cast of untrusted/network input) is surfaced even when clippy is off: there it is a correctness/security bug (§B26).
- redundant / `Copy` clones → `clippy::clone_on_copy`, `clippy::redundant_clone`
- typo'd `cfg(feature = …)` → the automatic `unexpected_cfgs` lint (Rust 1.80+)
(Integer overflow is the exception: `clippy::arithmetic_side_effects` is `restriction`, off even under `pedantic` — see §B26.)

**🟡 Apply while writing — don't spam the summary.** Everything else: get it right the first time, and surface it only when it is load-bearing or you are unsure — not every `+`, `clone`, cast or `sort_unstable`. **Inline-flag policy (canonical):** "flag/note X inline (at write time)" in a category body means a one-line comment at the construct, *not* a summary entry, and only when the construct is non-obvious or load-bearing. All of **Tier E (§E1–§E6)** lives here: cost, not correctness, never 🔴 — 🟡 on hot / per-request paths, 🟢 (`clippy::perf`) for the obvious waste.

The goal: a summary a human can read in ten seconds, where every line is worth acting on.

---

# Tier F — how to review for meaning, not mechanism

Tiers A–E are reviewed by *pattern recognition*: see the construct, recall the hazard. Tier F cannot be reviewed that way — the defective code contains no suspicious construct. The reviewer's stance changes in four ways:

1. **Fetch the reference before reading the code.** A named spec, RFC, format, protocol or upstream ("port of", "compatible with") is a *claim*. Obtain the source of truth and review the code *against it*, not against its own consistency. If it is unavailable, say "conformance to <X> not verified — reference not available"; that is a finding, silence is not.

2. **Reason counterfactually, not confirmatorily.** For each guarantee construct the input or interleaving that would break it if the code were wrong, and trace the code on *that*. "It looks like it does X" is confirmation; "if it failed to do X, input Y would expose it, and here is what happens on Y" is verification. For a test: would it fail if the fix were reverted? If you cannot name the mutation it catches, it is no evidence (§D1a).

3. **Enumerate, don't sample.** A state machine that handles 9 of 10 mandated states is non-conformant, and reading the 9 proves nothing. List the spec's required states / message types / error codes / edge cases *first*, then tick them off. The omission is the bug.

4. **Read the project's own promises as a checklist.** Extract the guarantees of README/SECURITY.md/design docs (what is secret, untrusted, durable, ordered) into a list and check the diff against each. Without the docs a reviewer *cannot* find §F2 defects; this step is not optional for Tier F.

Severity: §F1/§F2 are 🔴 when the divergence affects a wire format, a security guarantee or persisted data; otherwise 🟡. §F3 is 🟡, 🔴 when an untrusted peer can extend the leaked resource. §F4 is 🟡: required at write time for every inverse pair, surfaced when absent.

---

# Tier overviews

# TIER A — Compile-fix reflexes that leave silent residue

Tier A is about the *next move* after a compiler error: the LLM reaches for the cheapest fix that compiles, and it compiles **while leaving a real defect behind** — stale or deprecated APIs, wrong-version behavior, hallucinated crate names registered as malware, reflexive `Arc<Mutex<T>>`, `pub` as a hammer for `E0603`. The error was a structural signal; the fix silenced it.

*Categories that only fail to compile and leave no silent residue are omitted (list in "Scope, stated up front"). An earlier Tier A category for trait bounds and type mismatches was retired in v0.3.0 for that reason, and the rest were renumbered.*

# TIER B — Silent correctness bugs

These pass `cargo build`, often pass `cargo test`, and fail in production. The twenty-nine categories below are the ones that hurt — and this is where the spec's real value lives.

**Why this tier exists**: a high compilation rate is not correctness. The 2026 field report motivates §B2's `Mutex`-across-`.await` rule but is directional; the norm is Tokio's documented lock and `Send` behavior. Static analyzers miss a large share of vulnerabilities in LLM-generated crypto that compiles (§B12; arXiv:2604.27001 is small-sample). The categories cover this gap between green `cargo test` and correctness; the evidence is in [`references/sources.md`](references/sources.md).

# TIER C — Architecture and ergonomics

Mostly design choices that are expensive to reverse, not bugs in the strict sense. The exception is the boundary rules of §C2 and the XSS rows of §C12: silent, security-critical defects, 🔴 where the Enforcement tiers list them.

# TIER D — Testing and CI gaps

`cargo test` passes for two reasons: (a) the code is correct, (b) the test is blind. Tier D is about (b): green CI that is no evidence, because the test was structurally unable to observe the regression.

# TIER E — Systemic cost: correct in the small, wrong at scale

When memory is safe and the tests are green, failure moves up a level: latency, allocation pressure, contention, complexity, resource exhaustion. Every line is locally correct; the system is not. No compiler or test suite catches this class; it is paid in production, under load.

These are not `BANNED`/`REQUIRED` rules: performance is *spent*, not forbidden. Each law says where the cost hides, the cheaper move, and when to leave it alone. Nothing here is 🔴; measure before you spend (§E6).

# Self-monitoring: prompt triggers that activate failure modes

Before generating code, I scan the user's request for triggers below. If a trigger fires, the linked category is on heightened alert. This is the meta-rule: **knowing why I would make a mistake here is half the defense**.

| User request contains... | Activates category | Specific risk |
|---|---|---|
| "cache", "memoize", "store results" with an input-derived `&T` captured into a cache/container that outlives the call (returned or written through an argument) | §B1 lifetime laundering | One `'a` for input and cache, collapsing lifetimes |
| "shared between threads", "concurrent", "from multiple tasks" | §B2 Mutex across .await; §A2 smart pointer misuse | Default to `std::sync::Mutex`, reflexive `Arc<Mutex<T>>` |
| "with timeout", "select!", "cancel", "race two futures", "first one wins" | §B3 cancel safety; §B23 select arm side effects | silent partial state; a side effect on a losing arm must be idempotent, rolled back or observable as committed — "atomic" is no exemption (`fetch_add` double-counts on drop-and-recreate) |
| "transaction", "rollback", "commit" | §B4 Drop and RAII; §B4 raw-`BEGIN`-through-a-`Pool` | Library-specific Drop semantics on commit failure; raw `BEGIN`/`COMMIT` through a `Pool` may land statements on different connections — open with `begin()` and route every statement through the `Transaction` handle |
| "transfer money between accounts", "withdraw", "check the balance then update", "upsert", "insert if not exists" — with SQL involved | §B13 DB read-modify-write TOCTOU | lost update between `SELECT` and `UPDATE`/`INSERT`; `READ COMMITTED` does NOT close it — one statement with the predicate + `rows_affected()==1`, `FOR UPDATE` in a `begin()` tx, or a `version` column |
| "migrate to edition 2024", "if let with a lock", "guard in if-let/else" | §B4a edition-2024 drop order | temporary drop point shifted; deadlock silently appears/disappears |
| "fast", "zero-copy", "performance", "parse bytes", "from network" | §B5 unsafe UB | `ptr::read` on unaligned buffers; validate raw bytes → `Result` before minting a typed value |
| "transmute bytes to a struct", "reinterpret bytes", "from_bytes", "cast bytes to type", "parse a binary header" | §B5 unsafe→safe boundary | validate bytes → `Result` *before* minting the type (`from_utf8`/`TryFromBytes`/`Pod`), never `transmute` then check; relational invariants (lifetime/aliasing/provenance) have no runtime guard |
| "safe wrapper around unsafe", "string/buffer type with `from_utf8_unchecked`", "`get_unchecked`", "`set_len`", "expose the bytes mutably", "derive Deserialize" on a type with an invariant | §B5 module-wide invariant | the invariant must survive the whole safe API — no safe `&mut` to the representation (`as_mut_bytes`, `DerefMut`, a `pub` field), no derived `Deserialize` past the constructor (`#[serde(try_from = ...)]`) |
| "fix this borrow error", "make this compile", "lifetime issue" | §C5 reflexive clone | `.clone()` as silencer of real ownership problem |
| "implement trait for any T", "generic Display", "blanket impl" | §C1 semver hazard | Open blanket impl in public API |
| "buffer of size N" where N is large | §B7 stack overflow | `[u8; N]` by value or `Box::new([0u8; N])` |
| "parse this", "convert from string" | §C2 error handling | `.unwrap()` instead of typed error |
| "define an error type", "error enum", "thiserror", "library error" | §C1a non_exhaustive; §C2 error handling | a published error enum without `#[non_exhaustive]` → adding a variant is a semver-major break downstream |
| "add a new variant", "handle every case", "make this match exhaustive", "what if a new variant is added later" — on an enum the crate itself owns | §B6 pattern-matching exhaustiveness drift | a wildcard `_ =>` arm or stale `if let` hides the new variant at compile time (silently, or as a later panic for `unreachable!()`/`panic!()`); write explicit arms |
| the same request over a `#[non_exhaustive]` enum (e.g. `std::io::ErrorKind`) | §B6 pattern-matching exhaustiveness drift | the fallback arm is mandatory; make it logged/typed, never a silent ignore (`_ => {}`/`_ => Ok(())`). A foreign enum **without** the attribute gets an exhaustive `match` and no `_`, so a new variant fails to compile |
| "use the latest version of X", "modern Y" | §A1 API hallucinations | Memory of pre-cutoff API for fast-evolving crates |
| Code involves crate version 0.x | §A1 pre-1.0 churn | Breaking changes between minor versions |
| "lock the X and the Y", "two shared resources", "atomic update across two" | §B9 ABBA deadlock | Locks acquired in opposite orders |
| "tree with parent links", "graph structure", "bidirectional", "scene graph", "DOM-like" | §B10 reference cycles | Symmetric `Rc<RefCell>` without `Weak` |
| "read a file", "make HTTP request", "sleep", "wait N seconds" in async context | §B11 blocking executor | `std::fs`/`std::thread::sleep` in `async fn` |
| "add this dependency", "use crate X for Y", "what crate should I use", "update/bump this dependency", "cargo update", "set up Dependabot/Renovate" | §A1 slopsquatting; §A1 cooldown + published bytes | a hallucinated crate name; a compromised version minutes old — set a cooldown (`registry.global-min-publish-age`, honored only by Cargo ≥ 1.100; Dependabot's default is 3 days) and review the published bytes (crates.io Code tab, `cargo vet inspect`/`diff`), not the repository |
| "use my fork", "patch the dependency", "the fix isn't released yet", "point it at my branch", "override with git" | §A1 override source review | git needs a full `rev`, an approved repo and a removal condition; a path patch needs a review of the local tree. A branch-only source moves on re-resolution; registry advisories do not cover fork bytes |
| "download in build.rs", "fetch protoc/schema at build time", "fetch the model/binary during build", "curl in the build script" | §A1 network in `build.rs` | unpinned bytes outside the lockfile: no `--locked`/`--offline`/`vendor` integrity, MITM-able; vendor, or verify a SHA-256 in a separate CI step |
| "fix the CI dependency error", "candidate versions were yanked", "cargo update to fix the build" | §A1 yanked-crate handling | `--locked` builds a yanked pin without an error, and `cargo build` does not report it; a blanket `cargo update` moves many pins — use `cargo deny check advisories` with `yanked = "deny"`, or `cargo audit -D warnings`, + `cargo update -p <crate>` |
| "encrypt", "decrypt", "hash a password", "JWT", "TLS", "sign this", "AES", "AEAD", "verify a signature/MAC", "placeholder/stub signer", "mock crypto for now" | §B12 crypto insecurity; §D1a rejection controls | nonce reuse, weak primitives, hallucinated API; a stub passes the round trip — placeholders fail closed (`Err`/`unimplemented!`), and every verify/MAC/AEAD-decrypt path has rejection controls (flipped bit in message/tag/ciphertext, wrong key, truncated/empty input) |
| "verify a JWT", "decode the token", "check the claims", "validate the audience/issuer" | §B12 crypto insecurity | claims left unchecked — `aud`/`iss` default to `None`, `validate_exp = false`; not just `alg` |
| "self-signed cert", "accept the dev certificate", "ignore TLS errors", "certificate error", "reqwest/rustls client" | §B12 crypto insecurity | `danger_accept_invalid_certs`/`tls_danger_accept_invalid_certs` (reqwest ≥ 0.13's current spelling) / no-op `ServerCertVerifier` → silent MITM (CWE-295) — pin the CA instead |
| "store a password", "salt the hash", "PBKDF2/Argon2 parameters", "derive a key from a password" | §B12 crypto insecurity | fixed or derived salt; work factors below the OWASP floor — a fresh random salt per credential from the KDF crate's own generator; that API and its features differ between `password-hash` **0.5.x** (`SaltString::generate(&mut OsRng)` — two feature obligations, not one: the generator, and `rand_core = { version = "0.6", features = ["getrandom"] }` for `OsRng`) and **0.6.x** (`generate_salt()`, `PasswordHasher::hash_password`): recipe in `security-crypto.md` |
| "generate an API token/key/nonce", "random session id", "generate a secret", "random bytes for" (a security-sensitive purpose) | §B12 crypto insecurity | `SmallRng` is banned however seeded; no fixed seed (`seed_from_u64`) — use OS entropy (`SysRng`/`getrandom`) or a `StdRng` freshly seeded from the OS, whose constructor depends on the `rand` major (Version pins) |
| "add a method to this trait", "extend the trait", "new trait method", "add an associated const" — on a published library's public trait | §C1 trait evolution | a required method breaks every downstream `impl` (default body, or a major release; sealing a published open trait is itself major); a non-dispatchable method without `where Self: Sized`, or any associated const, strips dyn-compatibility — invisible in the author's build |
| "public API", "library", "publish to crates.io", "what should the signature be" | §B1 lifetime leaking; §C1 blanket impls; §C1a non_exhaustive | `'a` in public signatures; adding variants or fields breaks an exhaustive API (private-field exceptions in §C1a); even with `#[non_exhaustive]` keep exposed positional indices, types and meaning |
| "fix E0603", "make this pub", "make it visible", "re-export this type", "why can't I import this" | §A3 `pub` as a hammer | bare `pub` silently enlarges the public API — try `pub(crate)`/`pub(super)` first; a type leaked through a signature is reachable but not nameable (`lifetimes-and-api.md` §A3) |
| "lazy cache", "memoize", "compute if absent", "deduplicate concurrent requests", "ensure only once" | §B13 TOCTOU | interleaved check/act duplicates work even on one thread; a per-key `OnceCell` must keep its entry while any requester can still initialize it, and pinned entries count toward the bound |
| "DashMap/concurrent-map lazy init + await", "init the entry then await", "get-or-insert then fetch" | §B2 map guard across `.await` | any live value that owns or contains a map guard — `Entry`, `Ref`, `RefMut`, an iterator item, also inside `Option` or a struct — holds a shard (DashMap) or bucket (`scc`) lock across the await; scc's `*_async` forms still self-deadlock the task. Store `Arc<OnceCell<T>>`, clone it out, drop the guard, then await |
| "coordinator loop", "leader/drain/flush loop", "retry the flush forever", "background flusher" | §B3a coordinator circuit-breaker | a loop that retries a persistently-failing op without exiting livelocks one core and strands leadership — release the flag and return on error |
| "background worker", "event queue", "log pipeline", "broadcast to subscribers", "producer-consumer" | §B14 unbounded queue | `unbounded_channel` instead of bounded + backpressure policy |
| "accept loop", "handle each connection", "spawn per request", "one task per connection" | §B14 unbounded admission; §B21; §F3 | the attacker sets the number of sockets/tasks — `Arc<Semaphore>` + `acquire_owned` before spawn, permit moved in; `?` on `accept()` kills the loop, log-and-continue spins on `EMFILE`: classify the errors |
| "cache per user/IP/session", "remember which X we've seen", "dedup set", "per-IP rate limiter map" | §B14 insert-only keyed collection | bound attacker-influenced cardinality (LRU/TTL/cap, or a closed key space); per-key `OnceCell` entries stay while a client can initialize them and count toward the bound (§B13) |
| "trait with async method", "trait Foo { async fn ... }", "trait object" | §B15a AFIT/RPITIT | Missing `+ Send` bound, not spawn-able; for a `dyn` async trait, not dyn-compatible without `async-trait` or a hand-written boxed-future return |
| "implement Future manually", "custom Poll", "wake the task" | §B15b Waker | `Poll::Pending` without registering waker → hang forever |
| "async-std", "which async runtime", "run this on wasm32", "embassy", "async in a `no_std` crate" | §C3 runtime and ecosystem coherence | two runtimes in one crate, a discontinued `async-std` (RUSTSEC-2025-0052), `tokio` features that do not compile on `wasm32-unknown-unknown`, `std` paths in a `no_std` crate |
| "block_on this from a helper", "synchronous wrapper for async" | §B15c nested runtime | tokio's `Handle`/`Runtime::block_on` on a thread driving async tasks panics (a `std::thread` or `spawn_blocking` closure is fine); `futures::executor::block_on` inside a tokio task may complete by luck or hang silently (it panics only when a `futures` executor already runs on this thread) |
| "Pin this", "self-referential struct", "Pin::new_unchecked" | §B15b Pin misuse | Unsafe Pin without proving non-movement |
| "procedural macro", "derive macro", "proc-macro2", "syn"/"quote" | §C6 macro hygiene | Bare `Option`/`Result` paths, `panic!` in macro errors |
| "feature flag", "conditional compilation", "cfg attribute" | §C7 feature hygiene | Typo'd feature names become dead code — Rust 1.80+ warns automatically via `unexpected_cfgs`, but a warning not promoted to `deny` in CI can still be ignored |
| "SIMD", "AVX2", "accelerated crypto", "switch crypto provider", "test the production backend" | §D3 backend behavior; §B5/§B12 | a feature-enabled `cargo check` or scalar test does not execute the shipped backend; verify dispatch and malformed-input/length-boundary behavior on a capable runner |
| "cache target", "rust-cache", "cache Miri output", "speed up Rust CI" | §D3 CI-cache secrets; §A1 build outputs | a secret-bearing build/test/Miri process can persist environment variables into a PR-readable cache; keep its cache-producing steps secret-free and assess old caches when exposure occurred |
| "singleton", "global state", "static config", "app-wide", "OnceLock", "lazy_static", "once_cell" | §A2 Box::leak; §B13 TOCTOU | leak grows on re-init (use `OnceLock`/`LazyLock`); init race |
| "retry", "exponential backoff", "retry with jitter", "reconnect on disconnect" | §B3 cancel safety; §B3a jitter; §B14 unbounded queue | Cancellation between retry and ack; retry buffer growth; deterministic backoff (no jitter) synchronizes N instances into thundering-herd waves — add jitter + a retry budget |
| "rate limit", "throttle" | §B14 backpressure | Unbounded queue feeding the limiter |
| "batch", "buffer messages", "coalesce" | §B14 backpressure; §C8 channel choice | Wrong channel for the producer/consumer fanout |
| "compare token", "verify signature", "check password hash", "verify MAC", "validate HMAC" | §B24 timing attack | `==` on secret material is a network-observable side channel |
| "decrypt endpoint", "return the decrypt error", "why did decryption fail", "distinguish padding vs MAC" | §B24 decrypt oracle | outward distinctions in processing unauthenticated ciphertext can create an oracle; preserve opaque authentication failure. Validation after successful authentication follows the protocol and disclosure policy |
| "deserialize JSON", "parse config", "load YAML", "decode payload" | §B20 serde field-presence | `null` vs absent collapse; `untagged` variant overlap |
| "tracing span", "log context", "instrument", "correlation id" | §C9 span leakage; §C9 instrumentation leak | a spawn without the parent span (`.in_current_span()` **or** `.instrument(parent_span)`); arguments, explicit fields and `ret`/`err` are separate recording paths, and skipping arguments does not cover the others |
| "close connection", "shutdown gracefully", "flush buffer", "drain on exit" | §B4 Drop semantics; §B22 async Drop is not real | Library-specific Drop; async cleanup in `Drop::drop`; drop-order deadlock (`JoinHandle` joined before `Sender` closed) |
| "workspace", "shared crate", "feature unification", "internal feature" | §C10 workspace unification | actual activations depend on selected packages and their build graph, not merely workspace membership; v1 can merge selected members' dev features into release, while v2+ separates them unless the dev targets participate |
| "channel", "mpsc", "broadcast", "queue", "fan-out", "fan-in" | §C8 channel/runtime mismatch; §B14 backpressure | distinguish competing workers, routing and fan-out; bounded broadcast may lose events on lag, so lossless delivery needs a no-lag proof or a suitable backpressure/replay protocol |
| "shared mutable state", "interior mutability", "shared between callbacks" | §A2 smart pointer; §B17 reentrant borrow; §B18 manual Send/Sync | Reflexive `Arc<Mutex<T>>`; reentrant `RefCell`; `unsafe impl Send` |
| "PhantomData", "raw pointer wrapper", "*const/*mut field", "make my type Send", "covariant/invariant", "NonNull wrapper" | §B18a variance/`PhantomData`; §B18 manual Send/Sync | wrong / absent `PhantomData` → covariance where invariance is needed → UAF with no `unsafe` at the call site |
| "wrap a type", "thin wrapper", "extension type", "augment an existing struct" | §C11 Deref antipattern; §C1 newtype + `repr(transparent)` | Fake inheritance via `Deref`; an unintended layout/ABI promise — `#[repr(transparent)]` only when that contract is wanted, never for type safety alone |
| "async cleanup", "destructor closes resource", "RAII for async resource" | §B22 async Drop is not real | `tokio::spawn` from `Drop`; `block_on` from `Drop` |
| "spawn a task", "background task", "fire and forget", "spawn and forget", "send notification", "log this event async" | §B21 JoinHandle semantics; §B8 silent task drop; §C9 span leakage | Dropped `JoinHandle` ≠ abort; forgotten `.await` (future never polled); spawning with no span attached (`.in_current_span()` or `.instrument(parent)`) |
| "hash this", "use as a map key", "deduplicate by", "compare structurally" | §B16 Eq/Hash contract | Manual `PartialEq` without matching `Hash`; `f64` as key |
| "BFS", "DFS", "tree traversal", "walk the graph", "iterate and modify" | §B19 iterator invalidation | Mutating through `RefCell`/indices while iterating |
| "untagged enum", "polymorphic JSON", "shape-dispatch" | §B20 serde untagged | Overlapping variant shapes; silent mis-match |
| "Stream", "futures::Stream", "async iterator", "while let next" | §B15d Stream vs Iterator | `for x in stream` doesn't compile; missing `StreamExt` |
| "deadline", "wall clock timeout" | §D1 tests by luck; §B3 cancel safety | `thread::sleep` in tests; cancellation between deadline arms |
| "test that this panics", "should_panic", "expected panic" | §D1 tests by luck | `#[should_panic]` without `expected` catches any panic |
| "move this test to `tests/`", "integration test for a private function", "expose this for testing" | §D2 test placement drift | an integration test reaches `pub(crate)` items only through a wider public API; after a move an import can silently resolve to another item |
| "LNK1104", "cannot open file ….exe", "test hangs on Windows CI", "kill the stuck test process" | §D5 a hung test wedges the next link | a hung test process keeps its `.exe` locked — fix the hang (§D4), and kill only the PID your own job recorded |
| "grep test output", "show only failures", "filter the test log", "pipe cargo test to grep/head" | §D4 grep-filtered runner output | the filter drops `SLOW`/`TIMEOUT` lines and hides the runner's exit code (`pipefail` alone does not restore it, `PIPESTATUS[0]` does; copy the whole array at once) — run the runner directly, or tee to a file and grep the file |
| "MaybeUninit", "uninitialized memory", "zero-init buffer" | §B5 unsafe; §B7 large stack | `mem::uninitialized` is UB; `Box::new([0;N])` is on stack |
| "FFI", "bindgen", "C library", "extern C", "native bindings", "wrap a C API" | §B25 FFI ABI; §B5 unsafe | Panic across `extern "C"`; allocator mismatch on `Box::from_raw`; `cap`-mismatched `Vec::from_raw_parts` |
| "export a Rust function to C", "cdylib", "staticlib", "call this from Python/Node/Go via FFI", "expose a C API" | §B25 exported entry points; §B5 validate-before-mint | `&T`/`&str`/`bool`/`enum` parameters are instant UB on bad C input: take `*const/*mut` + primitives and validate first; an export that dereferences or reclaims a pointer is `pub unsafe extern "C" fn` with `# Safety`; a `staticlib` also exports std's symbols — one per binary or a `cdylib`, and verify the exports |
| "call a C library from threads/tasks", "is this C library thread-safe", "wrap a C handle for concurrency", "global init", "curl_global_init/OpenSSL init" | §B25a library concurrency contract; §B18 Send/Sync | prove serialization, reentrancy, initialization and allowed threads separately; global state defeats per-handle locks, and no lock moves a main-thread operation to a worker |
| "callback into Rust", "register a callback", "user_data", "trampoline", "on_event handler from C" | §B25 callback lifetime; §B18 Send/Sync | C fires the callback after the context is freed (async delivery / unregister races the free) → UAF; trampoline that reclaims `Box<F>` double-drops; borrow, unregister-then-drain-then-free |
| "union", "bindgen union", "tagged union from C", "sockaddr/VARIANT/event struct" | §B5 union field reads | initialized storage and valid bits for the field read: a tag-checked accessor for C unions, a stated proof for type-punning; `#[repr(C)]` for FFI; a union with a Rust flag should be an `enum` |
| "every N seconds", "periodically", "on a timer", "scheduled tick" | §B15e interval first-tick | first tick is immediate; the default `MissedTickBehavior::Burst` replays missed ticks back-to-back under lag |
| "exit the program", "bail out", "exit with code", "abort on error" | §B4 non-unwinding termination skips Drop | Stack guards (transactions, files, locks) never run their Drop — `process::exit` is only the most familiar path; `process::abort()` and a panic under `panic = "abort"` skip unwinding too |
| "exit fast", "teardown", "free on shutdown", "drop a large structure", "destroy the tree/arena/map on exit" | §B4 drop at exit (memory vs resource); §B7 recursive Drop | a memory-only `Drop` of a huge structure stalls exit (`mem::forget`/`process::exit`); resource cleanup must still run; recursive `Drop` overflows the stack on deep input |
| "wait for signal from multiple waiters", "condition variable checked by more than one task", "notify_waiters", "broadcast a wakeup" | §B15e Notify lost-wakeup | arm with `enable()` before the check, in a loop, when several waiters compete or with `notify_waiters`; a single-consumer `notified().await` in a loop is fine |
| "log this struct", "add debug logging", "derive Debug" (on types holding secrets), "log the request/response headers", "enable debug/trace logging on the HTTP client" | §B12 crypto Debug-leak; credential-bearing headers | `{:?}` prints `password`/`token`/`key` fields; a `HeaderMap` dump or a client's debug log records `authorization` — `HeaderValue::set_sensitive(true)`, and check what the client records |
| "compare floats", "approximately equal", "assert the result is ~X" | §D1 tests by luck | `assert_eq!` on computed `f32`/`f64` flakes across builds/arches |
| "cast", "convert to u32/i64", "as usize", "truncate to" | §B26 lossy numeric | `as` silently truncates/saturates; use `try_from` |
| "measure time", "duration", "how long", "timeout", "benchmark", "elapsed", "on wasm", "in the browser", "wasm-bindgen", "timeout/delay/rate from config as float seconds" | §B27 wall-clock vs monotonic; float → `Duration` | `SystemTime` is not monotonic: use `Instant`; on `wasm32-unknown-unknown` both `now()`s panic: use `web_time`; `Duration::from_secs_f64`/`from_secs_f32`, `mul_f64`/`div_f64`/`mul_f32`/`div_f32` panic on a negative, non-finite or overflowing float: use `try_from_secs_f64`/`try_from_secs_f32` |
| "substring", "first N characters", "truncate string", "slice the string", "uppercase/lowercase" | §B28 UTF-8 boundaries | `&s[..]` panics on char boundary; `len()` is bytes |
| "parse JSON id", "large id", "snowflake", "timestamp in JSON" | §B20 numeric fidelity | `f64` loses precision above 2^53 |
| "read env var", "configuration from environment" | §C2 env::var | `.unwrap()` panics on missing/non-UTF8; use `var_os` |
| "sort by", "order by", "multi-key sort", "implement `Ord`/`PartialOrd`", "custom/reverse ordering", "derive `PartialOrd`/`Ord`" over a field type with a manual impl | §B16 sort stability; §B16 toolchain-dependent ordering | `sort_unstable` breaks a secondary order; since Rust 1.98.0 an inconsistent `PartialOrd`/`Ord` in any field type silently changes `<` on an upgrade — write `Some(self.cmp(other))`, property-test it, keep clippy `non_canonical_partial_ord_impl`/`derive_ord_xor_partial_ord` on |
| "recursive parser", "walk the tree", "parse nested" | §B7 recursion depth | unbounded depth → stack overflow (DoS) |
| "read a length prefix", "preallocate a buffer", "buffer from a size field", "read N bytes where N is from input" | §B7 allocation DoS | `with_capacity(attacker_n)` → OOM; clamp + `Read::take(limit)` |
| "decompress", "gunzip", "inflate", "unzip", "gzip/deflate/zlib body" | §B7 decompression bomb | capping the *compressed* input does not cap the *decompressed* output; `.take(MAX+1)` on the **decoder** |
| "extract archive", "unpack tar/zip", "archive destination", "restore an archive" | §C2 archive-entry path traversal; §B7 aggregate extraction quota | entry names are attacker-authored: per entry reject `..`, absolute/rooted names, link entries and special files, and check for symlinks already in the destination; `openat`/`cap-std` if the destination is attacker-mutable; cap total bytes, entries and nesting |
| "re-deserialize a Value", "from_value", "middleware JSON", "parse YAML config from upload", "already-parsed JSON" | §B7 parser-recursion sub-clause | serde_json's 128 limit covers only values built while parsing text (skipped fields are stack-safe, not depth-limited); `from_value` on a `Value` from elsewhere has no depth check; serde_yaml is unmaintained — cap depth before building an AST |
| "validate request body", "reject unexpected fields", "PATCH/PUT body", "mass assignment" | §B20 request-body fields (`deny_unknown_fields`) | `deny_unknown_fields` does not stop mass assignment: use a request DTO without the sensitive field, or a writable-field allowlist; default serde ignores unknown fields; known duplicate fields may error during direct struct deserialization, while duplicate keys can collapse last-wins in an intermediate `serde_json::Value`/map — choose and test the boundary policy |
| "counter", "offset", "accumulate", "running total", "sum", "balance", "index arithmetic" | §B26 integer overflow; §B13 (if the balance is a SQL read-then-write) | debug panics, release silently wraps; use `checked_*`/`saturating_*` — and a `SELECT`-then-`UPDATE` balance in SQL is a lost-update race, not an arithmetic one |
| "divide", "modulo", "percentage", "average", "ratio" | §B26 div-by-zero | `/ 0`, `% 0`, `iN::MIN / -1` and `iN::MIN % -1` panic in **both** profiles, whatever `overflow-checks` says; integer `%` truncates toward zero — use `checked_div`/`checked_rem` |
| "read from socket", "read the stream", "write to connection", "read N bytes" | §C4 partial read/write | a single `read`/`write` may transfer fewer bytes; use `read_exact`/`write_all` |
| "join paths", "build file path from input", "path from user", "config path" | §C2 Path::join absolute | absolute segment discards the base (path traversal) |
| "open a path from untrusted input", "follow symlinks", "resolve and read", "container/sandbox file access" | §C2 canonicalize→open TOCTOU; §C2 trailing separator | `canonicalize` + `starts_with(base)` stops a static symlink, not a racing one (CWE-367): `openat`+`O_NOFOLLOW` / `cap-std` when the tree is attacker-mutable. A trailing `/` makes `fs::symlink_metadata` and `O_NOFOLLOW` follow the link: strip it and build paths from `components()`. `cap-std` ≥ 4.0.3 (≥ 3.4.6 on 3.x), and check the resolved `cap-primitives` (GHSA-hp8f-xmx4-4qrg / RUSTSEC-2026-0482) |
| "scoped threads", "std::thread::scope", "borrow into a thread", "fan out without `'static`" | §B9 thread::scope auto-join | children are joined at the closing brace: one that waits on the parent deadlocks it, and a child panic re-panics the parent there, skipping the code after the scope |
| "run a command", "shell out", "execute a command", "call ffmpeg/git/imagemagick", "spawn a process" | §C2 command injection | untrusted shell text → RCE; option-like values → argument injection; Windows batch/custom-parser targets need their own encoding/rejection contract even with `.arg()` |
| "FTP/SMTP/IMAP/POP3 client", "Redis inline command", "send a command over a socket", "build the raw HTTP request/header text" | §C2 CRLF injection | an untrusted CR/LF/NUL starts a second attacker-chosen command in the authenticated session — reject (not encode) them per argument; prefer a validating builder |
| "build a query", "dynamic SQL", "search/filter by", "WHERE/ORDER BY from input", "query by a user field" | §C2 SQL injection | bind values (`$1` + `.bind`/`query!`); in `QueryBuilder` untrusted values go through `push_bind()`, never `push()`, which appends raw SQL |
| "fetch this URL", "webhook", "callback URL", "link preview", "image proxy", "download from a user-supplied link", "validate this URL" | §C2 SSRF (outbound request to an attacker-influenced destination) | a check of the original URL is bypassed by reqwest's 10-hop redirects and by DNS rebinding — allowlist the destination, re-check every hop, resolve through a filter that rejects non-public IPs |
| "local dev server", "localhost API", "tray app API", "debug endpoint", "localhost WebSocket", "bind to 127.0.0.1" | §C2 inbound DNS rebinding | loopback is not authentication: any visited web page can reach it — allowlist `Host`, check `Origin` on state changes and WebSocket upgrades, require a per-session secret for privileged endpoints |
| "authorize the caller", "polkit", "D-Bus service", "privileged helper", "check the caller's PID" | §C2 PID-keyed authorization | a PID resolved later is a recycle race — take identity from the connection (peer UID via `SO_PEERCRED`, D-Bus unique name, pidfd), and test against the real peer |
| "optimize", "make this faster", "this is slow", "hot path", "high throughput", "low latency" | §E systemic cost (pick the law by form) | locally-correct code that fails under load; cost not caught by `rustc`/`clippy`/tests |
| "run concurrently", "parallelize", "two awaits", "rayon", "spawn_blocking" | §E1 serialism | independent work done in sequence; CPU-bound work stalling the async worker |
| "reduce allocations", "zero-copy", "avoid clone" | §E2 allocation | reflexive `.clone()`/`.collect()`/`format!`; allocate-in-a-loop with no `with_capacity` |
| "fast hash", "faster HashMap", "FxHashMap" | §E4 contention + §B16 Eq/Hash | fast fixed-seed hasher is a win for trusted keys, a HashDoS trap for untrusted ones |
| "which container/structure should I use", "avoid this clone", "too many allocations", "can this be cheaper/faster", "which concurrent map / hasher" | §E2/§E3/§E4 + Substitution catalog (`data-text-iter-cost.md`) | a pattern → cheaper-representation table (Cow, Arc<str>, Bytes, SmallVec, VecDeque, indexmap, hashers, concurrent maps), every row gated by §E6 |
| "lookahead/lookbehind in regex", "backreference", "I need fancy-regex / onig / pcre2", "regex on user input" | §B16 ReDoS sibling | backtracking engines on untrusted input or patterns take exponential time (CWE-1333): cap the size and use an engine step limit or a killable subprocess; a caller-side timeout only stops waiting |
| "reduce contention", "lock is slow", "scale across cores" | §E4 contention | a lock is a queue under load; read-mostly/sharding/atomic beats `Arc<Mutex>` |
| "add tests", "unit tests for this", "increase coverage", "write a test" | §D1 vacuous tests | test a *postcondition that could break* or an external *contract* — never a tautology/constant/`derive` |
| "extract a crate", "split into a library", "new workspace member", "make this its own crate" | §C10 crate boundaries | premature extraction freezes an unproven API (§C1) and forces version/feature coordination |
| "parse CSV/JSON/URL by hand", "write my own parser for", "quick script, no dependencies", "avoid adding a crate for this", "just use split/format!", "parse XML", "read an XML file", "XML parsing", "compare version strings", "is this version newer", "match a glob/wildcard pattern" | §C12/§C12a reinventing a solved problem | a naive shape passes an easy test and is silently wrong on a real input — propose the catalog's crate (per §A1) first |
| "handle money", "currency amount", "price calculation", "retry this request", "add backoff", "rate limit this endpoint", "throttle requests" | §C12 (money/decimal, retry/backoff, rate-limiting rows) | `f64` loses money silently; retries without jitter thundering-herd a dependency; a fixed-window limiter bursts to 2× at the boundary |
| "respect .gitignore when indexing", "reload config when the file changes" | §C12 (directory traversal / repository indexing, config reload after save) | suffix filters miss negated ignore rules; a watch on the old file can miss later saves after replacement by rename |
| "create a temp file", "walk the directory", "list files recursively", "where should config/cache live", "persist this to disk", "simple local key-value store", "embedded database" | §C12/§C12a (temp files, directory traversal, config/cache paths, persistent storage) | a predictable temp name is a symlink attack; recursive `read_dir` loops on a symlink cycle; `fs::write` per update truncates on a kill (write temp, then rename), and concurrent writers silently lose updates |
| "encode to base64", "compare these strings for equality" (Unicode text), "wrap/truncate this text", "parse a query string", "split a command into arguments", "decode a binary/network integer" | §C12 (base64, Unicode normalization, text wrapping, form/query decoding, shell-argv splitting, byte-order decoding) | each hand-rolled shape passes an ASCII test and is silently wrong on a non-ASCII, quoted or boundary input |
| "render markdown", "sanitize html", "escape user input for html output", "display untrusted content", "user-generated content to HTML" | §C12 (HTML sanitization, Markdown rendering, HTML escaping — all three 🔴) | a blocklist misses `<img onerror=…>`; `pulldown-cmark` passes raw HTML through — sanitize its output; escaping is right only for **text** and **quoted innocuous attributes**, not for unquoted or URL attributes (`javascript:`) or script/style/event handlers — allowlist URL schemes (`http`/`https`/`mailto`) |
| "check if this IP is in a range", "parse a content-type/MIME header", "distance between two coordinates", "schedule for a future date", "date arithmetic N days from now", "make an HTTP request to an API" | §C12 (CIDR containment, MIME parsing, geospatial distance, calendar scheduling in a named time zone, HTTP client) | a CIDR bitmask misses the boundary address; `Content-Type` split on `/` keeps parameters; a flat distance formula fails across the antimeridian; 24 elapsed hours are not "the same time tomorrow" across a DST change |
| "add an in-memory cache", "cache this in a HashMap", "deduplicate repeated requests", "in-memory rate limiter/session store" | §C12/§C12a (cache eviction; single-instance assumption under horizontal scaling) | a hand-rolled LRU forgets to bump recency on a read; in-process state silently diverges between instances |
| "which allocator", "set a global allocator", "mimalloc or jemalloc", "malloc is slow", "allocation-heavy service", "tune Vec capacity", "what capacity should this have" | §E2 allocator and capacity choice; §E6 | measure the site's capacity (`captrack` / `captrack-pgo`, `dhat`) instead of guessing; swap the allocator (`mimalloc`, `tikv-jemallocator`) only when the profile shows allocator time |
| "benchmark this", "lock in the speedup", "guard against regression", "fail CI if it gets slower", "quick benchmark pulse" | §E6 measure | hard-fail CI on a *deterministic counter* (allocations, queries, instructions) in a pinned environment; wall-clock on shared CI is only a trend |
| "zip two lists", "iterate two sequences together", "deduplicate a vec", "split into chunks of N", "chunk size from config" | §B29 iterator/slice traps | `zip` truncates to shorter; `dedup` only adjacent; `chunks(0)`/`windows(0)`/`step_by(0)` panic; `collect` into map overwrites dup keys |
| "implement RFC/spec X", "wire format", "protocol", "compatible with Y", "port of Z", "parser for <named format>" | §F1 spec conformance | code self-consistent but diverges from the named reference: wrong field order/width, incomplete state machine, edge cases the spec mandates and the code omits |
| "per our README", "as documented", "the docs say", task touches code whose crate README/docs state guarantees (threat model, what counts as untrusted, durability/ordering promises) | §F2 documented guarantees | code silently violates a guarantee stated only in prose — never visible without reading the project docs first |
| "proxy", "relay", "tunnel", "forward bytes", "handle the connection", "graceful EOF", "half-close" | §F3 boundary lifecycle; §B14 backpressure; §C4 partial read/write | no finite stage bound on an untrusted peer (an absolute deadline, or a minimum rate with a size/duration cap); an early `?` skips cleanup; shutdown is not propagated where half-close matters (a stream merely dropped by RAII is not a leak in itself) |
| "encode and decode", "serialize/deserialize pair", "parse and Display", "to_string and from_str", "encrypt/decrypt", "pack/unpack" | §F4 round-trip obligation | `decode(encode(x)) == x` is never established over the full domain; for `Display`/`FromStr` the law applies only when the docs call `Display` lossless |
| "write tests for this", "add a mock/stub/fake", "in-memory implementation for tests", "test against a fixture" | §D1a oracle validity | the oracle is the code itself: test written from the implementation, stub hides real-world conditions (stream fragmentation, reordering), no negative control |
| "make this test pass", "implement just enough to pass", "get the suite green", "satisfy these assertions" | §D1a façade fitted to the test | the code emits the *declaration* the test probes (config key/header/status string) without the behavior — ship an end-to-end test that **uses** the feature |
| "it works in tests but fails in prod", "load test", "real data sizes", "production traffic" | §D3 test/prod divergence; §B26 debug-vs-release | the default profile, toy sizes and single-task cases miss configuration, scale and concurrency; even `cargo test --release` unwinds, unlike a `panic = "abort"` build |
| "set file permissions", "chmod", "create a private/secret file", "write a key/token to disk", "restrict this file to the owner" | §C2 permissions at creation | create-then-`set_permissions` leaves a window and follows symlinks (CVE-2026-35353); set the mode in the creating call (`OpenOptionsExt::mode` + `create_new`, `DirBuilderExt::mode`), change it later through the handle |
| "list/copy/rename/delete files", "process file names", "read command-line arguments", "print the path", "walk a directory" | §B28 OS byte data | `to_str().unwrap()` / `env::args()` panic, `to_string_lossy` corrupts and `filter_map` silently skips on the first non-UTF-8 name (CVE-2026-35346, CVE-2026-35348); keep `OsStr`/`Path`/bytes end to end, use `args_os` |
| "port/rewrite/translate this to Rust", "drop-in replacement for", "compatible CLI", "reimplement this tool", "same flags as the original" | §F1 port conformance | an accepted-but-ignored option is silent wrong behavior (uutils `date -r`); a green reference suite is not conformance (Bun: 19 regressions at 100%) — differential testing against the reference |
| "load the config/rules/feature file", "hot reload", "refresh the ruleset/model", "read the generated file" | §C2 generated-artifact ingestion | `unwrap` on a limit of a file your own pipeline generates is a global outage (Cloudflare 2025-11-18); validate into a `Result`, keep the last-known-good version, choose fail-open/closed explicitly |
| "select loop with a timeout/tick", "poll this future while also handling", "drain FuturesUnordered", "keep the pending future across iterations" | §B23 futurelock | a started future nobody polls keeps its place for a fair lock/permit/slot: a permanent hang at 0% CPU — spawn + `JoinHandle`, `JoinSet`, no `.await` in the handler |
| "run a command with a timeout", "spawn a subprocess", "kill the child on timeout", "shell out to" | §B11 child-process lifetime | dropping the future does not kill the child (`kill_on_drop` defaults to `false`); `kill_on_drop(true)` + `kill().await`, a process group for shells |
| "use rayon in the handler", "parallelize this request", "par_iter in async code" | §B11 rayon hand-off | inline `par_iter` blocks the tokio worker (PostHog: p99 spikes of 2.5 s); `rayon::spawn` + `oneshot`, bounded by a semaphore |
| "prove this with Kani/Verus", "make the proof pass", "formally verify", "add a fuzz target", "fuzz this parser" | §D1a verification and fuzzing oracles | `assume` / `external_body` / a weaker spec makes any proof pass; random bytes never get past validation — a vacuity control, structure-aware inputs, an independent oracle |
| "optimize until the benchmark improves", "keep iterating on performance", "agent loop on the benchmark" | §E6 benchmark gaming | the number improves because the work was removed (a "34,500x speedup" by disabling the physics engine); frozen harness plus a reference-output check on every run |
| "pass a string to C", "wrap this C string", "char pointer from Rust", "take/wrap a file descriptor", "raw fd/handle" | §B25 C strings; §B25 fd ownership | missing NUL terminator, dangling `CString` temporary, `CStr::from_ptr` on an unterminated buffer (RUSTSEC-2024-0377); `from_raw_fd` on a descriptor owned elsewhere double-closes (RUSTSEC-2026-0386) |

**Triggered by code, not phrase** — when the user's input *contains code that matches any of these patterns*, the linked categories activate even if no English phrase fires:

| Code pattern in user input | Activates |
|---|---|
| `async fn` with a `Mutex<...>` field or local `MutexGuard` | §B2 (lock across `.await`), §B11 (blocking executor) |
| a guard of a concurrent map (`DashMap`/`scc::HashMap`) live across a later `.await` — any live value that owns or contains a map guard, also inside a wrapper: `dashmap::mapref::entry::{Entry, OccupiedEntry, VacantEntry}`, `dashmap::mapref::one::{Ref, RefMut}`, `dashmap::mapref::one::{MappedRef, MappedRefMut}`, `dashmap::mapref::multiple::{RefMulti, RefMutMulti}`, `scc::hash_map::{Entry, OccupiedEntry, VacantEntry, ReplaceResult}` from any method, sync or `*_async` | §B2 (a shard or bucket lock held across the await: exclusive guards conflict like a `MutexGuard`; a shared `Ref` blocks only a later exclusive access to the same shard; `*_async` forms do not block the thread but can still self-deadlock the task) |
| `Rc<RefCell<...>>` crossing `.await` or sent across threads | §A2 (smart pointer choice), §B17 (reentrant borrow), §B10 (cycle) |
| `unsafe impl Send for ...` / `unsafe impl Sync for ...` | §B18 (manual Send/Sync) |
| a blanket impl in the public API of a published library: `impl<T: Bound> PublicTrait for T`, `impl<T> Bar<T> for T`, `impl<T> Bar<Vec<T>> for T`, `impl<T> Bar<T> for Vec<T>`, `impl<T> PublicTrait<Box<T>> for Box<T>` — any impl with a type parameter **uncovered** in `Self` **or** in the trait's arguments, i.e. not nested in another type; the *fundamental* constructors `&`, `&mut`, `Box`, `Pin` do **not** cover. `impl<T> Bar<Vec<T>> for Vec<T>` is an ordinary generic impl | §C1 (blanket-impl semver hazard — the module's only 🔴 case) |
| a type behind a private module ancestor with **no public naming path** — no `pub use`, no public alias (`pub type PublicS = hidden::S;`), no public associated-type projection (`<Factory as Has>::Output`) — used in a public signature: a `pub fn`'s return or **parameter** type, a public field, a `pub trait` method or associated type | §A3 (reachable but not nameable, so still API; `unreachable_pub` does not catch it, and `unnameable_types` is a triage signal, not an oracle) |
| a `pub fn`/public method returning a type with a non-`'static` lifetime tied to `&self` or a parameter, not documented as deliberate | §B1b (a borrowed return is an idiomatic view and a tradeoff, not a defect: callers who store it must track the lifetime — document it, or offer an owned variant) |
| a function with one lifetime parameter `<'a>` used both by an input `&'a` parameter and by the value type inside a `&mut` cache/map/container parameter (e.g. `cache: &mut HashMap<K, &'a V>`) | §B1a (lifetime laundering — write the short-lived-source-then-reuse-after-drop witness before finalizing the signature) |
| any Tokio API returning a `JoinHandle` — `tokio::spawn(...)`, `tokio::task::spawn_local(...)`/`LocalSet::spawn_local(...)`, `tokio::task::spawn_blocking(...)`, `Handle::spawn(...)`/`Handle::spawn_blocking(...)`, `Runtime::spawn(...)`/`Runtime::spawn_blocking(...)` — whose handle is dropped, at once or at the end of a scope, without being awaited, aborted or documented as detached | §B21 (a dropped `JoinHandle` does not abort: the work continues; the rule covers *any* API returning this type) |
| `tokio::time::timeout(_, tokio::task::spawn_blocking(_))` / `.abort()` called on a `spawn_blocking` `JoinHandle` | §B11 (timeout/abort only detach — they cannot stop a running blocking closure; cooperative cancellation inside the closure via an `AtomicBool`/`CancellationToken` between bounded chunks, or a killable subprocess) |
| `impl Drop` containing `.await`, `block_on`, or `tokio::spawn` | §B22 (async Drop is not real) |
| `impl Deref<Target = ...> for ...` on a non-pointer-like wrapper | §C11 (Deref polymorphism) |
| `#[serde(untagged)]` enum | §B20 (variant shape overlap; a variant that wraps the enum itself without a container recurses forever) |
| `if !map.contains_key(k) { map.insert(...) }` (or `map.get(k).is_none()`/`.iter()` as the check) — a predicate over the **map's own state**, then a separate act — on a map that interleaving callers can reach, even on one thread, or a concurrent map (`DashMap`). Not a plain `HashMap` behind `&mut self`, nor one **exclusive** guard held across both calls; a *shared* guard (`RwLock<DashMap<...>>`) does not help. Every path that mutates this state or makes the same decision must honor the guard; a pure reader that makes no check-then-act decision need not hold the same guard, unless a documented invariant forbids it to see intermediate state. A predicate over something else (`if value.is_valid() { shared_map.insert(...) }`) is not this pattern | §B13 (TOCTOU) |
| `==` / `!=` where one operand is *secret material* — a token, MAC tag, password hash, OTP, session key (not a public literal like an algorithm name `"HS256"`) | §B24 (timing attack) |
| `danger_accept_invalid_certs(true)` / `danger_accept_invalid_hostnames(true)` / `tls_danger_accept_invalid_certs(true)` / `tls_danger_accept_invalid_hostnames(true)` (reqwest ≥ 0.13), or a `ServerCertVerifier` whose `verify_server_cert`, `verify_tls12_signature` or `verify_tls13_signature` returns `Ok(...)` without checking, outside `#[cfg(test)]` | §B12 (TLS validation bypass → MITM, CWE-295) |
| `Validation::new(...)` without `set_audience`/`set_issuer`/`set_required_spec_claims`; `validate_exp = false` / `validate_aud = false`; `insecure_disable_signature_validation()` (jsonwebtoken ≤ 10) / any function of `jsonwebtoken::dangerous` (`insecure_decode` ≥ 10.1, `insecure_decode_claims` 12.x) | §B12 (JWT claims unchecked / verification disabled) |
| `SaltString::from_b64(...)` / a `b"..."` literal salt / a salt derived from the username; `Argon2`/`pbkdf2` with visibly low params | §B12 (fixed salt / below-floor KDF params) |
| `SmallRng::` (any constructor) feeding a key/nonce/salt/token/session-id; `seed_from_u64(...)` or another hardcoded/deterministic seed on any RNG used for security-sensitive output | §B12 (`SmallRng` is non-cryptographic by algorithm and stays banned regardless of seeding; a deterministic seed defeats any RNG for this purpose — use OS-backed entropy) |
| `priv_key.decrypt(Pkcs1v15Encrypt, ...)` / low-level `rsa` private-key op on a request-handler path | §B12 (Marvin timing side channel — RUSTSEC-2023-0071, fixed in `rsa` 0.10.0: pin ≥ 0.10.0; `cargo audit` before adding crypto deps) |
| distinct outward errors for padding, MAC or plaintext parsing before ciphertext authentication succeeds | §B24 (unauthenticated-ciphertext oracle — preserve opaque failure; do not confuse it with protocol-permitted validation errors after successful authentication) |
| a `verify`/`verify_signature`/MAC-check returning a constant (`true`, `Ok(())`), or a signer/cipher body that performs no cryptography | §B12 (stubbed crypto — RUSTSEC-2026-0273; fail closed with `Err`/`unimplemented!`), §D1a (the round trip stays green: require rejection controls) |
| `reqwest::get(<untrusted url>)` / `client.get(user_url)`, `.post(user_url)` or any other method, missing **any** of: a destination policy, a check of every redirect hop, a resolver or pin that lets only allowed IPs through, `no_proxy()` or a trusted egress proxy; or a sensitive request body that a 307/308 can resend | §C2 (SSRF — up to 10 redirects bypass a check of the original URL, and `Policy::none()` alone does not protect the first request) |
| an HTTP/WebSocket server bound to `127.0.0.1`/`::1`/`localhost` (dev server, tray-app API, debug endpoint) with state-changing or code-executing routes and no `Host`/`Origin` validation or per-session secret | §C2 (inbound DNS rebinding — a loopback bind is not authentication, RUSTSEC-2026-0279; allowlist `Host`, check `Origin` on state-changing requests and WebSocket upgrades) |
| Manual `impl PartialEq` or `impl Ord` (or a manual/derived mix that disagrees) on a `HashMap`/`HashSet`/`BTreeMap`/`BTreeSet` key, a `Vec::sort*`/`BinaryHeap` element or a `.sort_by` input; a manual `PartialOrd` not written as `Some(self.cmp(other))` on a type that also implements `Ord`; `#[allow(clippy::non_canonical_partial_ord_impl)]`/`#[allow(clippy::derive_ord_xor_partial_ord)]`; `#[derive(PartialOrd, Ord)]` over a field type with a manual impl | §B16 (Eq/Hash contract; an inconsistent `Ord` has an unspecified outcome in every consumer, and since Rust 1.98.0 it changes `<` on an upgrade — property test) |
| `HashMap`/`HashSet` with `FxHashMap`/`rustc_hash`/`fnv`, a fixed-seed `ahash`/`foldhash`/`hashbrown` `BuildHasher`, or the default `ahash::RandomState::default()`/`foldhash` `RandomState`, where keys come from request bodies/headers/parsed external data | §B16 (HashDoS — unseeded or fixed-seed hashers never; `ahash`'s random default is documented as DoS-resistant and is acceptable; `foldhash`'s only for a non-interactive, single-shot pass; see the Substitution catalog in `data-text-iter-cost.md`) |
| `tokio::select! { ... }` with an unrecoverable or duplicated side effect in an arm's polled future (before `=>`; the handler runs only for the winner); an atomic effect (`fetch_add`) is **not** exempt | §B23 (the test is drop-and-recreate: idempotent, rolled back or observable). Re-polling a completed arm, or all arms disabled without `else`, panics: §B15e |
| **any** spawn API inside a function with an active `tracing::Span` — `tokio::spawn`, `tokio::task::spawn_local`, `LocalSet::spawn_local`, `tokio::task::spawn_blocking`, `Handle::spawn`/`Runtime::spawn` and their `spawn_blocking` forms, builders | §C9 (span leakage — a future needs `.in_current_span()` **or** `.instrument(parent_span)`, either is correct; a blocking closure needs a captured span that it re-enters) |
| `mem::transmute`, `ptr::read`, `slice::from_raw_parts` | §B5 (UB-prone unsafe; never `transmute` between a pointer and an integer; validate bytes → `Result` before minting the typed value, never mint-then-check) |
| `from_utf8_unchecked`/`get_unchecked`/`set_len` relying on a type's invariant, in a type that also exposes safe `&mut` access to the representation (`as_mut_bytes`, `impl DerefMut`/`AsMut`/`IndexMut`, a `pub` field) or a derived `Deserialize` without `#[serde(try_from = ...)]` | §B5 (the invariant must survive the whole safe API — RUSTSEC-2026-0294; remove the accessor, check it, or make it an `unsafe fn`) |
| `&t as *const _ as *const u8` + `from_raw_parts(_, size_of)`, or `transmute` on a struct, or `bytes_of` with a hand-written `unsafe impl NoUninit`/`Pod`, then hashed, compared or written to a socket/file/log | §B5 (padding-byte info-leak — reading uninit padding is UB *and* leaks stale memory; derive `NoUninit`/`IntoBytes` and let it reject padding, or serialize field-by-field) |
| a hand-written type with a `*const T` / `*mut T` / `NonNull<T>` field, or a by-hand `PhantomData<...>` | §B18a (variance / `PhantomData` soundness — covariance where invariance is needed → UAF), §B18 |
| a struct/shutdown path that explicitly `.join()`s or `.await`s a `JoinHandle` without first dropping/closing the paired `mpsc::Sender` | §B4 (drop-order shutdown deadlock — close/drop the `Sender` before the join) |
| a self-owning recursive type (`Box<Self>` linked list, deep `Box<Node>` tree) on the auto-derived `Drop` | §B4 / §B7 (recursive `Drop` overflows the stack on deep input — write an iterative `Drop`) |
| `pub enum` / `pub struct` (especially an error enum) in a published library without `#[non_exhaustive]`; positional field changes even with the attribute | §C1a (growth breaks exhaustive consumers, unless a private field already prevents them; the attribute does not protect shifted positional indices) |
| `Box::new([0u8; N])` where `N` is large | §B7 (stack overflow before placement) |
| `Vec::with_capacity(n)` / `vec![_; n]` / `reserve(n)` / `String::with_capacity(n)` where `n` is from untrusted input | §B7 (attacker-controlled allocation size) |
| `GzDecoder`/`DeflateDecoder`/`ZlibDecoder`/`ZipArchive` + `read_to_end`/`extract` with no cap on the *decoded* output (compressed cap is not enough) | §B7 (decompression bomb — `.take(MAX+1)` on the decoder) |
| archive extraction that joins entry names onto a destination without rejecting `..`/absolute/rooted paths, link entries, and special files, or without checking the destination for existing symlinks | §C2 (zip-slip/tar-slip — entry names are attacker-authored paths, CWE-22; a link already in the destination redirects an ordinary entry) |
| archive extraction with no *aggregate* cap on extracted bytes, entry count, or nesting depth | §B7 (per-entry limits don't bound the whole archive) |
| `serde_json::from_value(...)` on a `Value` not produced by serde_json's text parser (built in code, `unbounded_depth`, another format); `serde_yaml::from_*` on an untrusted body; `serde_json` below 1.0.157 in `Cargo.lock` | §B7 (no depth check → uncatchable stack overflow; `serde_json`'s own text parser does not overflow from 1.0.157 on, with the default recursion limit, though skipped fields may have any depth; verify the serde_yaml version) |
| `count * std::mem::size_of::<_>()` / `w * h * bpp` used to clamp then allocate, without `checked_mul` | §B7 / §B26 (release wrap passes the size clamp, original count OOMs — CWE-190→789) |
| `#[derive(Deserialize)]` struct taking an untrusted request body (auth/financial/PATCH) without `deny_unknown_fields`; `#[serde(flatten)]` on a hot/untrusted deserialization path | §B20 (unknown-field smuggling; path-dependent buffering cost and format-support loss — §E2). Known non-flattened fields can deserialize directly; inspect buffered entries and `Value`/map duplicate-key collapse separately. |
| `extern "C" fn` body, `#[no_mangle]`, `Box::into_raw`/`Box::from_raw`, `Vec::from_raw_parts` | §B25 (FFI ABI and ownership), §B5 (UB-prone unsafe) |
| `#[no_mangle]`/`#[unsafe(no_mangle)]` + `pub extern "C" fn` whose parameter is `&T`/`&mut T`/`&str`/`bool`/`char`/an `enum` of any representation, including `#[repr(int)]` (not `*const/*mut` + primitives) | §B25 (exported entry point trusts the type system — C can pass NULL/non-UTF-8/bad-discriminant → UB in safe Rust; validate the raw bits before minting), §B5 |
| a safe `pub extern "C" fn` whose body dereferences a raw-pointer argument, or calls `Box::from_raw`/`slice::from_raw_parts`/`ptr::read` on it — even after an `is_null()` early return; `#[allow(clippy::not_unsafe_ptr_arg_deref)]` on an export | §B25 (must be `pub unsafe extern "C" fn` with `# Safety`: a null check proves neither liveness nor provenance — RUSTSEC-2026-0302; an `Option<Box<T>>` destructor parameter stays safe), §B5 |
| `slice::from_raw_parts(ptr as *const T, len)` / a copy of `len` elements, where `len` came from the foreign side (an out-parameter, `ulValueLen`, a struct field) and `T` is wider than `u8` | §B25 (bytes taken for elements read `size_of::<T>()`× too far, RUSTSEC-2026-0286; take the unit from the C API per call, divide only a byte length and check the remainder, bound by the buffer allocated), §B5 |
| `unsafe extern` block containing a `safe fn` item | §B25 (every caller becomes "safe" Rust: right only for a function valid for ALL inputs, by its documented contract; otherwise `unsafe fn` + a validating wrapper) |
| `union` keyword / `bindgen`-generated union / a field read like `unsafe { u.field }`, with no preceding tag `match`, or on a union that is not `#[repr(C)]` | §B5 (initialized storage plus a validity proof for that field: for a tagged C union the missing `match` *is* the finding; type-punning needs a stated bit-validity argument) |
| `Box::into_raw(...)` cast to `*mut c_void` / `*mut Ctx` passed as `user_data` to a C registration fn; a trampoline that does `Box::from_raw(p)` | §B25 (callback-context UAF / double-drop — borrow in the trampoline, unregister→drain→free at teardown), §B18 |
| an FFI handle behind `Arc<Mutex<_>>` / `unsafe impl Send` used across threads without proving the library's synchronization and allowed-thread requirements, including destruction | §B25a (per-handle locking can miss globals; any lock can still violate thread affinity), §B18 |
| `Error::last_os_error()` / raw `errno` read *after* an intervening logging / allocation / second FFI call | §B25a (`errno` is a per-thread global clobbered by the next call — capture it immediately) |
| `unsafe { std::env::set_var(...) }` / `unsafe { std::env::remove_var(...) }` anywhere except the top of `main` before any thread or async runtime exists | §B25a + §B5 (process-global race, except on Windows; `cargo fix --edition`'s comment is a prompt to audit, not an audit) |
| `std::process::exit(...)` / `process::abort()` below a live RAII guard, or a panic under `panic = "abort"` — any non-unwinding termination path | §B4 (Drop skipped — `process::exit` is only the most familiar; abort and a `panic = "abort"` panic are full destructor-skipping termination paths too) |
| `Arc::strong_count(...)` / `Rc::strong_count(...)` used in a conditional | §B13 (count TOCTOU — use `into_inner`/`try_unwrap`) |
| `flag.store(_, Ordering::Relaxed)` after a payload write, paired with a `flag.load(Ordering::Relaxed)` then a read of that payload | §B13 (`Relaxed`-publish data race — needs `Release`/`Acquire`) |
| `assert_eq!(...)` / `assert_ne!(...)` with an `f32`/`f64` operand | §D1 (float exact-equality) |
| `assert!(t.elapsed() < Duration::…)` — any wall-clock threshold asserted inside a `#[test]` | §D1 (tight → flakes on a loaded runner; loose → vacuous; and `cargo test` is the debug profile, not what ships — §D3. Gate performance on a deterministic counter, §E6) |
| `notify.notified()` with more than one concurrent waiter, or `notify_waiters()` registration timing | §B15e (lost wakeup — arm with `enable()` before check; a single-consumer `notified().await` in a loop is the documented safe case and does not need this) |
| `#[derive(Debug)]` on a struct with a `password`/`secret`/`token`/`key`/`seed` field | §B12 (Debug-leak of secrets) |
| `#[instrument]` / `#[tracing::instrument]` recording secret arguments, explicit `fields(...)`, or `ret`/`err` outputs, also under `skip_all` | §C9 + §B12 (skipping arguments does not cover fields or return/error events; redact the `Debug`/`Display` actually used, or omit it) |
| `{:?}`/`debug!`/`trace!` of a whole `HeaderMap`, `req.headers()`/`response.headers()`, or a request builder; enabling a third-party client's debug/trace logging in production | §B12 (credential-bearing headers reach logs — RUSTSEC-2026-0275; mark values `HeaderValue::set_sensitive(true)`, log an allowlist of header names, confirm what the client records) |
| `impl Drop` whose body can `panic!`/`.unwrap()`/`.expect()` | §B4 (a panic escaping cleanup during an outer unwind can abort; an inner catch is possible, but payload disposal, hooks and reporting still need review) |
| `tokio::time::interval(...)` | §B15e (first tick is immediate; pick `MissedTickBehavior`) |
| `oneshot::channel()` whose result is discarded without a comment that the receiver may no longer want it, or `.unwrap()`-ed | §B8 (drop cascade / `RecvError` panic — only the *unstated* discard is a finding) |
| `as` cast narrowing an integer (`x as u32`, `len() as u32`) or `f as iN`/`uN` | §B26 (lossy numeric) |
| `SystemTime::now()` / `Utc::now()` used to measure a duration; `.elapsed().unwrap()`; `Instant::now()`/`SystemTime::now()` in code targeting `wasm32-unknown-unknown` | §B27 (wall-clock vs monotonic; wasm: both `now()`s panic — use `web_time`) |
| `Duration::from_secs_f64(`/`from_secs_f32(` or `.mul_f64(`/`.div_f64(`/`.mul_f32(`/`.div_f32(` on a float from JSON/env/CLI/config or untrusted arithmetic | §B27 (panics on negative, NaN/infinite or overflowing input — "cannot convert float seconds to Duration"; use `try_from_secs_f64`/`try_from_secs_f32` (stable 1.66) and handle the `Err`) |
| `&s[a..b]` string slice with computed indices; `s.len()` used as a char count | §B28 (UTF-8 boundaries) |
| `Box::leak(...)` | §A2 (use `OnceLock`/`LazyLock`) |
| `mem::forget(...)` / `ManuallyDrop` without manual drop | §B4 (RAII disabled) |
| `if let … {} else {}` whose scrutinee holds a lock/RAII guard; a custom-`Drop` value in tail position; a `match` arm guard `if let … = m.lock()…` | §B4a (edition-2024 temporary-scope shift; an `if let` guard's temporaries live for the whole arm body) |
| any no-cap channel constructor — `tokio::sync::mpsc::unbounded_channel()` / `flume::unbounded()` / `async_channel::unbounded()` / `crossbeam_channel::unbounded()` / `futures::channel::mpsc::unbounded()` / `std::sync::mpsc::channel()` — with no comment proving a finite total or a finite backlog envelope | §B14 (no cap means no backpressure, however politely the producer is coded) |
| `FuturesUnordered` pushed unbounded or polled while empty in `select!`; a `JoinSet` **constructed or grown by any operation that adds tasks** (`.spawn()`, `.spawn_on()`, `.spawn_local()`, `.spawn_blocking()`, `Extend`/`FromIterator`: `xs.collect::<JoinSet<_>>()`) with **no hard concurrency cap** (insert only while `len() < N`). A separate drain (`.join_next()`, `.poll_join_next()`, `join_all`) is not a cap; `while set.len() >= N { … set.join_next().await … }` before **each** insertion is (handle its result), as is §B14's proved finite envelope | §B14 (busy loop / unbounded growth) |
| `loop { let (stream,_) = listener.accept().await?; tokio::spawn(...) }` with no `Semaphore` cap; `accept()` behind `?` or a bare `warn!; continue` | §B14 (unbounded admission — cap with `Arc<Semaphore>` + `acquire_owned` before spawn, permit moved in; classify accept errors: fatal vs transient-with-backoff, never hot-loop on `EMFILE`) |
| `map.insert(key, v)` on a `HashMap`/`DashMap`/`BTreeMap` where `key` derives from request path/header/IP and there is no eviction/TTL/cap | §B14 (insert-only unbounded cache/registry — `lru` (≥ 0.18.2)/`moka` or a stated cardinality bound) |
| a hand-rolled parser/encoder for CSV, URL, JSON, base64, XML, or a query string via `.split(',')` / `.split('&')` / `format!` string-building, where the input can plausibly be quoted/escaped/non-ASCII | §C12 (reinventing a solved problem — the catalog names the specific input the hand-rolled shape gets wrong) |
| untrusted content reaching HTML through: a regex/tag blocklist (`SCRIPT_RE.replace_all(input, "")`); hand-written escaping (`input.replace('<', "&lt;")`); a template engine with escaping off (`tera.render("email.txt", ctx)` — only `.html`/`.htm`/`.xml` autoescape; an askama `page.md`; an `autoescape_on` override); or a Markdown-to-HTML renderer (`pulldown_cmark::html::push_html`) missing **either** of two defenses: **(1)** raw HTML — drop **both** `pulldown_cmark::Event::Html` and `Event::InlineHtml`, **or** sanitize the output (`ammonia`): either one alone satisfies this obligation; **(2)** a URL-scheme allowlist on links and images, always (a sanitizer's `url_schemes` can cover it) | §C12 (🔴 — HTML sanitization, Markdown rendering, HTML escaping; correct autoescape still secures only **text** and **quoted innocuous attributes**: quote every attribute, keep untrusted data out of script/style/event handlers, allowlist URL schemes) |
| a second `lock.read()` on a `std::sync::RwLock` / `tokio::sync::RwLock` reachable while a first read guard is still live (through a helper/trait/callback) | §B17 (reentrant read deadlocks under a waiting writer — std's policy is unspecified, tokio's is write-preferring; drop the guard before re-reading or pass the data down) |
| `watch::channel(...)` / `Receiver::borrow()` | §B15e (initial-value semantics) |
| `Vec::remove(0)` / `insert(0, _)` / `contains` in a loop | §C4 (O(n²)) |
| `{:?}` on `&[u8]`/`Vec<u8>` | §C4 (decimal not hex) |
| `sort_unstable*` where equal-element order matters | §B16 |
| `a + b` / `a * b` / `.sum()` on integers from input or accumulating, without `checked_*`/`saturating_*` | §B26 (overflow: debug-panic vs release-wrap) |
| `x << n` / `x >> n` where `n` is a run-time count from input/config or an unchecked computation, with no checked/wrapping policy | §B26 (a count ≥ the bit width **or negative**: debug panics, release masks to `count & (BITS - 1)`, so `x << -1_i32` on a 32-bit type is `x << 31` — test `== BITS`, `> BITS` and a negative count) |
| `a / b` / `a % b` without a `b != 0` guard, or without rejecting the signed `iN::MIN / -1` / `iN::MIN % -1` pair | §B26 (both panic in both profiles, even with `overflow-checks` off) |
| `slice[i]` / `&s[a..b]` / `split_at(i)` with an index from untrusted input | §B26 (index OOB) / §B28 (string boundary) |
| a single `.read(&mut buf)` / `.write(data)` treated as complete | §C4 (partial transfer) |
| `base.join(untrusted)`; `.components().collect::<PathBuf>()` over unchecked components | §C2 (absolute segment discards base; on Windows so does a later component such as `C:`) |
| `canonicalize(...)` then `File::open(...)` / `fs::read(...)` on a path under an attacker-mutable directory | §C2 (TOCTOU between check and use — CWE-367; race-free only via `openat`+`O_NOFOLLOW` / `cap-std`) |
| `fs::symlink_metadata(...)`/`File::open(...)`/`OpenOptions::open` (or an `O_NOFOLLOW` open) on a raw joined path string that may end in a separator | §C2 (a trailing `/` makes `lstat` and `O_NOFOLLOW` follow the final symlink — check and open a path rebuilt from `components()`, never the raw string) |
| `cap-std` or `cap-primitives` resolved below 3.4.6, or 4.0.0–4.0.2, in `Cargo.lock` | §C2 (trailing-separator confinement escape, GHSA-hp8f-xmx4-4qrg / RUSTSEC-2026-0482; check `cargo tree -i cap-primitives`) |
| `std::thread::scope(\|s\| { s.spawn(...) ... })` whose children wait for something the *parent* releases only after the `scope(...)` call | §B9 (scope auto-joins on closing brace → deadlocks; a child panic re-panics the parent when `thread::scope` returns after that auto-join, not in any `Drop` impl) |
| `fancy_regex::Regex::new(...)` / `onig::Regex::new(...)` / `pcre2::...` on untrusted input or an attacker-controlled pattern | §B16 (ReDoS — stay on `regex`, or cap the size and use an engine step limit or a killable subprocess; a timeout only stops waiting) |
| `regex::Regex::find_iter`/`captures_iter`/`replace_all` (the **linear** engine) over untrusted, unbounded input with no cap on matches; or `Regex::new`/`RegexBuilder::new` on an untrusted pattern without `size_limit` and a length cap | §B16 (iteration is `O(m·n²)` in the worst case, not `O(m·n)`: cap the matches; an untrusted pattern needs `size_limit` on any engine) |
| `Command::new("sh"/"bash"/"cmd")` with `arg("-c"/"/C")` + interpolated input; untrusted `.arg()`/`.args()` to a Windows batch file or nonstandard parser; user data in option position | §C2 (shell, parser or argument injection — separate argv is no guarantee for every Windows child; `--` helps only if the target supports it) |
| `format!`/`write!` of an untrusted value into a protocol command line (`"RETR {}\r\n"`, `"MAIL FROM:<{}>\r\n"`, a Redis inline command, raw HTTP header text) with no CR/LF/NUL check | §C2 (CRLF injection — RUSTSEC-2026-0271; reject CR, LF and NUL per argument, test with `"x\r\nNOOP"`) |
| `sqlx::query(&format!(...))` / `query_as(&format!(...))` / `diesel::sql_query(format!(...))` / `sqlx::AssertSqlSafe(format!(...))` / `AssertSqlSafe(<input-derived string>)` / `QueryBuilder::push(<untrusted>)` — untrusted input in the SQL string or pushed as a raw unbound fragment | §C2 (SQL injection — bind parameters via `.bind`/`query!`/`push_bind`, don't format or `push()` raw) |
| a `SELECT` whose result guards a later `UPDATE`/`INSERT` on the same row, in or out of a transaction | §B13 (lost update — one statement with the predicate + `rows_affected()==1`; `SELECT … FOR UPDATE` in a `pool.begin()` tx through the `Transaction` handle; or a `version` column; `READ COMMITTED` does not close it) |
| `query("BEGIN")` / `query("COMMIT")` (or `START TRANSACTION`) executed against a `Pool` | §B4 + §B13 (statements may land on different pooled connections — the "transaction" spans nothing and PostgreSQL answers the orphan `COMMIT` with only a warning; use `begin()` and the `Transaction` handle) |
| `x().await;` then an independent `y().await;` (no data dependency) | §E1 (serial latency — `tokio::join!`/`try_join!`) |
| `.collect::<Vec<_>>()` immediately followed by a single iteration | §E2 (needless materialization — stay lazy) |
| `Regex::new(...)` (or parser/schema/template build) inside a frequently-called fn | §E5 (recompiled every call — hoist to `LazyLock`/`OnceLock`) |
| `format!` / `String::push` / `Vec::push` in a loop without `with_capacity` | §E2 (allocate-in-a-loop — pre-size or `write!` in place) |
| CPU-bound loop (hash / compress / parse a large blob) inside an `async fn` | §E1 + §B11 (stalls the runtime worker — `spawn_blocking` / `rayon`) |
| `Arc<Mutex<T>>` whose `T` is read-mostly / swapped wholesale / never mutably shared | §E4 (review contention and alternatives), §A2, §B2 — removing the lock must preserve `T`'s thread-safety bounds and any required coordination |
| `assert_eq!(SOME_CONST, <same literal>)` / `assert!(true)` / a test that sets a field then asserts the getter | §D1 (vacuous test — assert a postcondition or an external contract, not a tautology) |
| `.zip(`, `.dedup()`, `.chunks(n)`/`.windows(n)`/`.step_by(n)` with `n` from input (literal sizes are fine), `.collect::<HashMap<_,_>>()` on possibly-duplicate keys | §B29 (truncation / adjacent-only dedup / zero-size panic / dup-key overwrite) |
| a comment / doc / identifier naming an external standard (`// RFC 9110`, `per the spec`, `Socks5`, `Bencode`, a `mod <protocol-name>`) | §F1 (the name is a conformance *claim* — verify against the reference, not against the code's own tests) |
| `match` over a protocol state/opcode/message-type enum with a `_ => ` arm, or with fewer arms than the referenced spec defines | §F1 (incomplete state machine — the wildcard silently absorbs spec-mandated states) |
| a `match` with a wildcard arm (`_ => Ok(())`, `_ => unreachable!()`, `_ => panic!()`, or a bare ignore) over an enum the CRATE ITSELF defines (a protocol state machine is the §F1 row above) | §B6 (hides a future variant at compile time — write explicit arms) |
| a `match` over an external/`#[non_exhaustive]` enum (e.g. `std::io::ErrorKind`) whose fallback arm silently ignores (`_ => {}`/`_ => Ok(())`) | §B6 (`#[non_exhaustive]`: the arm is mandatory, make it logged/typed; an exhaustive foreign enum: the `_` arm itself is the finding — list the variants, unless a comment says future variants belong in it) |
| a connection/stream handler whose `Err`/early-`?` path skips the cleanup of the `Ok` path (an unbalanced counter or registration, a missing guard) — a stream merely closed by RAII is not this defect unless half-close matters | §F3 (resource lifecycle on the error path) |
| `.read(...)` / `read_exact` / `next()` on a remote-peer stream with no *absolute* whole-frame/whole-handshake deadline and no minimum rate capped by a size or duration | §F3 (the peer can hold the task forever; not a fix: `timeout(dur, read_exact(..))` per read, a resettable idle timer alone, a bare rate floor. A fired deadline is terminal: a cancelled `read_exact` leaves the stream misaligned, §B3) |
| an `encode`/`serialize`/`to_*` fn and its `decode`/`parse`/`from_*` inverse in the same crate, with no test calling both in one assertion | §F4 (round-trip obligation untested) |
| `bincode`/`postcard`/`rkyv`/default-derived-`borsh` (de)serialization of a type written to disk/DB/wire, in a diff that inserts, reorders **or removes** its enum variants or struct fields, or changes the serializer's major version, configuration or format features, **unless** (1) a golden-bytes decode **corpus** from the prior release covers every reachable struct field and enum variant, decoding it under the exact new layout would expose a changed meaning, and the new version's code still decodes all of it to the original values (or rejects that version by a stated policy), **and** (2) when several layouts are deployed, a version marker that no old record can start with, or external metadata, selects a per-version decoder with a stated migrate/reject policy | §F1 (own-previous-release conformance — §F4's round trip stays green while stored bytes silently change meaning; `borsh`'s explicit discriminants (`#[borsh(use_discriminant = true)]`/`= N`) stabilize the variant **tag** only) |
| a test module whose only inputs are handcrafted literals mirroring the implementation's branches; an in-memory `impl` of an I/O trait used as the *only* test transport | §D1a (oracle written from the code; stub erases fragmentation/partial-read/reorder realities) |
| test data sizes ≪ documented/realistic scale (`vec![..; 10]` where prod is millions), single-task tests of code documented as concurrent | §D3 (scale/concurrency divergence) |
| feature-dependent or runtime-dispatched SIMD/crypto code shipped with only default/scalar behavioral tests, or only `cargo hack --feature-powerset check` | §D3 (backend divergence — execute supported production paths on capable runners and establish which backend ran), §B5/§B12 |
| a CI step running Cargo/Miri with secret environment variables whose outputs enter a cache readable by less-trusted PRs (`target/` via `actions/cache`/`rust-cache`) | §D3 + §A1 (cached-secret exposure — check secret scope, cached paths, tool build and readers; a cache alone is not the finding) |
| a new entry in any `Cargo.toml` dependency table — `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, `[target.'cfg(...)'.dependencies]`, `[workspace.dependencies]` — registry, path or renamed (`package = "..."`) | §A1 (review source, version and policy of every one and list it; verify it at that source, not by name on crates.io; the 🔴 *finding* is only a dependency unverified at its source, whoever named it; when to stop: Blocking protocol) |
| `[patch.crates-io]` / `[patch.*]` table, or a `git = "…"` dependency with only `branch = "…"` (or no `rev`/`branch` at all) | §A1 (review the actual source; git needs a full `rev` and an approved repo, a path needs a review of its mutable tree; keep the removal condition) |
| `build.rs` containing `Command::new("curl"/"git"/"wget")`, `reqwest`/`ureq`/`hyper`, or any network call | §A1 (network at build time = unpinned bytes outside the lockfile — vendor or fetch in a separate CI step with a hardcoded SHA-256 + offline fallback) |
| `build.rs` with incomplete `rerun-if-changed` input paths, or externally supplied environment values read through `std::env::var`/`var_os` without matching `rerun-if-env-changed` tracking | §C7 (stale generated output — compare declared file/directory and environment inputs against actual reads; `env!`/`option_env!` are tracked automatically, and script recompilation can also trigger a rerun) |
| `fs::set_permissions(…)` / `Permissions::from_mode(…)` after `File::create` / `fs::write` / `create_dir` on the same path | §C2 (permissions after creation — a window with the default mode plus a symlink-following chmod, CVE-2026-35353; set the mode in the creating call) |
| `.to_str().unwrap()` / `.to_string_lossy()` / `.into_string()` on a `Path` or `OsString`, `std::env::args()` in a tool that takes file names, `String::from_utf8_lossy` on data that is written back | §B28 (OS byte data forced through `String` — panic, corruption or silent skip; CVE-2026-35346, CVE-2026-35348) |
| `path == Path::new("/")`, `arg == "."` or `src == dst` guarding a destructive or privileged operation | §C2 (identity decided by path string — compare `(dev, ino)` or use `same-file`; CVE-2026-35349) |
| `.ok();` as a statement on a side-effecting call, or a loop that returns only the `Result` of its last item | §C2 (discarded failure / batch status — CVE-2026-35339) |
| `println!` / `print!` as the primary output of a CLI or filter | §C2 (panics on a closed pipe, exit 101 — locked `writeln!` and `ErrorKind::BrokenPipe`) |
| `chroot(…)` followed by a user, group or host name lookup before privileges are dropped | §C2 (NSS loads libraries from the new root — CVE-2026-35368) |
| `.unwrap()` / `.expect(…)` on a size or limit check of a loaded config, rules or feature file | §C2 (generated artifacts are untrusted input — Cloudflare 2025-11-18; keep last-known-good) |
| `select!` with a `&mut fut` or pinned branch next to an arm whose handler contains `.await`, or followed by an `.await` while that future is still alive; `.await` inside the body of a `FuturesUnordered` / `buffered` drain loop | §B23 (futurelock — Oxide RFD 609) |
| `let _ = self.poll_flush(cx)` or an ignored `poll_write` result; a `poll_shutdown` that does not flush its own buffer; a `tokio::io::BufWriter` dropped without `flush().await` | §B15b (lost `Pending` / discarded buffer — hyper#4018) |
| `par_iter()` / `rayon::join` / `pool.install(…)` inside an `async fn` | §B11 (blocks the tokio worker — `rayon::spawn` + `oneshot`) |
| `tokio::process::Command` awaited under `timeout` / `select!` without `kill_on_drop(true)` | §B11 (the child outlives the cancelled future) |
| `try_join!` / `try_join_all` over branches that have side effects | §B3 (an `Err` cancels the sibling branches mid-flight; `try_join_all` on a large set may see it late) |
| `let _ = sem.acquire()` / `let _ = lock.lock().await` / `let _ = span.enter()` / `let _ = tempdir()` | §B4 (`_` drops the guard at the end of the statement) |
| `while let … = rx.lock().unwrap().recv()` / `match m.lock().unwrap().get(…)` — a guard created in a scrutinee | §B9 (the guard lives for the whole body — serialized workers, self-deadlock; `significant_drop_in_scrutinee` is nursery) |
| `File::from_raw_fd(x.as_raw_fd())` / `OwnedFd::from_raw_fd` on a descriptor owned elsewhere | §B25 (I/O safety — double close or use of a reused descriptor, RUSTSEC-2026-0386) |
| `s.as_ptr()` passed where C expects a string, `CString::new(…).unwrap().as_ptr()`, `CStr::from_ptr` on a fixed-size buffer | §B25 (NUL-termination contract — RUSTSEC-2024-0377) |
| `&mut (*p).field as *mut _` on uninitialized, packed or aliased storage | §B5 (reference-then-cast is UB there — use `&raw mut`) |
| a `union` field matched in the same pattern as its tag | §B5 (subpattern order is not guaranteed — rust-lang/rust#158387; match the tag first) |
| `debug_assert!(…)` whose argument inserts, sends, registers or otherwise mutates | §B26 (the side effect disappears in release — Bun HMR regression) |
| `bytemuck::cast_slice` / `bytemuck::from_bytes` on bytes of external length or alignment | §B5 (panics on mismatch — `try_cast_slice`) |
| `kani::assume` / `admit()` / `#[verifier::external_body]` / `#[kani::stub]` added in the same change as the proof it unblocks | §D1a (verification cheat — review as a spec change, run a vacuity control) |
| `mem::take` / `drain` of a locked intrusive collection whose items are processed after unlock while an `unsafe` removal exists elsewhere | §B5 (CVE-2025-68260 — pop one item at a time under the lock) |
| `tokio-tar` or `astral-tokio-tar` in `Cargo.lock`; an archive validated with one reader and extracted with another; `ZipStreamReader::new` without `enforce_header_consistency(true)` | §C2 (RUSTSEC-2025-0111, RUSTSEC-2026-0440; `zip` ≥ 9.0.5 **plus** the opt-in check, GHSA-m665-v7pm-7grj) |
| any own `impl Borrow<…> for` a key type, with derived or hand-written `Eq`/`Hash`/`Ord`, above all one that returns a single field of a composite key | §B16 (the borrowed form must compare and hash like the owned key, or lookups silently miss; `AsRef` if only the text is needed) |
| `cfg!(target_…)` / `#[cfg(target_…)]` / `std::env::consts` in `build.rs` deciding what is generated or linked | §C7 (describes the host — use `CARGO_CFG_TARGET_*`) |
| a guard from `span.enter()` / `.entered()` alive across an `.await` | §C9 (other tasks run inside this span — `.instrument(span)`) |
| a `JoinSet` that can go out of scope early (`?`, `return`, a losing `select!` arm) before it is drained | §B21 (drop aborts its async tasks; a running `spawn_blocking` closure continues. Required work is drained with `join_next()` — `detach_all()` does not wait) |
| an `extern "C"` import of a C++ function that may throw; a wrapper returning `&str`/`&[T]` from a C-owned pointer under `&self`, or under `&mut self` when the handle is `Clone` or shared | §B25 (foreign unwind through `"C"` is UB; a later call, also through another handle, may free the buffer — return an owned copy) |
| `tokio` resolved to 1.54.0 in `Cargo.lock` | §A1 yanked-crate handling (yanked — RUSTSEC-2026-0384, use-after-free in `Interval`; ≥ 1.54.1) |

When two or more triggers fire in one request, treat it as a high-risk task and explicitly enumerate which categories I'm guarding against in my response.

---

# Category map — which module holds each §

The category bodies live in sibling modules of this skill. When a trigger above fires, open the module named here. Tier (🔴/🟡/🟢; A–F) is a property of each category, preserved in its body.

| Category | Module |
|---|---|
| §B2, §B3, §B3a, §B23 | `async-locks-cancel.md` |
| §B8, §B11, §B21, §B22, §C9, §E1 | `async-tasks-blocking.md` |
| §B15 (a–e), §C3 | `async-machinery.md` |
| §A2, §B9, §B10, §B17, §E4 | `concurrency-locks-state.md` |
| §B13, §B19 | `concurrency-races.md` |
| §B14, §C8 | `concurrency-channels.md` |
| §B6, §B16, §B20 | `data-contracts.md` |
| §B26, §B27 | `data-numeric-time.md` |
| §B28, §B29, §C4, §E2, §E3 | `data-text-iter-cost.md` |
| §B12, §B24 | `security-crypto.md` |
| §C2 | `security-boundary.md` |
| §B5 | `unsafe-core.md` |
| §B7, §B18 (a), §B25a | `unsafe-sync-memory.md` |
| §B25 | `unsafe-ffi-abi.md` |
| §B4 (a) | `drop-and-raii.md` |
| §A1 | `deps-supply-chain.md` |
| §C6, §C7, §C10 | `deps-cargo-macros.md` |
| §C5, §C11, §C12 (a), §E5 | `deps-ergonomics.md` |
| §A3, §B1 (a, b), §C1 (a) | `lifetimes-and-api.md` |
| §D1 (a) | `testing-oracles.md` |
| §D2, §D3, §D4, §D5, §E6 | `testing-harness.md` |
| §F1, §F2, §F3, §F4 | `semantics-and-conformance.md` |

**Cross-reference note:** a few categories point to a twin in another module (e.g. §B22 async-Drop → §B4 sync Drop; §E4 contention → §A2/§B2/§B13/§B16). These are navigational only — open the named module via this map when you need the twin.

**Sphere files:** each large theme is a *group* of small sphere files (`async-*`, `concurrency-*`, `data-*`, `security-*`, `unsafe-*`, `deps-*`, `testing-*`), a few categories each — the "module" in the table above is one such file; open only the file named for the category you need.

# Version pins (deliberately current, verify against your MSRV)

This spec targets **Rust edition 2024, MSRV ≥ 1.85**. (Edition 2024 was stabilized in **Rust 1.85**, February 2025 — a crate declaring `edition = "2024"` will not build on an older toolchain, so 1.85 is the floor; the strict-provenance API pinned to 1.84 below is subsumed by it.) Several rules above depend on stability dates and library versions; if your project pins an older toolchain or older library, re-verify before applying these rules verbatim:

- `Box::<[T]>::new_uninit_slice(N)` — stable since **Rust 1.82** (October 2024). Required for the §B7 uninit-buffer pattern without `unsafe`-around-`mem::MaybeUninit`.
- `Vec::into_raw_parts` — **stable since Rust 1.93**. For MSRV < 1.93, use the `ManuallyDrop<Vec<T>>` + manual `(ptr, len, cap)` decomposition (available since Rust 1.20, when `ManuallyDrop` stabilized). The spec's MSRV floor is 1.85, so by default the manual form is what you write; bump the MSRV explicitly if you want the convenience.
- `unexpected_cfgs` lint — automatic since **Rust 1.80** (July 2024) per §C7. Older toolchains require the manual `[lints.rust] unexpected_cfgs = ...` configuration.
- **rustc lints as 🟢 backstops (the compiler now covers gaps this spec guards by hand).** `dangerous_implicit_autorefs` (warn 1.88 → deny 1.89), `invalid_null_arguments` (1.88), `dangling_pointers_from_locals` + `integer_to_ptr_transmutes` (warn 1.91), `deref_nullptr` (warn → **deny** 1.93) + `function_casts_as_integer` (warn 1.93) — §B5; `mismatched_lifetime_syntaxes` (warn 1.89) — §B1's hidden return-lifetime shape; `c_void_returns` (warn 1.98; `extern fn` returning `c_void` instead of `()`) — §B25; `let_underscore_drop_guard` (deny 1.101; `let _ =` on a `DropGuard`) — §B4; `invalid_runtime_symbol_definitions` (deny) / `suspicious_runtime_symbol_definitions` (warn), both 1.98 for `memcpy`-family symbols and 1.99 for `malloc`/`free`/`open`/`read`/`write`/`close`/`exit` (they check the *signature*; a correctly typed override stays silent) — they carry part of `unsafe-ffi-abi.md`'s `#[no_mangle]` bullet. Verify per toolchain like any pin.
- **clippy 1.93–1.100 additions mapped to categories (🟢; all warn-by-default or covered by `-W clippy::pedantic`).** 1.94: `ptr_offset_by_literal`, `same_length_and_capacity` (pedantic). 1.95: `manual_checked_ops` (complexity, §B26), `duration_suboptimal_units` (pedantic), `disallowed_fields` (style). 1.96: `manual_noop_waker` (complexity, §B15b), `manual_pop_if` (complexity). 1.97: `assert_is_empty`, `manual_assert_eq` (pedantic), `useless_borrows_in_formatting` (perf); moved to `pedantic`: `overly_complex_bool_expr` (from `correctness`), `nonminimal_bool` (from `complexity`). 1.98: `for_unbounded_range` (suspicious, §B26/§B14), `with_capacity_zero` (pedantic), `unused_async_trait_impl` (pedantic, §B15a), `unnecessary_unwrap_unchecked` (complexity, §B5), `by_ref_peekable_peek` (suspicious). 1.99: `block_scrutinee` (suspicious, edition ≤ 2021, §B4a). **No group change** for `await_holding_lock`, `unwrap_used`, `arithmetic_side_effects`, `cast_possible_truncation`, and **no lint covers unbounded channels** (§B14).
- Edition 2024 changes temporary drop scope: `if_let_rescope` (auto-fixed by `cargo fix --edition`) and `tail_expr_drop_order` (advisory, **no** autofix). Relevant on any 2021→2024 migration. See §B4a.
- **AFIT** (async fn in trait) — stable since **Rust 1.75** (December 2023) per §B15a. Pre-1.75 code must use `async-trait`.
- **`std::assert_matches!`** per §D1 — stable since **Rust 1.96**, above the 1.85 floor; needs `use std::assert_matches;`. The fallback `assert!(matches!(value, pattern), "unexpected value: {value:?}")` works only when `value: Copy` or the pattern binds nothing by value; otherwise the message fails with `E0382` — match `matches!(&value, pattern)` (§D1).
- **`tracing::Instrument::in_current_span`** — stable in `tracing` 0.1.x; pin the version.
- **`tokio::sync::Mutex` cancel-safety** — pin tokio version (1.x stable API; cancel-safety annotations live in tokio's docs).
- **tokio recent additions**: `biased;` in `join!`/`try_join!` since **tokio 1.46.0** (long available in `select!`); `tokio::sync::SetOnce` since **1.47.0**; the `tokio::task::coop` module since **1.44.0**. Below these the API is absent.
- **tokio advisories after 1.53** — **1.54.0 is yanked**: RUSTSEC-2026-0384, a use-after-free race in `Interval::poll_tick` on the multi-thread runtime, patched in 1.54.1; a lockfile pinned to 1.54.0 keeps building under `--locked` (§A1). RUSTSEC-2026-0386: the safe `AsyncFd::new` family violates I/O safety; patched `>=1.51.6, <1.52.0` and `>=1.53.3` (§B25). Before moving past 1.53 review every `FuturesUnordered`/`buffered` loop whose body awaits: an uncontended `Mutex::lock()` can now return `Pending` while owning the permit, which turns a latent futurelock into a reliable hang (§B23, tokio#8772, intended).
- **`hyper` ≥ 1.11.1** per §B15b — 1.11.0 fixes the lost flush before shutdown (#4018), 1.11.1 a second one introduced in 1.10.0 (#4143).
- **Atomics `try_update` / `update`** per §B13 — stable since **Rust 1.95**; `fetch_update` is the same method as `try_update` and is deprecated since **1.99**, so `-D warnings` rejects it on a current toolchain.
- **Archive crates** per §C2 — `tokio-tar` has **no patched version** (RUSTSEC-2025-0111 / CVE-2025-62518; use sync `tar` ≥ 0.4.45 inside `spawn_blocking` — `astral-tokio-tar` is itself unmaintained, RUSTSEC-2026-0440); `zip` **≥ 9.0.5** **and** `enforce_header_consistency(true)` (GHSA-m665-v7pm-7grj, reader differential between `ZipArchive` and `ZipStreamReader`; the check is off by default).
- **TLS stack** per §B12 — on the rustls 0.23 line **≥ 0.23.47** (the scanners' floor of 0.23.45 misses an additional case of RUSTSEC-2026-0285), **≥ 0.23.48** for a post-quantum key exchange that does not depend on crate features; `rustls-webpki` **≥ 0.103.16**, `webpki-roots` **≥ 1.0.10**.
- **FFI and raw-pointer surface** — `&raw const` / `&raw mut` stable since **Rust 1.82** (§B5); `c"…"` literals **1.77** and `CStr::from_bytes_until_nul` **1.69** (§B25); the core of `allocator_api` (`Allocator`, `Box::new_in`, `Vec::new_in`) stable since **Rust 1.100** (§B25).
- **std debug-only UB checks** per §D3 — unsafe-precondition checks follow the calling crate’s `debug_assertions` since **Rust 1.78**; the double-closed `OwnedFd` abort since **1.80**; null-pointer checks on raw reads, writes and reborrows since **1.86**. None run where `debug_assertions` is off, as under `cargo test --release` by default.
- **never-type fallback** per §B4a — `!` is stable and the fallback is `!` in editions 2015–2021 as of **Rust 1.100** (edition 2024 has had it since 1.85).
- **`rand` 0.8 / 0.9 / 0.10 split** — `thread_rng()` in 0.8 → `rng()` in 0.9; `OsRng` in 0.8/0.9 → `SysRng` in 0.10 (with the `Rng` trait renamed to `RngExt`). The OS-seeded-`StdRng` constructor also moved: `StdRng::from_os_rng()` exists on 0.9 but not 0.10, where the replacement is `StdRng::try_from_rng(&mut SysRng)?` or `rand::make_rng::<StdRng>()` — verify against your pinned 0.10.x (§B12).
- **`subtle` crate** for §B24 — stable, `subtle::ConstantTimeEq::ct_eq` is the canonical entry point.
- **`clippy::await_holding_lock`** per §B2 — **warn-by-default** (`suspicious` group since **Rust 1.61**), so the Post-flight `-W` only reinforces it. Verify against your toolchain.
- **Strict-provenance API** (`ptr.with_addr`, `ptr.addr`, `ptr.expose_provenance`, `with_exposed_provenance`) per §B5 — stable since **Rust 1.84**.
- **`consume_budget`** per §B11 — the function is stable since **tokio 1.39.1** (1.39.0 was yanked) at `tokio::task::consume_budget`; it moved into the new `tokio::task::coop` module in **tokio 1.44.0** (old path `#[deprecated]` from 1.44.0). On a tokio MSRV below 1.44 use `tokio::task::consume_budget`; on 1.44+ use `tokio::task::coop::consume_budget`.
- **Panic across `extern "C"`** per §B25 — the `extern "C-unwind"` ABI is stable since **Rust 1.71**; a panic across *plain* `extern "C"` aborts since **Rust 1.81** (UB before). Use `catch_unwind` at the boundary; it catches only an *unwinding* panic, so not under `panic = "abort"`. Since **Rust 1.101** `"C"` and `"C-unwind"` are guaranteed ABI-compatible.
- **`unsafe extern` blocks / `safe` fn qualifier** per §B25 — `unsafe extern` is the required syntax in edition 2024, and the per-item `safe`/`unsafe` qualifier inside an extern block is stable since **Rust 1.82**. On older editions/toolchains plain `extern` blocks are all-unsafe to call and `safe fn` does not exist.
- **Float→int saturating cast** per §B26 — `300.0_f32 as u8 == 255`, `NaN as i32 == 0` etc. became defined (saturating) in **Rust 1.45**; before that the out-of-range cast was UB. Code adapted from pre-1.45 / C examples silently saturates instead of wrapping or erroring. The other §B26/§B27/§B28 APIs (`try_from`, `is_char_boundary`, `Instant`) are long-stable std and need no pin.
- **`Instant`/`SystemTime` on wasm** per §B27 — `std::time::{Instant, SystemTime}::now()` panic on `wasm32-unknown-unknown`; the `web-time` crate re-exports `std::time` unconditionally on non-wasm targets, so `use web_time::{Instant, SystemTime};` is the portable unconditional import. On non-wasm targets std's types need no pin.
- **`Duration::try_from_secs_f64` / `try_from_secs_f32`** per §B27 — stable since **Rust 1.66**, so within this spec's 1.85 floor. `from_secs_f64`/`from_secs_f32` and `mul_f64`/`div_f64`/`mul_f32`/`div_f32` panic on negative, non-finite or overflowing input on every toolchain; the fallible constructors are the boundary form for a float from config, JSON, env or the CLI.
- **Derived `PartialOrd` delegates to `Ord::cmp`** per §B16 — since **Rust 1.98.0** (rust-lang/rust#155598), when both are derived and the type has no type parameters; Rust 1.100 also changed which `Ord` methods `Iterator::{min,max}(_by_key)` call. A `PartialOrd`/`Ord` inconsistency in any field type then changes `<`, sorts and `max`/`min` on an upgrade: re-check manual impls. `clippy::non_canonical_partial_ord_impl` (warn) and `clippy::derive_ord_xor_partial_ord` (deny) check only the impl's shape.
- **`clippy::not_unsafe_ptr_arg_deref`** per §B25 — correctness group, deny-by-default (observed on clippy 1.98.0 firing on a safe `pub extern "C" fn` that dereferences, `Box::from_raw`s or slices a pointer argument even after a null check); a floor, not proof, and never `#[allow]`ed on an export.
- **Cargo `min-publish-age`** per §A1 — `registry.global-min-publish-age`, `registries.<name>.min-publish-age`, `resolver.incompatible-publish-age` (RFC 3923, rust-lang/cargo#17335) work from **Cargo 1.100** (2026-11-12), and only once set: the default age is `"0"`. An older Cargo ignores them, so check the version actually used. `cargo install` ignores the age (pin `cargo install name@x.y.z`), and entries without a `pubtime` are never held back. Dependabot waits 3 days by default since **2026-07-14**; Renovate's `minimumReleaseAge` is off by default.
- **`cap-std` / `cap-primitives`** per §C2 — require `cap-std` **≥ 4.0.3** (**≥ 3.4.6** on 3.x); versions below 3.4.6 and 4.0.0–4.0.2 carry the trailing-separator confinement escape GHSA-hp8f-xmx4-4qrg (patched `>=3.4.6, <4.0.0` and `>=4.0.3`). The resolver is in `cap-primitives`, so verify the *resolved* version in `Cargo.lock` (`cargo tree -i cap-primitives`). Issued as RUSTSEC-2026-0482 on 2026-11-11, after 83 days as a repository-only advisory that RustSec, OSV and Dependabot all missed — see Post-flight.
- **`serde_json` ≥ 1.0.157** per §B7/§B20 — RUSTSEC-2026-0650 (1.0.29–1.0.156, `raw_value` feature: a `"$serde_json::private::RawValue"` key gets a fresh depth budget → stack overflow from untrusted JSON), RUSTSEC-2026-0649 (1.0.131–1.0.156: a `RawValue` from a `Map<String, Value>` skipped validation and could inject fields), RUSTSEC-2026-0659 (1.0.105–1.0.155: UB on a non-ASCII key in a `bool`-keyed map). Verify the resolved version in `Cargo.lock`.
- **Integer overflow behavior** per §B26 is **not** version-gated: debug panics, release wraps (`overflow-checks = false` by default); `iN::MIN / -1` and `iN::MIN % -1` panic in **both**. Method stability differs: `checked_add` 1.0, `checked_shl` 1.7, `wrapping_div` 1.2, `wrapping_div_euclid` 1.38 — check the named method.
- **Above-floor APIs the bodies recommend** (verify against your MSRV; all above 1.85): let-chains **1.88** and `if let` guards in `match` **1.95** (§B4a); `File::lock`/`try_lock` **1.89** (§C12a); `str::floor_char_boundary` **1.91** (§B28); `strict_add`/`strict_sub`/`strict_mul`/`strict_pow` **1.91**, `unchecked_shl`/`unchecked_shr`/`unchecked_neg` **1.93**, `NumBuffer`/`format_into` and the `algebraic_*` float operations **1.98** (§B26, §E2); `SystemTime::checked_sub` returning `None` before the Windows epoch **1.94** (§B27); the run-time `CARGO_BIN_EXE_<name>` variable **1.94** (§D2); `cfg_select!` **1.95** and `build.warnings` **1.97** (§C7); `bool: TryFrom<{integer}>` **1.95** (§B25); `std::mem::DropGuard` **1.100** (§B4); `<*const T>::try_cast_aligned` (§B5) and `std::sync::SyncView` (§B18) **1.101**. Rust 1.101 is scheduled for 2026-12-24; its items here were read from the release notes before the release.
- **`LazyLock`** per §A2 — stable since **Rust 1.80** (July 2024), alongside `OnceLock` (stable 1.70). Both are the recommended replacement for `Box::leak`-as-global and for `lazy_static!` / `once_cell::sync::Lazy`.
- **Toolchain is part of the artifact — pinned *and* patched.** Record `rustc --version --verbose`, the Cargo version, the target triple and any `rust-toolchain.toml` channel in CI; "stable" alone is not reproducible. Ship the latest patch release of the chosen line, re-read later patch notes, and re-check the pin against the Rust security advisories:
  - Cargo 1.94.0 carried CVE-2026-33056 (crate-tarball chmod escape, fixed 1.94.1), 1.95.x CVE-2026-5222/-5223 (fixed 1.96.0).
  - Rust 1.98.0 could emit a null function pointer in a trait-object vtable (UB; fixed in 1.98.1). Rust 1.99.0 miscompiled FFI `bool` returns on x86_64 (fixed in 1.99.1, rust-lang/rust#163911): test a `bool`-returning export from a real C caller (§B25).
  - `{:?}` output of strings and chars changes: 1.98 escapes more characters (rust-lang/rust#155527), 1.99 stopped escaping U+FF9E/U+FF9F (#158057), so golden strings can change; 1.100 changed only `str::escape_debug()`.
  - Keep a separate MSRV lane; none of this raises the 1.85 MSRV. Repeat this check after a toolchain update.
- **Miri is a separately pinned CI component.** The environment-to-`target/` leak was announced fixed for nightly 2026-09-22; verify that exact build, not the stable rustc version. Keep processes that write PR-readable caches secret-free even so, and assess old caches (§D3/§A1).

---

# Pre-flight checklist (run mentally before any non-trivial Rust)

Before writing the code, answer all nine out loud:

1. **Versions**: which exact *resolved* crate versions am I targeting? Did I read `Cargo.lock`/`cargo metadata` (not just `Cargo.toml`, which only states the declared range) and `CLAUDE.md`?
2. **APIs**: am I about to call any method I'm not 100% sure exists in the pinned version? If yes, flag it.
3. **Async or sync context**: will this run under tokio? Are there locks that could cross `.await`? Is this `Send + 'static`?
4. **Cancel-safety**: for every `async fn`, can it tolerate cancellation at every `.await`? If not, where do I detach via `spawn` or document the precondition?
5. **Unsafe**: do I have a stated `// SAFETY:` invariant for each block? Is miri in CI for this file, with its build recorded and any PR-readable cache produced without secrets (§D3)?
6. **Lifetimes**: is an input-derived borrow **captured into a longer-lived cache/container** (§B1a), by return or through a `&mut` argument? Then can I write the witness — a short-lived source inserted, the cache used after that source's scope ends?
7. **Public surface**: is anything I'm marking `pub` part of the intended public API? Any blanket impls? Any error types leaking through?
8. **Reference**: does this code claim conformance to anything external (spec, RFC, format, reference impl, the project's own docs)? If yes — have I read the claimed reference, and can I name the edge cases it mandates? (Tier F)
9. **Inverse pair**: am I writing one half of an encode/decode, parse/Display, encrypt/decrypt pair? Then the round-trip property test ships in the same change (§F4), except for a `Display` documented as lossy.

If an answer is uncertain, apply the Blocking protocol: stop only the affected implementation in its three hard-block cases; otherwise state the assumption or verification limit and continue the supported work. This checklist does not add a fourth, blanket reason to pause.

---

# Post-flight checklist (run after generating Rust)

After generating Rust, run the toolchain, then surface — file:line — every occurrence of the 🔴-tier items listed in **Enforcement tiers**, and nothing from 🟡/🟢:

```bash
cargo build --workspace                                       # baseline; --workspace on a non-virtual
                                                                # workspace root, else member tests/lints
                                                                # never run (§D4/§C10)
cargo clippy --workspace --all-targets -- -W clippy::pedantic \
                -W clippy::await_holding_lock \
                -W clippy::unwrap_used \
                -W clippy::missing_safety_doc \
                -W clippy::undocumented_unsafe_blocks \
                -W clippy::clone_on_copy \
                -W clippy::redundant_clone \
                -W clippy::arithmetic_side_effects \
                -D unused_must_use \
                -D unexpected_cfgs
cargo test --workspace
# add when the crate does arithmetic on untrusted/accumulating values or leans on debug_assert! for
# anything load-bearing (testing-harness.md §D3) — debug and release disagree by default on overflow/debug_assert:
cargo test --workspace --release
# Ordinary test harnesses still unwind; check the shipped panic strategy separately (§D3).
cargo +nightly miri test --workspace    # any file touching `unsafe` — bare `miri test` on a non-virtual
                                         # workspace root omits member crates the same way bare
                                         # `cargo test` does (§C10's package-selection detail; §D4
                                         # for the CI-configuration angle); Miri accepts cargo-test
                                         # package-selection flags, so `-p <member>` also works
# publish gate for a published library crate (skip for a bin/internal/workspace-private crate)
cargo semver-checks
# production/security gate (when the project has these tools configured)
cargo audit --deny warnings
cargo deny check advisories bans licenses sources
```

For SIMD/crypto behavior that varies by target, features or runtime dispatch, also run the supported production backends' contract and invalid-input tests (§D3/§C7); record which path ran. A feature compilation sweep alone does not establish their behavior.

For cached CI apply §D3/§A1 first: processes that write PR-readable build caches must be secret-free. Scope tokens to separate steps, record the Miri build, and assess caches written by the old secret-bearing Miri; a patched tool does not clean them.

**`cargo audit`/`cargo deny` are CI gates, not substitutes for reading the lockfile.** If one cannot be used, record why and what review replaces it.
- **Coverage**: both read RustSec only, so a clean run means "no RustSec entry". GHSA-hp8f-xmx4-4qrg (`cap-std`, critical) stayed out of RustSec, OSV and the GitHub Advisory Database for 83 days, and `osv-scanner` and Dependabot missed it too. For security-boundary crates (path confinement, TLS, crypto, parsers) also read the repository's Security → Advisories page.
- **Defaults that do not fail**: set `unsound = "all"` (default `workspace`: direct dependencies only) and `yanked = "deny"` (default `warn`) under `[advisories]` in `deny.toml`. Add a cooldown and published-bytes review (§A1).
- **`cargo semver-checks`** (§C1/§C1a/§A3) diffs against the *previous* release: a variant added without `#[non_exhaustive]` (`enum_variant_added`), lost object safety, a dropped auto-trait. It does **not** catch blanket-impl coverage changes (review those by hand, with downstream compile cases), nor generics, lifetimes and feature/target-specific breaks. A missing `#[non_exhaustive]` on a *new* type is opt-in: `[package.metadata.cargo-semver-checks.lints]` with `exhaustive_enum_added = { level = "deny", required-update = "major" }` and the same for `exhaustive_struct_added`. (Their built-in `required-update` is `minor`, so with a bare `"deny"` they are skipped in a minor release; `"warn"` never fails CI. If you add exhaustive types on purpose, use `"warn"` with that `required-update` and review by hand.)

> `-D unused_must_use` fails on any unused result already in the workspace; on an existing codebase triage that backlog first, or use `-W`. `clippy::unwrap_used` and `clippy::arithmetic_side_effects` are `restriction` lints and noisy: triage by §C2 (a commented impossible failure is fine) and §B26 (untrusted or accumulating values), not one finding per hit. `expect_used` is left out because §C2 allows `expect("invariant: …")`.

For each 🔴 occurrence give the "why/how" from its category body: for a crypto call library + primitive + params (§B12), for a new dependency name + source + version + justification (§A1), for `extern "C"` the panic/ownership contract (§B25).

Optional for production: `tokio-console` for blocked workers / stuck locks (§B9/§B11), `loom` for multi-lock / atomic model checking (§B9/§B13), `heaptrack` for steady-state memory growth (§B10), `cargo-mutants` to check that tests actually fail when the code is mutated (§D1a — the oracle-validity counterfactual, mechanized).

---

# When this skill is loaded

I will:
- Read `Cargo.lock`/`cargo metadata` (the resolved versions) and `Cargo.toml`/`CLAUDE.md` (declared ranges and idioms) to pin versions and idioms before writing code.
- Treat 🔴-tier rules as hard constraints (surface always; block on crypto / unsafe-invariants / new-dependency per the Blocking protocol). Apply 🟡-tier rules while writing — get them right, but don't report each one. Let clippy own the 🟢 tier.
- For a new trait in a published library's public API, follow Operating mode item 3's signature-approval step, respecting any approval already given. For internal/workspace traits, proceed with the stated design decisions.
- Refuse to write `unsafe` without `// SAFETY:` justification.
- Flag API calls I'm uncertain about rather than hallucinate them.
- Run the applicable post-flight checks and report which were executed or could not be run before declaring work complete.

The principle: **where the compiler cannot help, the discipline must move from the type system into this checklist**. Cancel safety, semver, drop ordering and UB in unsafe live outside Rust's type system; this document fills that gap.
