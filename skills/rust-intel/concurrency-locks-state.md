# Rust Intel — Concurrency: smart pointers, lock order, RefCell panics, contention

> Sphere §A2, §B9, §B10, §B17, §E4 of the **rust-intel** skill, group **Concurrency**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `concurrency-races.md`, `concurrency-channels.md`.
> **Tiers in this file:** §A2 🟡 · §B9 🟡 · §B10 🟡 · §B17 🟡 · §E4 🟡/🟢. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §A2. Smart pointer misuse (reflexive `Arc<Mutex<T>>`)

**The trap**: this is Tier A because the LLM reaches for `Arc<Mutex<T>>` *in response to a compile error* ("needs to be Send, shared, mutable"), and the result compiles and passes tests. The surviving defect is **structural**: needless contention, the wrong concurrency model, and a costly refactor when the read/write ratio later argues for `Arc<RwLock<T>>`, `arc-swap` or `Arc::make_mut`. The reverse — `Rc<RefCell<T>>` chosen for local mutability and later forced across threads — is the same trap.

**REQUIRED**:
- `Arc` only when ownership is genuinely shared across threads or async tasks. Single-owner sharing → `&` or `&mut`.
- Choose a mutex for the required access/coordination contract, not merely for explicit writes. Cross-thread `Arc<T>` needs the appropriate `T: Send + Sync` bounds; `Arc<Mutex<T>>` can safely share a `T: Send` that is not `Sync`. Read-only use alone does not make an arbitrary `T` shareable without the lock.
- For shared data that is **mostly read, occasionally swapped wholesale**, prefer `arc_swap::ArcSwap<T>` or rebuild-then-`Arc::new`-and-swap, not `RwLock`.
- For **copy-on-write on an `Arc` that usually has one owner**, use `Arc::make_mut(&mut arc) -> &mut T`: it clones only if `strong_count > 1`. If the `Arc` is unique but has live `Weak`s, they are **dissociated** (`upgrade()` returns `None`) without a clone. `Rc::make_mut` is the single-thread analog; for borrow-or-own returns use `std::borrow::Cow`.
- Determine the scheduling boundary: `tokio::spawn` requires a `Send` future; local execution may hold `Rc`/`RefCell` across awaits, though cooperative and reentrant races remain (§B13). Moving one owned `T: Send` to another thread needs neither `Arc` nor a lock (even a `Cell<T>` can move). Use `Arc` only for shared ownership, synchronization only for shared access.
- Don't box a small `Sized` scalar (≤ 2 × pointer size: `i64`, `Option<u32>`, a small enum) for its own sake. Good reasons to box one: a recursive type (`struct Node { next: Option<Box<Node>> }`), a stable address (`Pin<Box<T>>`, self-referential futures), or `Box<dyn Trait>`.

**BANNED**:
- Keeping `Arc<Mutex<T>>` solely for reads when a lock-free shared representation satisfies both the type's thread-safety bounds and the coordination contract. Do not remove a needed lock from a `!Sync` type, or remove serialization of other required effects, merely because no write to `T` is visible.
- `Arc<RwLock<T>>` for write-heavy workloads. Profile first; `Mutex` is often faster.
- Cloning the inner `T` via `(*arc).clone()` when `Arc::make_mut` would be both cheaper (on the unique-owner path) and clearer.
- `Box::leak(Box::new(...))` to obtain a `&'static` for a global. It is an intentional, unrecoverable leak that grows on every re-init path (config hot-reload, repeated bootstrap, per-test setup). Use `OnceLock` (stable 1.70) / `LazyLock` (stable 1.80) for lazily-initialized globals.
- A `LazyLock::new(|| …)` init closure that can panic (reads env/file/network and `.unwrap()`s) **poisons the cell unrecoverably**: every later access panics (`LazyLock instance has previously been poisoned`), not just the first. Don't panic in lazy init — validate fallibly before, or store a `Result` and handle it at each access.
- A panicking `OnceLock::get_or_init` closure leaves the cell **uninitialized**: the panic reaches that caller, and the next `get_or_init` retries (a bare `get()` just returns `None`). So a flaky initializer re-runs until it succeeds — a hazard, but also a way to recover that a poisoned `LazyLock` does not have.
- `RefCell<T>` for a `Copy` (or replace-whole) interior where `Cell<T>` would do. `Cell` has no runtime borrow flag and so cannot trigger the §B17 `BorrowMutError` panic; reach for `RefCell` only when you need `&`/`&mut` into the interior.

