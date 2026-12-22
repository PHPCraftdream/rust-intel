# Rust Intel — Dependencies: reflexive clone, Deref, reinvented crates, repeated work

> Sphere §C5, §C11, §C12, §C12a, §E5 of the **rust-intel** skill, group **Dependencies**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `deps-supply-chain.md`, `deps-cargo-macros.md`.
> **Tiers in this file:** §C5 🟡 · §C11 🟡 · §C12 🟡 (HTML sanitization, Markdown-rendering, and HTML-escaping rows only are 🔴) · §C12a 🟡 · §E5 🟡/🟢. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §C5. Reflexive `.clone()` as a borrow-checker silencer

**The trap**: when the borrow checker complains, the LLM inserts `.clone()` or `.to_string()` until the errors stop. The cost is invisible until profiling. Unlike §C4 this is not idiom drift but a reflexive *fix-it strategy* that hides an allocation behind a real borrow problem.

**Why this happens**: gradient descent rewards "compiles" heavily; the model learned that adding `.clone()` is a reliable way to make red squiggles go away. The cost (allocation, deep copy of `Vec<T>`, etc.) isn't penalized anywhere in training.

**Prompt triggers**: any prompt involving a borrow checker error in the conversation history; "fix the lifetime issue"; "make this compile"; refactoring sessions where the user is iterating on a function signature.

**REQUIRED**:
- Before inserting `.clone()`, ask: can this be solved by restructuring ownership (split borrows, borrow earlier-release later, take `&self` instead of `self`)?
- If the next stage needs ownership of a field behind `&mut self`, consider `mem::take` / `Option::take` / `mem::replace` (§E2) when emptying/replacing the source is allowed. Keep a clone when an independent copy or unchanged-on-failure state is required (§B19).
- For `Copy` types (i32, bool, small struct of `Copy` fields), `.clone()` is a code smell — `clippy::clone_on_copy` exists for a reason. Never insert it.
- For `&str` → `String` conversions purely to escape a lifetime: re-examine the lifetime first. The String allocation is often masking the real problem from §B1.
- For `Vec<T>` clones in hot paths: consider `&[T]`, `Cow<'_, [T]>`, or `Arc<[T]>`.
- A `.clone()` introduced *to silence a borrow error* (the §C5 reflex) gets a one-line inline justification; routine clones, `Arc::clone`/`Rc::clone`, and `Copy`-type clones are 🟢 (clippy) / 🟡 (write-time) — not surfaced.

**BANNED**:
- `.clone()` on a `Copy` type.
- `String::from(s)` or `s.to_string()` immediately followed by use as `&str` (the original would have worked).
- Cloning inside a loop where the cloned value is only read.
- Replacing `&T` with `T` in a function signature just to make a call site compile.

## §C11. `Deref` polymorphism antipattern

**The trap**: `impl Deref<Target = Inner> for Wrapper` used to fake inheritance (`struct UserAdmin(User); impl Deref<Target = User> for UserAdmin`). Field and method access work, so it looks elegant. But trait bounds do not look through `Deref`: generic functions over `User` reject `UserAdmin` and vice versa, and ad-hoc `as_ref()` calls spread. The Rust API Guidelines (**C-DEREF**): "Only smart pointers implement `Deref` and `DerefMut`".

**BANNED**:
- `impl Deref<Target = Inner> for Wrapper` where `Wrapper` is not conceptually a *smart pointer to* `Inner`. Wrappers, newtypes for additional invariants, and "extension types" are not smart pointers.
- Using `Deref` to expose all of `Inner`'s methods through `Wrapper` for ergonomic shorthand — this leaks the inner's API surface into the wrapper's, and any future addition to `Inner` becomes part of `Wrapper`'s public API too (semver hazard, mirrors §C1).
- `impl DerefMut<Target = Inner> for Wrapper` on a wrapper that adds invariants — the `DerefMut` lets callers bypass every method `Wrapper` defined to maintain those invariants.

