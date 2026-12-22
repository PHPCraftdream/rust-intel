# Rust Intel — Data: strings, iterator traps, allocation and complexity

> Sphere §B28, §B29, §C4, §E2, §E3 of the **rust-intel** skill, group **Data**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `data-contracts.md`, `data-numeric-time.md`.
> **Tiers in this file:** §B28 🟡 · §B29 🟡 · §C4 🟡 · §E2 🟡/🟢 · §E3 🟡/🟢. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B28. UTF-8 and string-boundary hazards

**The trap**: string operations that are correct on ASCII and panic or corrupt on non-ASCII. Tests on `"hello"` are always green; the panic is deterministic on the first accented name, emoji, Cyrillic, or CJK character in production.

**BANNED**:
- `&s[a..b]` with computed indices without checking `s.is_char_boundary(_)` — it panics if an index lands inside a multi-byte UTF-8 character (`&"café"[0..4]` panics: 4 bytes, but the boundary is inside `é`).
- Conflating `s.len()` (a count of **bytes**) with a count of characters: `s.len()` for "take the first N characters", for display width, or for limits. `"café".len() == 5`, not 4.
- `to_lowercase()` / `to_uppercase()` for comparing protocol/ASCII tokens — these are full Unicode transformations and can change length (`ß` → `SS` under `to_uppercase`; Turkish `İ` → `i̇` under `to_lowercase`). For ASCII protocols use `eq_ignore_ascii_case` / `to_ascii_lowercase`.
- Decoding by cast: `bytes.iter().map(|&b| b as char).collect::<String>()` reads UTF-8 as Latin-1 (`"héllo"` → `hÃ©llo`). Use `String::from_utf8` and handle the error. `String::from_utf8_lossy` replaces invalid sequences with U+FFFD: only for text that is **displayed**, never for data that is written back, compared, hashed or used as a name (next bullet).
- **Forcing operating-system bytes through `String`.** File names, `argv`, environment values, files and pipes are *bytes* (on Windows, possibly ill-formed UTF-16). Three reflexes fail on the first non-UTF-8 input, and ASCII tests pass all three:
  1. **lossy** — `String::from_utf8_lossy`, `Path::to_string_lossy`, `display()` reused as data — silently corrupts what passes through (CVE-2026-35346, uutils `comm`).
  2. **strict + panic** — `path.to_str().unwrap()`, `String::from_utf8(b).expect(..)`, `OsString::into_string().unwrap()`, and `std::env::args()` / `env::vars()` themselves — a denial of service from a legal file name (CVE-2026-35348, uutils `sort --files0-from`).
  3. **strict + skip** — `.filter_map(|e| e.to_str())`, `into_string().ok()` — a listing, backup or scan omits exactly the items an attacker named that way.

  REQUIRED: keep `&[u8]` / `OsStr` / `OsString` / `Path` end to end; read through `env::args_os()` / `env::vars_os()` / `env::var_os`; write with `write_all` (on Unix `OsStrExt::as_bytes`), not `format!`. Convert to `str` only where text is needed, and there either reject with an error that names the item or mark the copy as lossy. Test every path that lists, copies or prints names with `OsStr::from_bytes(b"\xff")` (Unix only: gate the test with `cfg(unix)`).
- Splitting lines with `s.split('\n')` and comparing whole lines: on CRLF input every "line" ends in `'\r'`, so `line == "quit"` never matches. Use `str::lines()`, which strips `\r\n` (a `\r` at the very end without `\n` stays).
- Truncating a `String` at a byte length: `s.truncate(50)` panics if byte 50 lands inside a multi-byte UTF-8 character (it is a byte index, not a char count). Cut on a boundary instead: `&s[..s.floor_char_boundary(50)]` (stable since Rust 1.91). `s.get(..50)` is also `None` when `s` is shorter, so `unwrap_or(s)` on it can return the untruncated string.
- `c.is_numeric()` as "is a decimal digit": it accepts any Unicode number (`٣`, `½`), and `c.to_digit(10).unwrap()` then panics on them. Use `is_ascii_digit()`, or handle the `Option`.