## §B9. Lock ordering and ABBA deadlock

**The trap**: `f1` locks A then B, `f2` locks B then A. Single-threaded tests pass; in production thread 1 holds A waiting for B while thread 2 holds B waiting for A, forever.

**Why this happens**: LLMs treat lock acquisition as a local concern. The deadlock is a global property of the program's lock graph, invisible from any single function. No lint detects it.

**Prompt triggers**: "synchronize access to two shared resources", "lock the cache and the queue", "update state and metrics atomically", anything involving two `Arc<Mutex<_>>` in the same operation.

**REQUIRED**:
- For any code path that acquires more than one lock, **document the lock acquisition order** as a doc comment at the top of the module or function. State it in a comment LLM-readable enough that future generations of this file maintain it.
- Use a consistent lock ordering across the entire crate. Common conventions: alphabetical by name, by declaration order in the struct, by a numeric rank field.
- Prefer fine-grained immutable data + message passing (`mpsc`, `oneshot`) over multi-lock critical sections when possible.
- When two locks must be held, take them **in the documented order, every time, without exception**.
- For async code, choose by one test: **does the guard cross an `.await`?** No, and the section is short and does not block — `std::sync::Mutex` ("ok and often preferred", per Tokio's docs). Yes — `tokio::sync::Mutex`, which costs more and exists for that case (§B2). Neither detects deadlocks: `tokio-console` shows which tasks wait for a lock, not which one holds it. For sync sections **on `parking_lot` locks** call `parking_lot::deadlock::check_deadlock()` periodically from a background thread; it does not see `std` or tokio locks (cargo feature `deadlock_detection`; the report is destructive — reported threads stay blocked, so restart the process — and waits with a deadline are never reported); for async sections audit the documented lock order.
- Wait on a `Condvar` in a loop, never `if !ready { guard = cv.wait(guard).unwrap(); }`: `wait` can return with the predicate false for two reasons: a **spurious wakeup** (documented), and, after `notify_all`, another waiter that reacquired the mutex first and consumed the resource. Loop: `while !ready { guard = cv.wait(guard).unwrap(); }`, or `let guard = cv.wait_while(guard, |s| !s.ready).unwrap();`. No notification is lost between check and wait as long as the notifier changes the predicate under the same mutex: `wait` unlocks and starts waiting atomically.

**BANNED**:
- Calling code under multiple guards without proving its lock/reentrancy behavior compatible with the global order. Audit transitive calls and callbacks; a known lock-free helper over the guarded values is not banned merely because it is a function call.
- Acquiring a second lock while holding the first if the second one's acquisition can block on async work or I/O.
- **A lock or `RefCell` guard created in the scrutinee of `while let` / `match` / `for` / `if let`** when the body does real work or touches the same lock. The temporary lives to the end of the whole statement in **every** edition (2024 changed only `if let … else`, §B4a). `while let Ok(job) = rx.lock().unwrap().recv() { job(); }` holds the mutex while the job runs, so N workers execute one job at a time. `match map.lock().unwrap().get(&k) { Some(_) => { map.lock().unwrap().insert(k, v); } … }` self-deadlocks on a `std`/tokio mutex and panics with `BorrowMutError` on a `RefCell`. Tests stay green, and `clippy::significant_drop_in_scrutinee` is `nursery`, off by default. REQUIRED: take the value out in a plain `let` first (`let job = rx.lock().unwrap().recv(); match job { … }`), or bind the guard in an inner block.
- Reflexive `try_lock` to escape a suspected deadlock you have not diagnosed: it hides the design problem. `try_lock` with backoff and a documented retry policy is a legitimate design.
- **`std::thread::scope` (stable 1.63) — the sync mirror of §B21**: it *joins* every child at the closing brace. (a) A child waiting for something the parent releases only *after* the scope deadlocks that brace; lock-graph analysis does not see it. (b) A child's panic **re-panics in the parent** at the implicit join, with a generic message (`a scoped thread panicked`) and without the original payload. Code inside the closure still runs to the end; code **after** the `scope(...)` call does not. REQUIRED: make every child able to finish before the brace (close the channel, drop the sender, signal cancellation *inside* the scope), and `.join()` each `ScopedJoinHandle` and inspect its `Result` when you need the payload or when cleanup must run regardless. 🟡.

**Detection**: add `tokio-console` for runtime visibility, or, if the locks are `parking_lot`'s, its `parking_lot::deadlock` detection in dev builds (gated behind `parking_lot`'s `deadlock_detection` feature). Note each double-lock site inline (at write time).