**REQUIRED**:
- `Deref` is reserved for smart pointers: `Box`, `Rc`, `Arc`, `Cow`, `MutexGuard`, `RwLockReadGuard`, `String → str`, `Vec<T> → [T]`, custom guards (`MyHandle<'a, T>` where `T` is the pointee). The relationship must be *pointer-like* (the wrapper owns/references the pointee; the wrapper is morally transparent to the pointee).
- For composition without inheritance, write explicit accessors: `impl UserAdmin { fn user(&self) -> &User { &self.0 } }`. This keeps the API surface of `UserAdmin` separate from `User` and makes the composition explicit at every call site.
- Cite the Rust API Guidelines **C-DEREF** rule in code review when this pattern appears: *"Only smart pointers implement `Deref` and `DerefMut` (C-DEREF). ... The traits should be used only for that purpose."*

## §C12. Reinventing a solved problem instead of reaching for the world-recognized crate

**The trap**: asked for a task that a well-known crate solves, the LLM writes a few lines — `split(',')` for CSV, `format!` for JSON/URLs, a replace table for HTML escaping. They pass a test built from the same mental model and are silently wrong on an input it never considered: a quoted field, a non-ASCII path, a crossed antimeridian.

**Membership gate for every row**: a **concrete input or scenario** where the hand-rolled version compiles, passes a plausible test and is silently wrong — wrong output, corruption, a security hole, or a crash on a realistic input. "Less idiomatic" does not qualify, nor does "slower" (→ the Substitution catalog in `data-text-iter-cost.md`). Tasks without such an input (`clap`, `anyhow`/`thiserror`) are engineering taste.

**This is not a shortcut around §A1**: the crates below were verified to exist when this category was written. §A1 still governs how a suggested crate reaches `Cargo.toml`.

**REQUIRED**:
- On recognizing one of the tasks below, **propose** the named crate, subject to §A1's verification and the user's approval, rather than silently hand-rolling it.
- If the user declines new dependencies, keep the behavior with std or a verified custom implementation, test the catalog's named edge cases, and document only **actual** unsupported inputs. A dependency constraint is no permission to drop required behavior or weaken security: if both cannot be met, ask.
- 🔴 (report every occurrence) when the silent failure is a security hole: HTML sanitization, Markdown-to-HTML rendering, HTML escaping (wrong context, or autoescape missed by extension). Every other row is 🟡: get it right or document the gap while writing; do not list routine hits.

**BANNED**:
- Hand-rolling one of the tasks below **without** proposing the named alternative first, when there is no stated zero-dependency constraint.
- Shipping a known unsupported required case merely because the user declined a dependency, or inventing an unsupported-case warning for code that handles it correctly. Any real scope reduction needs an explicit compatibility/requirements decision, not just a comment.

**Utility-level catalog** — one task, one silent-failure input, one verified crate. Download counts are 2026 snapshots that show adoption, not currency. Several crates' newest releases need a compiler above the 1.85 floor: on an older MSRV take the newest compatible one and re-check the row's advisory floors.

