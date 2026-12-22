# Rust Intel — Concurrency: check-then-act races and iterator invalidation

> Sphere §B13, §B19 of the **rust-intel** skill, group **Concurrency**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `concurrency-locks-state.md`, `concurrency-channels.md`.
> **Tiers in this file:** §B13 🔴 (Relaxed-publish only; rest of body is 🟡) · §B19 🟡. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B13. Check-then-act races in concurrent collections (TOCTOU)

**The trap**: LLMs port single-threaded patterns from Python/JS/Java into multi-threaded Rust. The canonical example is the "lazy cache":

```rust
// BANNED — race between contains_key and insert
if !cache.contains_key(&key) {
    let value = expensive_fetch(&key).await;
    cache.insert(key, value);
}
```

A single caller makes this look correct. Concurrent callers all observe absence before any result is inserted — including async tasks on **one OS thread** that interleave at the await — so the map ends with one entry while the computation ran several times. It is a coordination race, not a data race. Counters, conditional updates and lazy-init flags have the same hazard.

**Why this happens**: thread count is mistaken for non-interleaving. Cooperative scheduling, callbacks and reentrancy can separate the check from the act even without parallel execution. Trace where another caller can run, not just which thread owns the event loop.

**Prompt triggers**: "cache", "memoize", "lazy initialization", "ensure exactly one X", "deduplicate", "if not exists, create".

**BANNED**:
- Split check/act calls such as `if !map.contains_key(k) { map.insert(k, v); }` when another caller can intervene: a concurrent map, separate lock/`RefCell` borrows, an await, or reentrant code. A plain `HashMap` under `&mut self`, or one exclusive guard held across both calls, has no such window; `.entry()` is then only clearer. A shared read guard around an internally mutable map does not exclude other mutators. Prove the exclusion interval, not the presence of a lock.
- `if map.contains_key(k) { let v = map.get(k).unwrap(); ... }` on an interleavable map — another caller can remove the entry between check and get, making `.unwrap()` panic.
- Treating separate operations on a concurrent collection as one atomic change without a protocol that actually provides that guarantee.
- `let x = *counter.lock().unwrap(); *counter.lock().unwrap() = x + 1;` — read and write are separate critical sections, a thread can interleave.
- `if Arc::strong_count(&arc) == 1 { ... unique-owner logic ... }` without a protocol that prevents ownership changes in between. Use `Arc::into_inner` or `Arc::try_unwrap`. `into_inner` guarantees that exactly one caller gets the value only if **every strong clone is consumed through `into_inner`**; otherwise all calls can return `None`. `try_unwrap(...).ok()` lacks even that: discarded `Err` handles can race to drop the value.
- `Ordering::Relaxed` on an atomic that *publishes* data (write the payload, then `flag.store(true, Relaxed)`; the reader does `flag.load(Relaxed)`, then reads the payload). `Relaxed` creates **no happens-before** edge, so the reader may see the flag before the payload. x86 usually hides it; ARM/AArch64 does not. Use `Release` on the store and `Acquire` on the load (`AcqRel`/`SeqCst` for read-modify-write). (A `static mut` incremented from several threads is §B18 in `unsafe-sync-memory.md`.)
- **The database twin: a `SELECT` whose result guards a later `UPDATE`/`INSERT` on the same row.** `SELECT balance` → check in Rust → `UPDATE … SET balance = $new`: two transactions both read 100, both write 20, and one update is lost with no error. `pool.begin()` **does not fix it**: under the default `READ COMMITTED` the second still reads the value from before the first's update. The same family: select-then-insert racing for a "unique" row, and raw `BEGIN`/`COMMIT` executed on a `Pool`, whose statements may use different connections, so the "transaction" spans nothing (§B4).