## §B10. Reference cycles in `Rc`/`Arc` graphs

**The trap**: LLMs build parent-child graphs with `Rc<RefCell<Node>>` (or `Arc<Mutex<Node>>`) and make *both* directions strong references. The cycle is never freed. Tests pass because insert, traverse and lookup work; RSS climbs until an OOM in production.

**Why this happens**: LLM training corpus has plenty of "graph in Rust" examples, but the `Weak` pattern is underrepresented. The model defaults to symmetric strong references.

**Prompt triggers**: "build a tree with parent links", "graph data structure", "linked list with previous pointer", "DOM-like structure", "scene graph", any bidirectional ownership.

**BANNED**:
- `Rc<RefCell<T>>` or `Arc<Mutex<T>>` on both sides of a bidirectional reference.
- "Parent owns children, children own parent" patterns.

**REQUIRED**:
- One direction is `Rc<T>` (or `Arc<T>`), the other is `Weak<T>`. Convention: parent owns children with `Rc`, children point to parent with `Weak`.
- For any graph structure with cycles, prefer arena-style storage: `Vec<Node>` + `NodeId(usize)` indices. No reference cycles possible, no `RefCell` overhead, better cache locality. Crates: `slotmap`, `id-arena`, `petgraph`.
- Handle `Weak::upgrade() == None` according to the relationship's contract: optional links may be absent; a promised-live parent may require an invariant error. None does not prove that the payload's destructor ran — an empty Weak or dissociation by `Arc::make_mut`/`Rc::make_mut` can also explain it (§A2).

**Detection**: profile with `heaptrack` or `valgrind --tool=massif` for steady-state memory growth. In dev builds, periodically print `Rc::strong_count(&node)` for representative nodes.

## §B17. `RefCell` / `Mutex` runtime borrow panics

§A2 covers the thread-safety dimension of choosing smart pointers; this category covers the **single-threaded** reentrant-borrow hazard that `Rc<RefCell<T>>` introduces even when threading is not involved.

**The trap**: `RefCell` checks borrows at run time and panics. The LLM writes call patterns that *can* reach a second `borrow_mut()` while the first is live, and the tests never exercise that path: it panics in production when a callback or trait dispatch reenters the cell. `tokio::sync::Mutex` does not panic on reentrance, it *deadlocks* — the second `.lock().await` waits for a guard the same task holds.