**REQUIRED**:
- `s.get(a..b)` (returns `Option<&str>`, never panics) instead of `&s[a..b]` for computed bounds; `char_indices()` for iteration with byte positions; `chars().take(n)` for "the first N characters".
- For correct grapheme-boundary handling (emoji clusters, combining characters) use the `unicode-segmentation` crate (`graphemes(true)`); `chars()` alone splits on code points, not graphemes.
- Casing is three jobs. **(a) ASCII protocol tokens:** `eq_ignore_ascii_case` / `to_ascii_lowercase`. **(b) Unicode caseless matching** (comparison only): full case folding *plus* normalization, `NFD(casefold(NFD(s)))`; never store or display the folded form. **(c) Display: keep the user's casing**; `to_lowercase()`/`to_uppercase()` are lossy (`ß`→`SS`).

## §B29. Iterator and slice adapter traps

**The trap**: several common `std` adapters have silent, non-obvious semantics. Tests on equal-length, small or sorted inputs are green; production data hits the edge.

**Specifically dangerous patterns**:
- **`zip` silently truncates to the shorter side.** When equal lengths are part of the contract (headers and rows, keys and values), compare slice or `ExactSizeIterator` lengths first and return a typed error for untrusted input; `assert_eq!` / `itertools::zip_eq` are for programmer invariants. `zip_eq` notices a mismatch only when it runs past the shorter side, so `take`, `break` or `any`/`all` can stop before that.
- **`Vec::dedup` only removes *consecutive* duplicates.** On an unsorted vector it does **not** produce a set: `[1,2,1,1,3,3,2]` dedups to `[1,2,1,3,2]`. For set semantics, `sort` first (then `dedup`) or collect into a `HashSet`/`BTreeSet`.
- **`chunks(0)`, `windows(0)`, `step_by(0)` panic**; with a size from config or untrusted input that is a remote DoS. (Rust 1.99's `unconditional_panic` catches only a chunk/window size the compiler can prove is zero.)
- **`start()` / `end()` of a `RangeInclusive` after it has been iterated to the end are unspecified**, and Rust 1.99 changed the values they return. Save the bounds before the loop.
- **`collect` into a `HashMap`/`HashSet` silently collapses duplicates, and which one survives is not promised** ("all but one of the corresponding values will be dropped"). Today the last value per key wins in a `HashMap`, while `HashSet` keeps the **original element** (use `HashSet::replace` to replace). When first-wins or last-wins matters, write the loop (`for (k, v) in pairs { map.insert(k, v); }`). If the input was supposed to be unique, compare `len`.
- **`take_while` consumes the failing element**: after `it.by_ref().take_while(|l| !l.is_empty())` the delimiter is gone. To keep it use `peekable()` and `next_if()`.
- **Adapter order sets the index origin.** `lines.skip(1).enumerate()` numbers from 0 starting at the *second* line; `lines.enumerate().skip(1)` keeps the original indices starting at 1 — logic written against one and refactored to the other silently shifts (or drops) the header row.
- **`max_by_key` returns the *last* maximum, `min_by_key` the *first* minimum** (documented). "First item wins" on `max_by_key` picks another element on ties. Use `.rev()` before it, or a tie-break in the key.

**REQUIRED**:
- When equal lengths are required, validate them up front (slice / `ExactSizeIterator::len()`) and return an error for untrusted input. For iterators of unknown length pick a bounded check that runs before you rely on equality; a short-circuited `zip_eq` proves nothing.
- Treat any chunk/window/step size derived from input as untrusted: guard `> 0` before calling.
- When collecting key/value pairs that must be unique, verify uniqueness rather than letting `collect` coalesce silently.

**BANNED**:
- `Vec::dedup` where adjacency of duplicates is not a proven invariant — flag a `.dedup()` with no `sort`/grouping visibly preceding it, unless collapsing runs is the intent (it removes only *consecutive* duplicates, so on unsorted data it is not set-deduplication).
- A chunk/window/step size flowing from config or the network into `chunks` / `windows` / `step_by` without a `> 0` guard.

---

## §C4. Iterator and allocation discipline

**The trap**: unnecessary `clone()` on `Copy` types, materializing collections mid-chain with `collect::<Vec<_>>()` only to iterate again, `format!` in hot paths, treating `String` as the default string type everywhere.

**REQUIRED**:
- Profile before fixing *micro-costs* (an extra allocation, a `format!`, a redundant `clone`). This does **not** apply to the complexity items in BANNED below: an accidental O(n²) is fixed on sight. As defaults:
- Prefer `&str` and `&[T]` in function signatures over `String` and `Vec<T>`.
- Iterator chains stay lazy: avoid intermediate `.collect()` unless the next stage requires materialization.
- For hot paths, write to a `&mut impl io::Write` or `&mut String` via `write!`/`writeln!` rather than allocating with `format!`.
- `clone()` is fine when needed; report it **only when it is load-bearing or non-obvious** (a large clone, one that hides an ownership question, one on a hot or per-request path).

**BANNED**:
- `Vec::remove(0)` / `Vec::insert(0, _)` in a loop (each shifts the whole tail) and `Vec::contains` in a loop: O(n²). Small tests pass; production takes minutes. Use `VecDeque` for FIFO, `swap_remove` when order doesn't matter, a `HashSet` / `retain` for repeated `contains`.
- `{:?}` on `&[u8]` / `Vec<u8>` for hashes, checksums, IDs or wire frames prints `[222, 173, 190, 239]`, not hex. Use `hex::encode` or a `LowerHex` newtype. (*Secret* bytes are not logged at all, §B12.)
- Treating one `io::Read::read(&mut buf)` as filling `buf`, or one `Write::write(data)` as writing all of `data`: both may return `Ok(n)` with `n < len` without EOF. Local tests transfer everything in one call; production truncates or splices messages. Use `read_exact` / `write_all`, or loop. **`read_to_end` is not the remedy**: it reads until EOF without a limit, so a peer that never closes blocks it forever while the buffer grows (§B7). Use it only on bounded, trusted sources; otherwise use capped framing plus `read_exact`, or `Read::take(<explicit cap>)` with a deadline and over-limit handling.
- Dropping a `std::io::BufWriter` only tries to write out its own buffer, **ignores the error** and does not call `flush()` on the inner writer: on a full disk or a closed pipe the last bytes are lost silently, and bytes may stay stuck in a buffering layer below. Call `.flush()?` before the drop so that the error is seen; it only hands the bytes to the OS, so a file that must survive a crash also needs `get_ref().sync_all()?`. (`tokio::io::BufWriter` does not flush at all, `async-machinery.md` §B15b. A dropped `BufReader` only discards unread input.)

## §E2. Allocation that need not happen — *Cheap once, ruinous in a loop.*

- **Where it shows up**: `.clone()`/`.to_vec()`/`.to_string()` to dodge a borrow (§C5); `.collect::<Vec<_>>()` only to iterate once; a `Vec`/`String` of known size grown without `with_capacity`; `format!` where `write!`/`push_str` would write in place; returning `Vec`/`String` where `impl Iterator`/`&[T]`/`Cow<'_, str>` (§B1b) would do; a needless `Box`/`Arc`; a large struct passed by value.
- **The cheaper move**: borrow don't clone; take `&str`/`&[T]`, return `Cow` when ownership is conditional; pre-size with `with_capacity`/`reserve`; stream with iterators instead of materializing; reuse a scratch buffer (`clear()` + refill) across iterations and calls; `bytes::Bytes` for shared/zero-copy network buffers.
- **Ownership transfer from `&mut self`**: when the next stage needs a field and `self` does not, use `std::mem::take(&mut self.field)` (leaves `T::default()`), `std::mem::replace(&mut self.field, replacement)`, or `self.field.take()` for an `Option`, instead of a clone. A clone that keeps the original on failure is not interchangeable with a take (§B19). If borrowing suffices, borrow.
- **Cost and buffer reuse**: taking a `Vec` or `String` moves its buffer with its capacity, so refilling the emptied field allocates again. Reuse with in-place processing, `clear()` + refill, or `mem::swap` with a spare. For arbitrary `T`, `Default::default()` can allocate, work or panic. Measure the whole cycle (§E6).
- **Reuse the destination when a copy is required**: `dst.clone_from(&src)`, or `src.clone_into(&mut dst)` for a slice/`str`, can reuse capacity that `dst = src.clone()` throws away. The generic trait default promises no saving. If element cloning panics, an in-place copy leaves `dst` half-updated (§B19), while `src.clone()` fails before the assignment.
- **Keep useful capacity across growth cycles**: `reserve_exact(1)` before every `push`, or shrinking between batches, causes repeated reallocation. Grow normally or reserve a validated batch once; release an exceptional peak at a phase boundary. `shrink_to_fit` may reallocate and need not reduce RSS; `shrink_to(n)` is a lower bound. Measure retained memory too (§E6).
- **Zero-copy views retain the whole buffer**: a small, long-lived slice of a `bytes::Bytes` keeps the entire allocation alive. In a cache or queue (§B14) compare the useful bytes with the retained ones, and detach with `Bytes::copy_from_slice(view.as_ref())` when retention dominates (peak memory may rise first). Keep sharing for short-lived views.
- **Take capacities and the allocator from measurement, not from a guessed constant.** The right `with_capacity` is the observed peak of *that call site* on real workloads.
  - `captrack` (by this skill's maintainer; 0.1.x, MSRV 1.85) records it: use its named macros at the sites you care about (`tvec!("module/rows", 64)`, `tmap!`, `tstring!`, `tbytesmut!`, …), build with `features = ["telemetry"]`, and call `captrack::dump_capacity_stats("path.json")`. With the feature off each macro is the bare constructor.
  - `captrack-pgo` works on unmodified code: it instruments the workspace, runs tests and benches, and proposes `with_capacity(N)` from a percentile (`--cap-from p95|p99|max|…`), skipping sites with fewer than 10 observations, computed capacities, and values within 4× of the current one.
  - Caveats: length-based collections (`BTreeMap`, `DashMap`, `scc`) record `len()` at drop and undercount after shrinking; a percentile of a skewed benchmark is still a guess. `dhat` is the alternative.
  - The same holds for the allocator: only when a profile shows allocator time, measure `mimalloc` or `tikv-jemallocator` (both C-backed) as `#[global_allocator]` with the project's own benchmark, real thread count and target OS, before and after (§E6). Never switch on the strength of a README.
- **Leave it when**: it is one-shot on a cold path, the type is `Copy` or tiny, or removing the clone tangles lifetimes for no measured gain. `clippy::perf` flags obvious cases (`useless_vec`); `inefficient_to_string` is `pedantic`; `redundant_clone`/`needless_collect` are `nursery` and need an explicit `-W` (the Post-flight command enables `-W clippy::redundant_clone`).
- 🟢 + 🟡. Cross: §C5, §B1b. For the full lookup table of representation swaps, see the **Substitution catalog** below.

## §E3. Complexity that compounds — *An O(n²) invisible at n=10 is an outage at n=10⁴.*

- **Where it shows up**: `.contains()`/`.position()`/`Vec::remove(0)`/`insert(0, _)` inside a loop (§C4); a nested-loop join; rebuilding or re-sorting a collection every iteration; a `Vec` used for membership, front insertion or keyed lookup.
- **The cheaper move**: build a `HashSet`/`HashMap` once, then O(1) lookup; `VecDeque` for queues; `swap_remove` when order is free; `SmallVec`/`ArrayVec` for almost-always-tiny collections; `BTreeMap` for ordered iteration; a `match`, fixed array or `phf` for tiny static key sets; sort once.
- **Sparse map scans**: std `HashMap::iter`/`keys`/`values` visit empty buckets too, so a scan is O(capacity), not O(len), and a map that lost most entries after a burst stays slow. If scans dominate, shrink or rebuild once at a phase boundary, or keep a dense representation. Count the rebuild and later regrowth.
- **Select only the needed ranks**: for the best k of n (`0 < k < n`), `select_nth_unstable(k)` puts the k smallest in front; sort that prefix, with the same ordering, only if order matters — O(n + k log k). Handle `k == 0` and `k == n` separately, and reject or clamp `k > n` (index `n` panics). Selection mutates the input and is unstable: add a tie-breaker if membership or order among ties matters.
- **Cache expensive sort keys**: `sort_by_cached_key` computes each key at most once, with extra storage. Use it when key work (parsing, normalizing) dominates; for plain field access `sort_by_key` is better. The key function must be stable, non-panicking and independent of how often it is called; compute fallible keys beforehand. Equal keys keep their order.
- **Leave it when**: n is provably small and bounded (a 3-element config), or the path is cold. Algorithmic complexity is the one performance class worth fixing without a profiler — unlike micro-allocation, it does not wait for load to hurt.
- 🟡 (escalate to surface on a per-request path). Cross: §C4. Verify any new crate before adding — §A1. For the full lookup table of representation swaps, see the **Substitution catalog** below.

---

## Substitution catalog — a cheaper representation for the same job (Tier E appendix)

A write-time lookup table for §E2/§E3/§E4: when the code contains the left pattern, *propose* the right column under the gate in the third. Every row is 🟡 and subject to §E6: propose it when the path is hot or the change is free, never for an unmeasured win or at the price of a clear API. A new crate goes through §A1. In an audit, report a row only when it coincides with a real §E2/§E3/§E4 hazard on a hot path.

**Ownership & allocation** (§E2's domain):

| You wrote | Consider | Gate — when it pays / when to leave it |
|---|---|---|
| `.clone()` / `.to_string()` / `.to_vec()` to satisfy the borrow checker | `&T` / `&str` / `&[T]`; `Cow<'_, str>` when ownership is conditional | Always worth a look (§C5); leave when the type is `Copy`/tiny or the path is cold |
| Cloning a field only to transfer ownership from `&mut self` | `mem::take`; `Option::take`; `mem::replace` for an explicit replacement | Source may be emptied/replaced; preserve snapshot and failure guarantees (§B19); account for replacement cost and buffer reuse (§E2) |
| Repeatedly assigning a fresh clone into an existing owned buffer | `clone_from`; borrowed slice/`str` → `clone_into` | Reuse-capable implementation and useful destination capacity; preserve panic guarantees (§E2/§B19) |
| Repeated exact reservation or shrinking between refills | Amortized growth; reserve a batch once; reclaim exceptional capacity at phase boundaries | Balance churn against retained memory; `shrink_to` is not a capacity ceiling (§E2) |
| `Vec::new()` / `HashMap::new()` / `with_capacity(<guessed constant>)` at a hot allocation site | `with_capacity(N)` from the site's measured p95/p99 — `captrack` (`tvec!`/`tmap!` + `telemetry`), `captrack-pgo`, or `dhat` | Hot, allocation-dominated site with ≥ 10 observations; length-based collections undercount a shrunk peak; leave cold sites alone (§E6) |
| Allocation-heavy multi-threaded process on the default allocator, with the profile showing allocator time | A process-wide `#[global_allocator]`: `mimalloc` / `tikv-jemallocator` (C-backed) | Allocator cost is in the profile, not assumed; measure on the real thread count and target OS — see §E2; new dep → §A1 |
| Cloning a large immutable value into many tasks/threads | `Arc<T>` (also `Arc<str>`, `Arc<[T]>`) — clone becomes a refcount bump | Value is immutable after construction; if it mutates, that's §A2/§E4 territory, not this row |
| Copying byte buffers between pipeline stages | `bytes::Bytes` / `BytesMut` — refcounted zero-copy slicing | Multi-stage byte pipelines (network, framing); check backing-storage retention for long-lived fragments (§E2) |
| Caching a small `Bytes` slice of a much larger heap allocation | A detached fragment via `Bytes::copy_from_slice` | Useful only when releasing other owners makes the large allocation reclaimable (§E2/§B14) |
| `BufRead::lines()` producing owned strings that are consumed immediately | Reused `String` + `clear()` / `read_line`; bytes → `read_until` | Preserve delimiter, UTF-8, EOF/error and size-limit semantics; `str::lines()` already borrows (§E5) |
| Millions of short heap `String`s (ids, tags, tokens) | `compact_str` / `smol_str` — inline small-string optimization | Profile shows string-alloc churn; new dep → §A1 |
| A `Vec<T>` field that almost always holds ≤ N small items | `smallvec::SmallVec<[T; N]>` (inline until spill); `arrayvec` for stack-only; `tinyvec` when a 100%-safe dep matters | Hot, allocation-dominated, N genuinely small; otherwise it bloats the struct |
| `format!` in a hot loop (map keys, log lines, numbers) | `write!` into a reused buffer; `itoa`/`ryu` for hot int/float → string (integers: std's `{integer}::format_into` + `core::fmt::NumBuffer`, Rust 1.98) | Hot serialization paths; keep `format!` everywhere cold |

**Lookup & complexity** (§E3's domain):

| You wrote | Consider | Gate — when it pays / when to leave it |
|---|---|---|
| `vec.contains(x)` / `.position()` inside a loop | Hoist into a `HashSet`/`HashMap` once → O(1) per probe | n can grow; leave for tiny bounded n (a 3-element config) |
| `Vec::remove(0)` / `insert(0, _)` | `VecDeque` (`push_front`/`pop_front` are O(1)); `swap_remove` when order is free | Queue-shaped access (§C4) |
| Re-sorting per iteration; repeated min/max extraction | Sort once outside the loop; `BinaryHeap` for repeated extract-min/max | — |
| Full sort just to retain a small best-k subset | `select_nth_unstable` + optional prefix sort | Input mutation, tie policy and k boundaries must fit (§E3) |
| Recomputing an expensive key during sorting | `sort_by_cached_key` | Stable, non-panicking, side-effect-free key; saved computation outweighs temporary storage (§E3/§E5) |
| Frequent scans of a `HashMap` whose capacity greatly exceeds its length | Phase-boundary shrink/rebuild, or dense iteration storage | Current std scans cost O(capacity); amortize rebuild/regrowth and preserve map semantics (§E3) |
| `HashMap<usize, T>` with dense, small integer keys | Index a `Vec<T>` / `Vec<Option<T>>` directly; `slab`/`slotmap` when slots are reused and keys must stay stable | Keys dense (0..n); sparse ids → keep the map |
| `HashSet<usize>` membership over dense integer ids | A bitset (`fixedbitset` / `bitvec`) — 1 bit per id, cache-friendly | Dense universe; sparse → keep the set |
| Dispatch over a small fixed string/key set | `match` on the literal, a const array, or `phf` (compile-time perfect hash) | Keys known at compile time |
| A tiny *dynamic* map (N ≲ 32 small entries — a heuristic) on a hot path | `Vec<(K, V)>` with linear scan | Often beats hashing at that size, but the crossover is **workload-dependent**: measure your own keys (§E6), and again if N can grow |
| Keyed lookup *plus* ordered iteration / range queries / repeated min-max | `BTreeMap`/`BTreeSet` — cache-friendly B-tree, `range()` for free | You actually use the ordering; for pure point lookups the hash map wins |
| Output, serde snapshot, or a test depends on map iteration order | `indexmap::IndexMap`/`IndexSet` — insertion order | Deterministic iteration wanted by design; std `HashMap`'s order is random per process, so a test that depends on it is a §D1 flake |
| Hand-rolled byte scanning | `memchr` / `memmem` — SIMD-accelerated search | Hot parsing loops; note std's `str::find` already uses these internally for common cases |

**Keys & hashing** (§E4/§B16's domain — the trust boundary rules there are canonical):

| You wrote | Consider | Gate — when it pays / when to leave it |
|---|---|---|
| Default `HashMap` (SipHash) on a hot path, keys you control | `rustc_hash::FxHashMap` for integer/tiny keys; `foldhash` for strings/medium keys (hashbrown's default since 0.15; `fast` and `quality` profiles); `ahash` (AES-NI) | **Trusted keys only** for `FxHashMap` and `fnv`, which have no seed (§B16). `ahash` and `foldhash` randomize their seed by default; the ban targets a **fixed** seed. Their claims differ: `ahash` documents its default as DoS-resistant, `foldhash` claims only *minimal* resistance and excludes an adaptive attacker on a long-running service (§B16). Skip `fnv` (slower than Fx nearly everywhere); `gxhash`/`wyhash` are niche, behind §A1 + a target-CPU check (`gxhash` hard-requires AES intrinsics). The ranking is **workload-dependent**: benchmark your own keys (§E6) |
| `map.get(&key.to_string())` with a `&str` already in hand | `map.get(key)` — `Borrow<str>` makes the allocation pointless | Always for `String` keys; a custom key needs a lawful `Borrow` (§B16) |
| `contains_key` + `insert` pair | The `entry()` API — one hash lookup instead of two, and check-then-act atomicity per §B13 | When the key is `Copy` or already owned; with a borrowed key and mostly hits, `get` first and call `entry(key.to_owned())` only on a miss (not a plain `insert`, which on a concurrent map is a race). Synchronous only — §B2's shard-guard rule if an `.await` follows |

**Concurrent maps — pick by access shape** (§E4's domain; §B2's guard-across-`.await` rule applies to *every* guard-returning API here):

| Access shape | Consider | Gate — when it pays / when to leave it |
|---|---|---|
| Moderate mixed read/write from many threads | `dashmap::DashMap`/`DashSet` — N shards × `RwLock` over hashbrown | The de-facto standard; degrades under hot-key contention. A `Ref` held across `.await` deadlocks **on a conflicting access to the same shard** meanwhile, not on every access to another key (§B2) |
| Read-heavy, high concurrency — especially async | `scc::HashMap`/`HashIndex` — per-bucket locking, honest `*_async` methods, no stop-the-world resize; `papaya`/`flurry` for fully lock-free reads | `papaya` (2024+) is newer — §A1 verify it and the maintenance state of `flurry`, and measure against `dashmap` on *your* access shape before switching |
| Reads ≫ writes, snapshot staleness acceptable | `arc_swap::ArcSwap<HashMap>` — swap the whole snapshot; `evmap`/left-right — readers never block | The gate is the **consistency model**: writes become visible on publish, not immediately. State that in a comment |
| Ordered iteration / range queries under concurrency | `crossbeam-skiplist` (`SkipMap`) / `scc::TreeIndex` | Ordered + concurrent without a global lock; single-threaded ordered → plain `BTreeMap` |
| A single global `Mutex<HashMap<…>>` bottleneck | First ask §A2/§E4: does the data shard per key? is it read-mostly? | A concurrent map on the wrong ownership shape just moves the queue |

**When NOT to substitute**: the profile is silent and the path is cold; the swap adds a dependency for an unmeasured win; the type is part of a public API (§C1, a semver event); or the faster structure loses a property the code relies on (ordering, stable addresses, deterministic iteration). The catalog says *what to reach for*, the profiler *whether to bother* (§E6).