**REQUIRED**:
- For a synchronous "insert if absent": `map.entry(key).or_insert_with(|| compute_value())` — never hold this guard across `.await` (§B2). On `std::collections::HashMap` atomicity comes from the `&mut self` borrow; on `dashmap::DashMap`, `entry` holds the shard lock across check and act, and **the closure runs under that lock**: it must be short and must not touch the same map (a self-deadlock when both keys share a shard, so tests may pass). For slow or recursive work store a per-key once-cell (§B2).
- For an **async** compute under concurrent load, `or_insert_with` cannot help: its closure cannot `.await`. Store a once-cell per key: `let slot = map.entry(key).or_insert_with(|| Arc::new(tokio::sync::OnceCell::new())).clone();` then `slot.get_or_init(|| async { expensive_fetch().await }).await`.
  - **The guarantee is one active initializer at a time and one stored result, not "runs exactly once".** If the initializer is cancelled or panics, tokio lets a waiting caller start another attempt, so a side effect made before that point can happen twice. `tokio::spawn` + awaiting the `JoinHandle` does not close the gap: the first spawned task keeps running while a new attempt starts.
  - **A lock or a durable `running`/`done` row is coordination, not exactly-once.** A process that charges the card and dies before writing `done` charges again on retry. A non-idempotent external effect needs a **provider-side idempotency key** (e.g. Stripe's `Idempotency-Key`), or the effect and its record in **one transaction**.
  - **Registry lifetime and capacity.** Do not evict an entry while any requester can still start or continue initializing it — including one that holds the cell **before the first initializer starts**, or a waiter after a cancellation. A lease taken atomically with the lookup and held to completion works. A completed cell may be evicted if it cannot restart and recomputation is allowed. Bound **all** entries, pinned ones included; when full, reject new keys or let a **bounded** number of requests wait (§B14) — also when every slot is pinned and nothing can be evicted. Test eviction before and during initialization with a per-key invocation counter, and admission with every slot pinned.
- For `DashMap`: `dashmap::DashMap::entry(key).or_insert_with(...)`.
- For counters where wrapping is acceptable (statistics, tallies): `AtomicUsize::fetch_add(1, Ordering::Relaxed)`, not lock-load-add-store. `fetch_add` **always wraps**, in debug builds too. For a counter that must never wrap (IDs, sequence numbers) use `try_update` (stable since Rust 1.95; before that the same method is `fetch_update`, deprecated since 1.99) with a `checked_add` inside, or a wider type (`AtomicU64`). For a **gauge of live work**, decrement in an RAII drop guard, so that every increment has exactly one decrement (consequences and other fixes in §B26). A cumulative counter or ID sequence is never decremented.
- For "compare and swap" patterns: `Atomic*::compare_exchange` or `Atomic*::try_update` (`fetch_update` before Rust 1.95).
- For ordered iteration of map keys, use `BTreeMap` (sorted by key) or collect to `Vec` and `sort_by`. `HashMap::iter` order differs between map instances, even with equal contents in one process, and can change on a rehash; relying on it makes tests flake.
- `Relaxed` is correct only for standalone counters that publish no other memory. As soon as the atomic gates other data, use `Acquire`/`Release`. Don't blanket-`SeqCst` to "be safe": it hides the wrong mental model and costs a fence. Reason about the happens-before edge, and model-check multi-atomic code with `loom` (not a full proof, §D3).
- For a guarded row update, put the predicate **into one SQL statement**: `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`, then require `rows_affected() == 1`. For a multi-statement read-modify-write: `SELECT … FOR UPDATE` inside `pool.begin()`, with **every** statement through the `Transaction` handle (`tx` or `&mut *tx`), never the `Pool`; or a `version` column (`UPDATE … WHERE id = $1 AND version = $v`; on 0 rows retry the whole read-modify-write). For create-if-absent: a `UNIQUE` constraint or index on the key **and** `INSERT … ON CONFLICT (key) DO NOTHING` / `DO UPDATE`; without the constraint nothing conflicts and duplicates are inserted. When several statements must see one snapshot: `SERIALIZABLE` isolation with a retry of the **whole transaction** on SQLSTATE `40001`, which `COMMIT` can return too. Transaction Drop/commit discipline is §B4.

**Detection**: neither the type checker nor tests show this; recognize it while writing. Two consecutive operations on a shared collection are a candidate. (The TOCTOU patterns here are 🟡; only the `Relaxed`-publish data race is 🔴.)

## §B19. Iterator invalidation through indirection

**The trap**: the borrow checker prevents structural mutation while element borrows are live. With `RefCell` a conflict becomes a panic; with raw pointers, memory unsafety. Index-based loops are safe Rust and can still visit the wrong items, if their bound or indices do not match the algorithm.

**BANNED**:
- Iterating `vec.iter()` (or `borrow.iter()`) while pushing/removing through a `RefCell<Vec<T>>` borrow on the same vector inside the loop body — this doesn't dangle (safe `RefCell` can't produce that): the `borrow_mut()` panics with `BorrowMutError` the instant it runs while the iterating `Ref` is still alive.
- `for i in 0..vec.len()` as a complete traversal **when newly appended work must also be visited**: the range captures the initial length, so a BFS/DFS stops before the discovered children. A deliberate pass over the original elements or one BFS layer is valid. Conversely, `while i < vec.len()` never ends if each step appends one element.
- Taking a field out to process and put back **when an exit can break the object's contract**. `mem::take` leaves `T::default()`, `Option::take` leaves `None`, `mem::replace` the replacement; an early `return`, `?`, panic or cancellation (§B3) before the put-back leaves it visible. An intentional handoff or reset is fine when it is part of the contract (§E2). A drop guard can restore only what it still holds — not a value moved into a consuming transform — and putting back a half-modified value is not a rollback (nor is a transform that takes `&mut T`). If failure must leave the original unchanged, keep a copy or use a real undo design.

**REQUIRED**:
- For BFS use current/next layers or a FIFO `VecDeque` (`pop_front` / `push_back`); for DFS a LIFO `Vec` (`push` / `pop`) that preserves the required child order. State the visited/cycle policy for a graph; swapping FIFO and LIFO changes the traversal.
- If the contract needs pre-mutation contents, preserve an appropriate snapshot or separate input/output; clone a whole collection only when that snapshot is actually required. Safe indexing does not become undefined behavior merely because the traversal logic is wrong.
- Choose the bound by contract: the initial length for a pass over the original elements (valid for append-only mutation); a growing worklist or a rechecked length only when new work belongs in the pass, with a termination argument and resource bounds (§B7/§B14). Insertions and removals shift indices, and rechecking `len()` does not fix that: use a queue, stable identifiers, or `retain_mut`.
