# Rust Intel — Dependencies: stale APIs, slopsquatting, supply chain

> Sphere §A1 of the **rust-intel** skill, group **Dependencies**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `deps-cargo-macros.md`, `deps-ergonomics.md`.
> **Tiers in this file:** §A1 🔴 (a new dependency: list every one, a finding if unverified; stale-API remainder is 🟡). Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §A1. Stale APIs, deprecated-not-removed APIs, and slopsquatting

The class here is **APIs that compile but are wrong**; rustc catches APIs that don't exist (`E0599`). What survives: an API whose semantics changed between versions; a `#[deprecated]` one not yet removed; a method name borrowed from another crate that happens to exist here; or — worst — a hallucinated *crate name* that an attacker has registered on crates.io.

**The trap, by sub-class:**

- **Stale-but-still-valid APIs.** `tokio` 0.2's `mpsc::Receiver` implemented `Stream`; 1.x needs `tokio_stream::wrappers::ReceiverStream`. `rand` 0.8 `thread_rng()` became `rng()` in 0.9. The LLM emits the older form, which either fails with a misleading error (`Receiver: Stream is not satisfied`) or compiles and behaves differently from what the user expects.
- **Deprecated-not-removed APIs.** `#[deprecated]` emits a warning, not an error. LLMs routinely ignore the warning channel and ship deprecated calls. Each deprecated call is a future break.
- **Wrong-version-of-crate APIs.** `serde_json::from_str` exists in every version, `serde_json::Value::take` only from some point on. The call compiles because the pinned version *happens* to be recent enough; the LLM guessed.
- **Slopsquatting (supply-chain).** Hallucinated crate names that an adversary has registered. They compile, run and exfiltrate secrets; `cargo build --offline` does not help. Across 11 code models "Rust has the highest mean package hallucination rate (24.74%)" (arXiv:2501.19012), against 23.14% for Python: read it as "no safer than Python". Rates barely change with model or decoding parameters (arXiv:2606.08444), so the control is registry verification (below), not a better model.
- **Default-of-an-earlier-era crates.** Common in the training corpus, still compiling, no longer the default; listed here on author archival or an explicit advisory:
  - `structopt` → `clap` derive (RUSTSEC-2022-0104).
  - `serde_yaml` (archived). Its likely replacement `serde_yml` is unsound and archived (RUSTSEC-2025-0068); the advisory names `serde_norway` or `serde_yaml_ng` (the latter on unmaintained `unsafe-libyaml`).
  - `lazy_static`/`once_cell::sync::Lazy` → std `LazyLock` (Rust 1.80) and `OnceLock` (1.70).
  - `dotenv` → `dotenvy` (RUSTSEC-2021-0141).
  - `chrono` / `chrono-tz` → `jiff` or `time` (RUSTSEC-2026-0543 / RUSTSEC-2026-0555; `chrono-tz` gets no further time-zone database updates).
  - `async-std` → `smol` (RUSTSEC-2025-0052; §C3).
  - `bincode` (RUSTSEC-2025-0141): 3.0.0 contains only a `compile_error!`, so "upgrade to latest" breaks the build; the advisory names alternatives.

  Verify the current recommendation at write time (§C12's question), not whether the crate still compiles.

**REQUIRED**:
- Before calling any method on a third-party type, check that it exists *with the documented semantics* in the version in use. `Cargo.toml` declares a **range**; the resolved version is in `Cargo.lock` (or `cargo metadata`). "It compiled" is not proof: semantics drift across pre-1.0 minors.
  - **A lockfile and an exact `=` requirement are different.** The lockfile pins the **whole resolved graph**, transitive dependencies included, for this project's own builds and narrows nothing for others. `=` narrows one declared requirement for every resolver and pins none of its transitive dependencies.
  - **Commit `Cargo.lock` by default, libraries included.** Since 2023 Cargo leaves the choice to the project and suggests this as the starting point ([blog.rust-lang.org/2023/08/29/committing-lockfiles](https://blog.rust-lang.org/2023/08/29/committing-lockfiles/)). Also test regularly against the latest dependencies. A library's lockfile binds no consumer.
  - For a published **library**, "test the full declared range" means two jobs: the **locked/latest** resolution and a **direct-minimum** one at the lowest versions the direct requirements admit.
- For high-churn crates (`tokio`, `axum`, `hyper`, `reqwest`, `sqlx`, `serde`, `tonic`, `tower`, `clap`, `rand`), if uncertain about an API or its semantics, **say so explicitly** and ask the user to confirm or run `cargo doc --open`.
- Treat `#[deprecated]` warnings as errors. If the symbol I want to emit is deprecated in the pinned version, switch to the replacement before writing.
- Pre-1.0 crates (any version with leading `0.`) have **breaking changes between minor versions**. Treat 0.6 → 0.7 with the same suspicion as 1.x → 2.x.
- Inspect every `[patch]` override by its **replacement source**. A **git** source needs a full-commit `rev` (not a branch), a user-approved repository and a stated removal condition (`# remove once upstream 1.2.4 ships the fix`). A **path** source is a valid local override: review the tree and how the build obtains it, since `Cargo.lock` does not freeze its contents. An override is a review trigger, not automatically a finding.
- Treat PR-readable build caches as an output trust boundary: a process that writes them must not hold secrets. Build scripts and tools can write environment variables into artifacts without malice: Miri (notice of 2026-09-21), and `libz-sys` 1.0.21–1.1.30 with `cc` ≥ 1.6.0 on Unix, which printed the whole environment into `target/` (RUSTSEC-2026-0418, fixed in 1.1.31 — purge old caches, consider rotating the secrets). Separate token-bearing fetch/publish steps from cached build/test steps, and handle already-exposed caches per §D3. A lockfile, checksum or patched Miri does not prove that every process is clean.

**BANNED**:
- Method calls on types where I have not internally verified the method exists *and means what I think it means* in the pinned version.
- Mixing API styles from different major versions (e.g., axum 0.6 routers with axum 0.7 handlers).
- Adding a crate to `Cargo.toml` that the user did not name and that I have not independently verified exists.
- A **git-sourced dependency or `[patch]` replacement without a full-commit `rev`**, even under a known-good crate name. Locked builds keep the recorded commit, but an update or fresh resolution silently takes the new branch tip. The `rev` stops that drift; you must still approve and review the source. Registry advisories do not cover fork bytes; `cargo vet` can audit git deltas. A path replacement follows the rule above. Workspace-root patches also affect transitive users: verify what entered the graph.

**Security note: slopsquatting**. Adversaries monitor common LLM crate-name hallucinations and **register those names on crates.io with malicious payloads**. The LLM's "fix" for "I need a crate that does X" compiles cleanly and runs untrusted code. This is the canonical Tier A category.

**Real attack cases (2022–2026)** — these are not hypothetical:
- `rustdecimal` — typosquat of `rust_decimal`. The malicious crate, documented in the CrateDepression incident (2022), targeted CI pipelines.
- `faster_log`, `async_println` — malicious crates designed to scan for and exfiltrate Solana/Ethereum private keys; reached thousands of downloads before takedown.
- `evm-units` / `uniswap-utils` and `finch-rust` / `sha-rust` (2025-12) — more takedowns in the same credential-theft family. By 2026-02 crates.io called such takedowns routine, and the cross-ecosystem "TrapDoor" campaign (2026-05) reached it too. The cadence is the signal. (See `references/sources.md`.)
- **Maintainer compromise**: `arrayref` 0.3.10 / `append-only-vec` 0.1.9 / `internment` 0.8.7 (2026-08-20; RUSTSEC-2026-0260, RUSTSEC-2026-0262, RUSTSEC-2026-0266; the helper crates are RUSTSEC-2026-0259, RUSTSEC-2026-0261, RUSTSEC-2026-0263, RUSTSEC-2026-0264, RUSTSEC-2026-0265). Stolen credentials published malicious versions *of the real projects*; each pulled a new dependency (`proc-macro1` and lookalikes) whose **build script** downloaded a payload. They were online for 86/107/90 minutes. Committed lockfiles, not vigilance, limited the damage ("most users had older versions in their lockfiles"); a cooldown (below) does the same for fresh resolutions. The name was right and the source still hostile: review the published bytes, not the repository. (See `references/sources.md`.)
- Supply-chain attacks across software ecosystems rose materially in 2025 (published year-over-year estimates cluster around +70–75% ecosystem-wide; no crates.io-specific figure is published).

Concrete defenses:
- I verify **every** new dependency **at its actual source** before adding it to `Cargo.toml`, also one the user named: a typo in a request is as dangerous as a hallucination. A dependency the project already has, from the same source, needs no new name check. A name from memory or from an unrelated manifest is not verification. When a failed check stops the work is defined once, in `SKILL.md` → Blocking protocol; otherwise I report the dependency as unverified.

  | Source | Verify |
  |---|---|
  | crates.io | the real package name, the version, who publishes it |
  | another registry | that registry, **not** crates.io: a public crate of the same name is unrelated, and the query leaks an internal name |
  | `path` | the local `Cargo.toml`: package name and contents (it may be published nowhere) |
  | `git` | the repository, a full-commit `rev`, the package at that commit |
  | `workspace = true` | the declaration in `[workspace.dependencies]` |
  | `package = "…"` | the real package name, not the local alias |

  With `path`/`git` **and** `version`, the local or git copy is used here and the registry version after publishing: verify both.
- For any new dependency I suggest, I flag it as a *suggestion to verify*, not a fait accompli: "I'd add `deadpool-postgres` for connection pooling — please verify on crates.io before adding."
- When verifying a name: crates.io treats `-` and `_` as the same name. I never conclude "this variation does not exist" from memory: `tokio-utils`, long cited as a hallucination, has existed since March 2023. *Deleting* a separator gives a different name and the classic typosquat: `rustdecimal` for `rust_decimal` (CrateDepression, 2022).
- A script that does this should read versions, `yanked` and publish times from the sparse index (`https://index.crates.io/…`): from 2027-02-01 `GET /api/v1/crates/{name}` omits `versions` by default and `/versions` is paginated by 10, so a client that ignores `meta.next_page` silently misses versions.
- Surface every newly-added `Cargo.toml` dependency in the post-flight summary so the user can audit it.
- **When you publish**: use crates.io Trusted Publishing from CI and enable the crate's "Trusted Publishing Only" mode, which disables API-token publishing — a leaked token is then not enough to release a version (the maintainer-compromise class above).
- **Dependency cooldown (minimum release age).** Keep freshly published versions out of new resolutions; days would have stopped the 86/107/90-minute versions above. It does not help against dormant backdoors.
  - **Cargo 1.100+** (`min-publish-age`, RFC 3923, rust-lang/cargo#17335): `registry.global-min-publish-age` (e.g. `"7 days"`; default `"0"`; env `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE`), `registries.<name>.min-publish-age`, and `resolver.incompatible-publish-age` (default `"deny"`; versions already in `Cargo.lock` are kept). For an urgent security fix use `"allow"` with `cargo update --precise`. An older Cargo ignores these keys, so check the version actually used. Two gaps: `cargo install` ignores the age (pin CI tools as `cargo install name@x.y.z`), and versions without a `pubtime` are never held back.
  - **Dependabot** waits 3 days by default since 2026-07-14, except for security updates (`cooldown` in `dependabot.yml`).
  - **Renovate**: `minimumReleaseAge` is off by default, and `config:best-practices` covers only npm. Opt in to `security:minimumReleaseAgeCrate` (three days). It does not cover `lockFileMaintenance`, `replacement`, `pin`, `bump`, `lockfileUpdate` or `rollback`, so the weekly `:maintainLockFilesWeekly` refresh can pull a version minutes old. (Its Cargo setting `minimumReleaseAgePackageManager` acts only with the experimental `minimumReleaseAgePackageManagerSync: true`.) Disable or review lock-file maintenance, or run it under Cargo ≥ 1.100 with a **non-zero** minimum publish age and `resolver.incompatible-publish-age = "deny"` actually in effect: the version alone enforces nothing, since the default age is `"0"`.
- **Review the published bytes, not the repository**: they can differ. For a bump or a new dependency inspect `build.rs`, proc-macros and newly added dependencies in the crates.io "Code" tab, with `cargo vet inspect <PACKAGE> <VERSION>`, or as `cargo vet diff <PACKAGE> <VERSION1> <VERSION2>`.

**Build-time code execution (a distinct supply-chain vector).** A dependency's `build.rs` and proc-macros run arbitrary code on developer machines and in CI **during `cargo build`**; the malicious crates above read `~/.cargo/credentials`, `~/.ssh`, `.env` and CI secrets this way. "It's just serde" is no proof either: `serde_derive` briefly shipped a **precompiled binary** in 2023 (reverted in v1.0.184).
- **Opening the project can be enough.** Malicious `greentic` versions ran when a dependent project was merely **opened in VS Code** ([RUSTSEC-2026-0280](https://rustsec.org/advisories/RUSTSEC-2026-0280.html), [RUSTSEC-2026-0281](https://rustsec.org/advisories/RUSTSEC-2026-0281.html)). Treat **acquisition, workspace-open and build** as three execution surfaces, and granting [Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) as part of the same decision. Keep an unfamiliar tree untrusted or in a container/VM until its build scripts and proc-macros are reviewed.
- Typosquats (a deleted or added separator, a language suffix) and dependency confusion (a private name shadowed on a public registry) are the same class.
- **Application**: commit `Cargo.lock` and build `--locked` (or vendored). That, not `=` requirements, is what protected most users in the arrayref case.
- **Published library**: do not tighten the declared range to `=`; it is the SemVer contract. Rely on its own CI lockfile, `cargo-vet`, `cargo-audit`/RustSec, and tests across the range.
- **Both**: read the source of a new, not well-known *direct* dependency **before any of the three surfaces is crossed** — before `cargo add`/`cargo fetch`, before opening it in an IDE, before the build. For the transitive graph use `cargo-deny` / `cargo-audit` and `cargo-vet`.

**Lockfile hygiene and yanked versions.** A pinned version is not a *safe* one. A **yanked** version stays downloadable, and `cargo build --locked` uses it, says nothing and exits 0; only `cargo package`/`publish` and `cargo install` check for yanked pins, and they only warn. A *fresh* resolution refuses it, so the build breaks months later, on someone's `cargo update`. (Since Cargo 1.100 `cargo install` uses the crate's packaged lockfile, yanked pins included; `--locked` is a no-op there — rust-lang/cargo#17388.)
- REQUIRED in CI: `cargo deny check advisories` **with `yanked = "deny"` in `deny.toml`** (its default is `yanked = "warn"`, which does not fail), or `cargo audit -D warnings`.
- BANNED as the fix: a blanket `cargo update`, which silently moves many *other* pins. Use `cargo update -p <crate>` for that crate alone.

**Network access in your *own* `build.rs` (unpinned bytes outside the lockfile).** Fetching a schema, model file, `protoc` or C library at build time with `curl`/`git clone` or `reqwest::blocking` works on the author's machine. But the download is outside Cargo's verified graph: `--locked`/`--offline`/`cargo vendor` give it **zero** integrity protection, it can change or be MITM'd between builds, and offline builds fail. REQUIRED: vendor the artifact, or fetch it in a separate CI step and verify a **hardcoded SHA-256**; keep `cargo build --offline` working. Code generation from a **local** schema or with a **local** tool is fine.