**BANNED**:
- `Rc<RefCell<T>>` or `Arc<RefCell<T>>` for shared mutable state reached through nested callbacks, closures or trait objects whose call graph is not statically obvious. (`Arc<RefCell<T>>` is `!Send` + `!Sync` and fails to compile only when sent across threads. `Arc<Mutex<T>>` used the same way has the same defect, as a deadlock.)
- `cell.borrow_mut()` inside a scope that later calls into code (closure, trait method, observer notification, callback registration) that can re-enter the same `RefCell`. Even if the test path doesn't exercise the reentrance, the structural risk is there.
- Holding a `tokio::sync::MutexGuard` across an `.await` that ends up calling back into the same `Mutex` — guaranteed deadlock.
- **A second read on an `RwLock` you may already hold a read on, through a non-obvious call graph** (🟡). It deadlocks as soon as a writer waits between the two reads: the second `.read()` queues behind the writer, which waits for the first. `std::sync::RwLock`'s policy is *unspecified* ("dependent on the underlying operating system's implementation"), so it can pass on a dev machine and hang in production; `tokio::sync::RwLock` is documented write-preferring, so it **always** deadlocks; `parking_lot::RwLock` can hang too (0.13 moved recursive reads to `RecursiveRwLock`, and dropped automatic eventual fairness — use `unlock_fair` where you relied on it). One lock is enough, and the std flavor needs no `.await`. BANNED: such a second read through a helper, trait method or callback. REQUIRED: document "no method reachable while a read guard is live re-reads this lock"; drop the guard before the call, or pass the data down. `RwLock` itself is not banned.

**REQUIRED**:
- For sync interior mutability accessed in tree traversal, observer notification, or callback chains, use `try_borrow_mut()` and handle `BorrowMutError` instead of unconditional `borrow_mut()`. The error path becomes a real recovery path, not a panic.
- Document the borrow-disjointness invariant at the *type* level: newtype with private field, public methods that guarantee non-overlapping borrows by construction. The invariant becomes a comment on the newtype, not a hope.
- For `tokio::sync::Mutex`, document a lock-acquisition order per §B9 — including "no method on this type calls back into self via another lock acquisition".
- **`std::sync::Mutex` poisoning is a diagnostic signal, never a soundness guarantee.** Policy and the `clear_poison()` recipe are in §B2 (`async-locks-cancel.md`). std warns that "even unpoisoned mutexes need to be handled with care" and that `unsafe` code "cannot rely on poisoning for soundness"; `parking_lot::Mutex` does not poison at all. Never turn a poison signal into silent continuation.

## §E4. Contention that serializes — *A lock is a queue; under load, the queue is your latency.*

- **Where it shows up**: reflexive `Arc<Mutex<T>>` (§A2) over data that is read-mostly, swapped wholesale, or never shared mutably; a critical section spanning I/O, allocation or `format!` (§B2); one global lock where work shards by key; a lock inside a hot loop; two atomics (or a lock and its payload) on one cache line (false sharing).
- **The cheaper move**: an atomic for a counter or flag (§B13); `arc_swap::ArcSwap` or `Arc<T>` + rebuild-and-swap for read-mostly config; `RwLock` only when reads truly dominate and the section is non-trivial (mind reentrant reads, §B17); sharding by hash; a channel that hands ownership to one owner. Shrink critical sections to "read a few fields, clone what's needed, drop the guard." Pad hot independent atomics with `crossbeam_utils::CachePadded`.
- **Hasher by trust boundary**: the default `HashMap` hasher (SipHash-1-3, randomly seeded) resists DoS but is slow. For internal, trusted keys on a hot path use `rustc_hash::FxHashMap`, `foldhash` or `ahash`. For attacker-influenced keys a fixed-seed fast hasher reopens HashDoS (§B16). Decide by trust, not by benchmark.
- **Leave it when**: contention is unmeasured and the lock is held briefly on a cold path — a `Mutex` is often faster than an `RwLock` and clearer than a lock-free scheme.
- 🟡. Cross: §A2, §B2, §B13, §B16. Verify any new crate before adding — §A1. The concurrent-map selection table (sharded / lock-free-read / read-copy families) and the hasher ladder live in the **Substitution catalog** in `data-text-iter-cost.md`.