| Task | Hand-rolled shape | Input where it is silently wrong | Crate (downloads) |
|---|---|---|---|
| CSV | `line.split(',')` | a quoted field containing `,` or `\n` | `csv` (228M) |
| Version comparison | `split('.')` + tuple compare | `1.0.0-alpha` must sort *before* `1.0.0` | `semver` (921M) |
| URL construction/parsing | `format!`/`split('/')` | missing percent-encoding on reserved/non-ASCII bytes; `@` in userinfo → SSRF (→ §C2) | `url` (808M) — pin ≥ 2.5.9: below it `Url::origin()` on nested `blob:` URLs overflows the stack, an abort `catch_unwind` cannot stop (RUSTSEC-2026-0592) |
| Money / decimal arithmetic | `f64` | accumulated rounding error; half-even vs half-up policy | `rust_decimal` (138M) |
| Retry with backoff | `sleep(n * base)` in a loop | no jitter → thundering herd on a shared dependency; no attempt cap | `backon` (72M) ≥ 1.7.1 (fixes overflow bugs in delay budgeting and jitter). `backon::ExponentialBuilder::default()` has `jitter: false`: call `.with_jitter()` and set `with_max_times` / `with_total_delay`. `backoff` is unmaintained (RUSTSEC-2025-0012) |
| Rate limiting | fixed-window counter | up to 2× burst at a window boundary | `governor` (71M). `Quota::per_second(n)` also allows a burst of `n`, so one second can still pass about `2n`: set a smaller `allow_burst`. For a hard limit per window use a sliding-window log |
| Glob matching | manual `*`/`starts_with` | `**` recursive semantics, `[a-z]` classes, escaping | `glob` (561M). `Pattern::matches` lets `*` cross `/`: for paths use `matches_with` and `require_literal_separator: true` |
| Directory traversal / repository indexing | recursive `read_dir` following links; excluding files by suffix | directory symlinks can cycle; with `*.log` then `!keep.log`, a suffix filter wrongly drops `keep.log` | **Unfiltered walk**: `walkdir` (571M) with an explicit link policy — ≥ 3 if anyone else can modify the tree meanwhile: version 2 could follow a directory swapped for a symlink even with link following off (→ §C2 TOCTOU). **Ignore-aware**: `ignore::WalkBuilder` (`ignore`, >200M; still uses `walkdir` 2 at 0.4.35, so not against a concurrent attacker). Its defaults skip hidden entries, read `.ignore`, apply `.gitignore` only inside a Git repository, and also read parent directories' and the user's global rules; keep them for an ordinary repository search. For an index that must depend only on the tree (an unpacked archive, a linked worktree) set `parents(false)`, `git_global(false)`, `git_exclude(false)`, and add `require_git(false)` only if the tree's `.gitignore` should apply without a `.git` — alone it also reads `.gitignore` files above the root. Neither lists Git-tracked files |
| Reload a configuration file after a save | watch the original file and react only to writes | after an editor replaces the file by rename, a watch on the old inode misses the next save | `notify` (>200M): watch the containing directory and reopen the path on relevant events, renames included. Test two successive replace-by-rename saves. Without native events reread the file at an interval and compare contents or a hash: metadata polling can miss a change, and what `PollWatcher` compares by default differs between versions. `Config::with_compare_contents(true)` hashes every watched file on each scan, so point it at the single file — which must exist at registration: for a file created later poll the path yourself or watch an existing parent. Polling does not record intermediate writes |
| Base64 | hand-rolled lookup table | URL-safe alphabet, padding strictness | `base64` (1.45B) |
| Temp file creation | `/tmp/{pid}` | predictable name → symlink attack (→ §C2 TOCTOU) | `tempfile` (746M) |
| HTML escaping (output) | `replace('<', "&lt;")` | A `replace` chain forgets quotes or `&`, which must be escaped first. Entity escaping is right only for **text** and **quoted innocuous attributes**. It fails in an **unquoted attribute** (`<div data-x={{ v }}>` with `1 onclick=alert(1)`), a **URL attribute** (`<a href="{{ v }}">` with `javascript:alert(1)`), and in **script/style/event handlers** (`onclick="{{ v }}"`). Tera and askama do **not** escape by context. **Extension miss**: autoescape follows the template extension — tera `.html`/`.htm`/`.xml` (change with `autoescape_on`), askama `html`/`htm`/`xml`/`j2`/`jinja`/`jinja2` but not `md`/`yml`/`txt`/`none`/`""` — so `Tera::render("email.txt", ctx)` or an askama `page.md` is **unescaped**; before tera 2.3.0 so was a `.txt` included into an `.html` page | `askama` or `tera` **for text and quoted innocuous attributes only**. Name HTML templates `.html` (or force it: `Tera::autoescape_on`, askama's `escape`). Quote every attribute with data. No untrusted data in unquoted attributes, `<script>`/`<style>` or event handlers. For URL attributes check the **scheme** against an allowlist (`http`/`https`/`mailto`) first — 🔴 |
| Calendar scheduling in a named time zone | add 24 elapsed hours for "same local time tomorrow" | noon in `Europe/London` on 2016-10-29 plus 24 hours is **11:00** the next day, not noon | `jiff`: calendar-day arithmetic in the zone, with a decision for nonexistent and repeated local times. Not `chrono` or `chrono-tz`: unmaintained (RUSTSEC-2026-0543, RUSTSEC-2026-0555), with no further time-zone updates, so a rule change gives silently wrong times; in an existing `chrono` project propose moving the zoned arithmetic. If the contract is exactly 24 elapsed hours, a duration is enough |
| JSON construction/parsing | `format!`/`split` | unescaped `"`, `\`, or newline in a value → invalid or injected JSON | `serde_json` (1.19B) |
| HTTP client | raw `TcpStream` | chunked transfer-encoding, redirects, compressed responses | `reqwest` (enable `gzip`/`brotli` to decompress) / `ureq` (652M) |
| Config/cache directory path | hardcoded `~/.config` | no `$HOME`/XDG on Windows; XDG overrides ignored | `dirs` / `directories` (300M; the archived GitHub repositories are a move to codeberg.org/dirs, not abandonment) |
| String equality / dedup key for user-facing text whose canonically equivalent Unicode forms are the same value | `==` on `String` | NFC vs NFD forms of `"café"` (U+00E9 vs `e`+combining acute) compare unequal. Opaque identifiers (UUID, hash, token) are correctly compared byte for byte | `unicode-normalization` (534M) |
| XML parsing | string search for tags | entity refs (`&lt;`), CDATA, self-closing tags | `quick-xml` (375M) — pin ≥ 0.41.0: DoS on untrusted XML in RUSTSEC-2026-0194 (O(N²) duplicate-attribute check) and RUSTSEC-2026-0195 (unbounded `NsReader` allocation) (§B7/§B14) |
| Text wrap/truncate by character count | `chars().take(n)` | wide (CJK) characters count as 2 display columns, combining marks as 0 — `unicode-width` (744M) is the mechanism `textwrap` (407M) already applies | `textwrap` (407M) for wrapping; it does not truncate — add up `unicode-width` widths and cut on a grapheme boundary |
| Form/query-string decoding | `split('&')`/`split('=')` | in `application/x-www-form-urlencoded` both `+` and `%20` decode to a space and `%2B` to a plus; a plain percent-decoder leaves `+` unchanged | `form_urlencoded` (732M) |
| Splitting a command string into argv | `.split_whitespace()` | `--name "John Doe"` splits into two arguments; POSIX shell quoting is not Windows' C-runtime grammar (learn.microsoft.com/en-us/cpp/c-language/parsing-c-command-line-arguments) | prefer `Vec<OsString>`/native argument passing; if a string must be split, use the crate for the target grammar — `shlex` (739M) is POSIX only |
| Big/little-endian integer decode | manual shift-and-mask | sign-extension on a negative value; short buffer silently zero-pads instead of erroring | std first, no dependency: `{integer}::from_be_bytes`/`from_le_bytes` over `<[u8; N]>::try_from(slice)?` (a short slice is an `Err`, the sign comes from the type); for many fields from a stream or buffer `byteorder::ReadBytesExt` or `bytes::Buf::try_get_*` (`bytes` ≥ 1.10) (749M / 952M). `Buf::get_*` and `ByteOrder::read_*` **panic** on a short buffer: check the length first on untrusted input |
| CIDR / IP-prefix containment | string-prefix or hand bitmask | boundary case (`/8`: `9.255.255.255` vs `10.0.0.1`); IPv6 masks | `ipnet` (529M). It never matches across families: call `IpAddr::to_canonical()` first, or `::ffff:10.0.0.1` slips past a `10.0.0.0/8` rule |
| Great-circle distance/bearing | flat approximation from an unnormalized longitude delta (`R * sqrt((Δlat)² + (Δlon·cos(lat))²)`); haversine is fine | crossing the antimeridian (178°E ↔ 179°W): Δlon is ~357° instead of ~3°, a distance wrong by two orders of magnitude; the poles fail too | `geo` (21M): `Haversine` or `Geodesic`, never `Euclidean`; points are (lon, lat) |
| HTML sanitization of untrusted content | blocklist regex on `<script>` | `<img onerror=…>` and malformed/nested tags bypass it — XSS | `ammonia` (14M) — 🔴 — pin ≥ 4.2.5 (≥ 4.1.9 on 4.1.x), or ≥ 4.2.6 if you allow `srcset` or inline `style`. Every XSS advisory (RUSTSEC-2025-0071, RUSTSEC-2026-0193, RUSTSEC-2026-0213, RUSTSEC-2026-0373, RUSTSEC-2026-0533) needed a *non-default* configuration: a wider tag allowlist (`svg`/`math`/`annotation-xml`/`animate`/`set`, or `math` with `style`/`script`), or inline `style` with restricted URL schemes. So do not widen the allowlist for untrusted content, and run `cargo audit` as part of the fix |
| Markdown rendering of untrusted content | regex substitution (`**bold**` → `<b>`) | nested emphasis mis-renders. `pulldown-cmark` alone is not enough: it passes raw HTML through (`Html`/`InlineHtml` events), and renders a link to a `javascript:` URL as a normal `<a href>` | `pulldown-cmark` (137M) ≥ 0.13.6, never with `Options::all()` on untrusted input (`ENABLE_WIKILINKS`: exponential or quadratic parsing, RUSTSEC-2026-0414, RUSTSEC-2026-0433). **And** either drop the `Html`/`InlineHtml` events or pipe the output through `ammonia`. **And** allowlist link/image schemes (`http`/`https`/`mailto`) yourself, or via ammonia's `Builder::url_schemes`, whose default set is much wider (ftp, magnet, tel, …). Blocking only `javascript:` is bypassable — 🔴 |
| Content-Type / MIME parsing | `"type/subtype; …".split('/')` | parameters (`; charset=…`) not stripped from the subtype | `mime` (563M). `==` compares parameters too: compare `essence_str()` |
| In-process cache eviction (a *bounded* cache with wrong eviction; §B14 covers an *unbounded* one) | hand-rolled LRU/TTL over a `HashMap` | LRU: `get()` forgets to bump recency and becomes FIFO; TTL: picking the "oldest" by iterating a `HashMap` evicts the wrong entry | `lru` (314M) ≥ 0.18.2 — RUSTSEC-2026-0002 (`IterMut` aliasing), RUSTSEC-2026-0253 (use-after-free after a panicking key `Drop`); 0.19 is a new pre-1.0 minor, read its changelog (§A1) / `moka` (113M) |

**Considered and deliberately excluded** (so that a later pass does not re-litigate them): `clap`, `anyhow`/`thiserror`, logging frameworks, `itertools`, `bitflags`, `nalgebra`, statistics, `strsim`, locale detection, `tokio` (the assumed baseline), `tantivy` (performance, → Substitution catalog), connection pooling (`deadpool`/`bb8`, near §B14/§C8, pending verification), `hashring` and `http-cache` (weak adoption), Bloom filters (niche), UUID generation, HTML scraping, IP ranges beyond CIDR.

## §C12a. Reinventing infrastructure instead of an established subsystem

**The trap**: one level above §C12 — a missed *subsystem*. "Just write a file" or "just keep this in memory" gets the naive primitive, although the real requirement (survive a crash, survive a second instance) needs engineering that primitive lacks.

**Utility-level catalog membership gate applies identically** — a concrete input/scenario, not "the established option is more robust in general."

| Task | Hand-rolled shape | Input where it is silently wrong | Option (downloads) |
|---|---|---|---|
| Persistent key-value/document storage | `fs::write(path, json)` on every update, or an in-memory map flushed periodically | the silent failure is the **lost update**: concurrent writers race on read-modify-write with no error (→ §C2 TOCTOU). A kill mid-write leaves a truncated file, which at least fails to parse. If a single file stays the informed choice, follow the protocol below the table | `rusqlite` (94M, SQL) / `redb` (9.4M), `fjall` (1.4M) (pure KV). Not `sled` (14M): its README says "if reliability is your primary constraint, use SQLite. sled is beta", and its stable line is 0.34.7 from 2021 |
| In-process coordination state (cache, dedup set, rate limiter, pub/sub) with no external store | a `static`/`OnceLock` structure as the only source of truth | with more than one instance the replicas silently diverge: duplicate work, missed events, wrong rate limits | externalize it (`redis` (94M) is one option) when several instances are a stated requirement, not otherwise |

**If a single file stays**, every writer follows the whole protocol:
1. Take an **exclusive** lock on a separate, permanent lock file (`state.json.lock`) that is never replaced or deleted: `File::lock`, or `try_lock` with `WouldBlock` handled as "not acquired" (Rust 1.89). `lock_shared`/`try_lock_shared` do **not** serialize writers: two processes hold them at once and one update is lost.
2. Only then open and read `state.json`, and modify the value.
3. Write a temp file in the same directory, `sync_all` it, and replace the target with `tempfile::NamedTempFile::persist`. `persist` syncs neither the contents nor the directory; if the update must survive a power loss, also sync the directory where the platform supports it. On Unix the new file has mode 0600: if others read it, set the mode on the temp file before `persist`.
4. Release the lock.

BANNED: locking the data file that the protocol replaces. On Unix the lock belongs to the opened file, not to the path: after the rename a waiting writer gets the lock on the *old* file while another locks the new one, and both write. The lock may be advisory, so it binds only those who take it. A reader that needs one consistent snapshot needs no lock, because the replacement is atomic.

**REQUIRED**: same posture as §C12 — propose the named option (subject to §A1 verification and user approval) when one of these shapes is recognized; a user's informed zero-dependency or single-instance decision is not a defect, an undocumented one is.

🟡, escalate to 🔴 only where the specific instance is a stated durability or security guarantee (cross-reference §F1/§F2 documented-guarantee divergence when the project's own docs promise durability or consistency the hand-rolled version does not deliver).

---

## §E5. Work already done — *The cheapest computation is the one you did once and kept.*

- **Where it shows up**: `Regex::new(...)`, a parser, schema or template compiled inside the function that uses it; a derived value recomputed instead of cached; unbuffered I/O; a fresh buffer per serialized item; log fields formatted although the level is off; `Box<dyn Trait>` on a hot path with a closed type set; a `reqwest::Client`, `sqlx` pool or cloud-SDK client built per request (also a correctness bug, §B14); `rustls::ClientConfig` rebuilt per request (cost only: it owns no sockets).
- **The cheaper move**: compile-once values into `LazyLock`/`OnceLock` with an initializer that cannot panic (§A2); `BufReader`/`BufWriter`; reused serialization buffers; `tracing` fields instead of `format!`, or `if enabled!`; generics or an `enum` instead of `dyn` for a closed set.
- **Reusable record buffers**: `BufRead::lines()` allocates a `String` per line. When each record is consumed before the next, reuse one buffer with `read_line`, or `read_until` for bytes, and `clear()` it (`str::lines()` already borrows). Keep the semantics: both append and include the delimiter, so strip only LF/CRLF, not with `trim()`; process a final record without a newline; keep I/O and UTF-8 errors. On untrusted input bound the record while reading (§B7), with a deadline for streams, and distinguish real EOF from an exhausted `Read::take`: a capped prefix accepted as the last record is silent truncation. These APIs are synchronous (§B11).
- **Reuse beyond one buffer**: §E2 covers `clone_from`/`clone_into`, repeated growth/shrink and backing-storage retention; §E3 covers `sort_by_cached_key` when repeated key computation dominates. Their ownership, failure and memory trade-offs apply before treating a shorter hot loop as a win.
- **Leave it when**: the work is genuinely once-per-process already, the value changes every call, or the indirection keeps the design open and the path is cold.
- 🟡. Cross: §A2.
