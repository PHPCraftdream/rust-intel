# Rust Intel — Async: locks, cancellation, select

> Sphere §B2, §B3, §B3a, §B23 of the **rust-intel** skill, group **Async**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `async-tasks-blocking.md`, `async-machinery.md`.
> **Tiers in this file:** §B2 🟡 · §B3 🟡 · §B3a 🟡 · §B23 🟡. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B2. `std::sync::Mutex` held across `.await`

**The trap**: LLMs default to `std::sync::Mutex` because it dominates training data. A guard held across `.await` violates tokio's contract and can deadlock under load. `clippy::await_holding_lock` catches only ~30% of cases (it misses guards in closures, `if let`, early-return blocks). That figure comes from one field report and is directional; the rule rests on Tokio's documented lock and `Send` contracts.

**BANNED** in any function annotated `async`, called from `tokio::spawn`, or used in a tokio runtime context:
- `std::sync::Mutex` / `parking_lot::Mutex` whose guard lives across a `.await`.
- `std::sync::RwLock` whose guard lives across a `.await`.
- `RefCell` or `Rc` anywhere reachable from async tasks crossing thread boundaries.
- **A `DashMap`/`scc::HashMap` guard held across `.await`**, also inside a wrapper (`Option<Entry>`, `TryResult<RefMut>`, a struct field, a `match` binding). What matters is that a live value **owns the guard**; the types below are examples for your pinned major.
  - *DashMap* locks per **shard**. Shared: `dashmap::mapref::one::{Ref, MappedRef}`, `dashmap::mapref::multiple::RefMulti` (an item of `map.iter()`). Exclusive: `RefMut`, `MappedRefMut`, `RefMutMulti`, and `dashmap::mapref::entry::{Entry, OccupiedEntry, VacantEntry}` — `entry()`/`try_entry()` own the lock *before* any `.or_insert*()`.
  - *scc* locks per **bucket**: `scc::hash_map::{Entry, OccupiedEntry, VacantEntry, ReplaceResult}`. `entry_sync`/`entry_async` return `Entry`; `get_sync`/`get_async` return `Option<OccupiedEntry>`, as do `begin_*` and `any_*`; `replace_*` return `ReplaceResult`. Verify against your version.
  - *Why*: the guard is a synchronous lock without a `lock()` token. A parked task keeps it, and every task that makes a *conflicting* access to any key on that shard or bucket blocks its worker; once all workers are blocked, nothing can resume the holder. An exclusive guard conflicts with every access. A shared one (`Ref`, `MappedRef`, `RefMulti`) coexists with other readers and conflicts only with exclusive access (`insert`, `remove`, `get_mut`, `entry`), so a read-only test never shows it. scc's `*_async` methods only avoid blocking the thread: holding their guard across a **second** `.await` that touches the same bucket still deadlocks.
  - *Detection*: `clippy::await_holding_lock` does **not** see these guards. List them under `await-holding-invalid-types` in `clippy.toml` for `clippy::await_holding_invalid_type` (`suspicious` group), together with `tracing::span::Entered` and `EnteredSpan`. It matches only the outer type: a guard inside `Option<…>` or a struct is not reported, so check those by hand.
  - *Fix*: clone what you need (or store `Arc<OnceCell<T>>`, below) and drop the guard before the `.await`. §B13's `entry().or_insert_with()` advice is for *synchronous* code only.

**REQUIRED**:
- When the **guard itself must be held across an `.await`** → `tokio::sync::Mutex` / `tokio::sync::RwLock`. If the data is only touched between awaits, use the `std::sync::Mutex` bullet below (and §B9's mutex-choice bullet in `concurrency-locks-state.md`).
- **REQUIRED for async lazy-init in a concurrent map:** store `Arc<OnceCell<T>>` (or `Arc<tokio::sync::OnceCell<T>>`), `Arc::clone` it **out**, and let the map's guard — DashMap, scc (sync *or* `*_async`), or any other — drop *before* awaiting the initializer. The `OnceCell` serializes the init; the guard covers only the insert.
- For data accessed only synchronously inside an async block → `std::sync::Mutex` is fine, but **the guard must be dropped before any `.await`**. Write the drop explicitly:
  ```rust
  let value = {
      let guard = mutex.lock().unwrap();
      guard.get(&key).cloned()
  };  // guard dropped here
  some_async_op(value).await
  ```
- Run `cargo clippy` after writing async code with locks. `clippy::await_holding_lock` is **warn-by-default** (`suspicious` group), so the Post-flight `-W` is redundant reinforcement. Given its blind spots, a clean run is not proof.

**Related anti-pattern: Mutex poisoning cascade.** A panic while a `Mutex` is held poisons it, and every later `.lock().unwrap()` panics too. LLMs copy that idiom without considering it, so one unrelated panic cascades into every path that uses the mutex.

- Default: propagate the poison (`.lock().unwrap()`, or `?` through a `Result`-returning wrapper). A panic between two writes that keep an invariant (a balance and its ledger row, a count and its collection) leaves the state half-updated; recovering blindly hands the next caller a broken value with no signal.
- Recover via `into_inner()` only after validating (or rebuilding) that the protected state is actually consistent, done inside the recovery closure, then call `clear_poison()` (stable since Rust 1.77) so the mutex stops reporting poisoned:
  ```rust
  let guard = mutex.lock().unwrap_or_else(|poisoned| {
      let mut g = poisoned.into_inner();
      validate_or_repair_invariant(&mut g);   // must actually restore consistency, not just unwrap
      mutex.clear_poison();
      g
  });
  ```
  `unwrap_or_else(|poisoned| poisoned.into_inner())` with no validation step is not a safe general non-trivial-code pattern — it silences the panic and forwards whatever partial state the dying thread left behind.
- `parking_lot::Mutex` (no poisoning) removes the *signal*, not the corruption. Use it only when you can prove that a panic cannot leave **any protected invariant** half-updated — a single `Vec`, an enum state machine or a balance can carry one just like a multi-field struct. Otherwise it trades a loud panic for silent corruption.
- Severity: report recovery without validation when the protected state is safety-, money-, admission- or durability-critical. For caches, counters and other state where a stale but valid value is acceptable, apply the policy while writing and do not report it.
- Decide one poison policy for the codebase: propagate, or a validated `unwrap_or_else` + `clear_poison()` helper (not a bare `unwrap_or_else(|e| e.into_inner())`). Flag a bare `.lock().unwrap()` only where a cascade is a live concern: it is the most common mutex idiom in Rust.

**Related anti-pattern: oversized critical section.** A `MutexGuard` held across I/O, heavy compute, logging, or any non-trivial operation creates contention even when it doesn't violate any rule. It compiles, tests pass, but production throughput collapses under load.

- The body of a `lock()` block should be: read/write a few fields, clone what's needed, drop the guard. Anything else (I/O, allocation, parsing, logging, format!) goes outside.
- If a critical section grows beyond ~10 lines, it's a candidate for restructuring.
- Exception: do not shorten a critical section by moving the collection's elements out (`mem::take`, `drain`, `split_off`) and processing them after unlock when `unsafe` code relies on where they live — Linux `rust_binder`, CVE-2025-68260 (`unsafe-core.md` §B5). Pop one element at a time under the lock.

## §B3. Async cancellation (invisible in signatures)

**The trap**: dropping a pending future stops its polling; whether the underlying operation stops depends on the API and on ownership (§B8/§B21). An `.await` is a possible suspension point, not a guaranteed yield, and cancellation cannot interrupt a synchronous poll. Cancel safety is **not visible in any signature**, and neither the borrow checker nor Clippy helps: read the docs of each function (`AsyncReadExt::read` is cancel-safe, `read_exact` is not). In the 2026 field report **zero** models mentioned cancel safety unprompted; asked directly, they were confidently wrong in ~50% of cases.

**Critical warning about my own reasoning**: about half of LLM assessments of cancel safety were *confidently wrong*, with plausible reasons such as "all `.await` points are idempotent". I am especially prone to this. **When I annotate a function as cancel-safe, I must enumerate every `.await` point and prove cancel safety for each, not assert it.**

**REQUIRED for every async fn that runs under cancellation** (Operating mode step 5: documented to run under `select!`/`timeout`, or called from one in this change; otherwise annotate only when it is non-obvious, never for a trivial async fn):
- A doc comment line: `/// cancel-safe: yes` or `/// cancel-safe: NO — <reason>`.
- If not cancel-safe, justify by listing the await points where partial state would leak (DB write committed but ack not sent, file written but rename not done, etc.).
- Prove two separate properties. **Drop-and-recreate** (the caller retries with a fresh future — `loop { select! { … } }`, retry on timeout): a dropped attempt plus the fresh one has the net effect of one run, because the effect is idempotent, transactional with a proven rollback, or observable as committed before the retry (Tokio's criterion; §B23). **Abandonment** (nobody retries): the partial state left at each `.await` is acceptable, or something recovers it. Idempotence says nothing about the second.
- If a function performs `db.write` then `network.send_ack`, it is **not cancel-safe**. Do not call it from `tokio::select!` or with `tokio::time::timeout` without wrapping in `tokio::spawn` to detach from the cancellation tree; keep the `JoinHandle` where the cancellation cannot drop it (below, §B21).

**Pattern for the not-cancel-safe boundary**:
```rust
// The connection state must be caller-owned across cancellation TOO, not
// just the framing buffer. The trap, one level past "read_exact is not
// cancel-safe": a `handle` that takes the `TcpStream` by value and calls
// `into_split()` INSIDE the cancellable future compiles and keeps `buf` in
// the caller, but cancelling that future mid-frame drops BOTH owned halves
// and destroys the connection — `buf` survives while the peer's next read
// returns EOF (probed on tokio 1.53.1: one partial byte in `buf`, EOF at the
// peer). `read` being cancel-safe makes the READ resumable; it does not keep
// a connection the future OWNS alive across the cancellation.
//
// Correct shape — split BEFORE the cancellable scope; the caller keeps both
// owned halves and the framing buffer for the whole session; the cancellable
// future only BORROWS the read half; the write half reaches the detached
// critical section through a shared handle at the commit point, so no
// cancellation path can drop either half:
//
//   let (mut reader, writer) = stream.into_split();  // BEFORE any cancellable scope
//   let writer = Arc::new(Mutex::new(writer));       // tokio::sync::Mutex — §B2 allows holding its guard across .await
//   let mut buf = Vec::new();
//   let mut pending = None;                          // write+ack task of the last frame
//   // timeout(.., handle(&mut reader, &writer, db.clone(), &mut buf, &mut pending))
//   // may be cancelled repeatedly; each cancellation drops borrows only, and
//   // the next call resumes on the SAME connection.
//   // At the end of the session: finish(&mut pending).await?
//
// (A read_message built on `read_exact` is still NOT cancel-safe — it
// inherits read_exact's property, see the look-alike list below; caller-owned
// state does not fix that.)
/// cancel-safe: yes (read is cancel-safe; halves, buffer and the task handle
/// are caller-owned — this future only borrows; write+ack runs in a spawned
/// task). If cancelled after the spawn, the next call first joins that task:
/// its error is reported and no later frame overtakes it.
async fn handle(
    reader: &mut OwnedReadHalf,          // borrowed — survives cancellation
    writer: &Arc<Mutex<OwnedWriteHalf>>, // shared handle — survives cancellation
    db: Arc<Db>,
    buf: &mut Vec<u8>,
    pending: &mut Option<JoinHandle<Result<()>>>, // survives cancellation
) -> Result<()> {
    finish(pending).await?;                        // left by a cancelled call
    let data = read_message(reader, buf).await?;   // cancel-safe up to here
    // Critical section detached from caller cancellation; the write half is
    // SHARED into the task (Arc clone) at the commit point, never moved out
    // of the caller:
    let writer = Arc::clone(writer);
    // No await between taking the frame out of `buf` and storing the handle.
    *pending = Some(tokio::spawn(async move {
        db.insert(&data).await?;
        send_ack(&mut *writer.lock().await).await?;
        Ok::<_, Error>(())
    }));
    finish(pending).await
}

/// cancel-safe: yes (awaits `&mut JoinHandle`, so a cancelled call leaves the
/// handle in `pending`; it is cleared only after the task has completed).
async fn finish(pending: &mut Option<JoinHandle<Result<()>>>) -> Result<()> {
    let Some(task) = pending.as_mut() else { return Ok(()) };
    let joined = task.await;
    *pending = None;
    joined?                                        // JoinError, then the task's own error
}
// Only if losing the result and the frame order is acceptable: spawn without
// `pending` and mark it "detached on purpose" (§B21).

// Cancel-safe because its only await is `read` (cancel-safe per tokio: if a
// select! branch loses, no data was read) and the framing state lives in the
// caller-owned `buf`, not in this future — cancelling mid-frame keeps every
// byte already read. The same function built on `read_exact` would NOT be.
// The read side must be a MUTABLE AsyncRead — `AsyncReadExt::read` takes
// `&mut self`, so the old shared-`&TcpStream` shape does not compile; pass
// the `OwnedReadHalf` from `into_split()` by REFERENCE (or `&mut TcpStream`
// when the write side is not needed concurrently) — never own the stream or
// the halves INSIDE the cancellable future.
async fn read_message(reader: &mut OwnedReadHalf, buf: &mut Vec<u8>) -> io::Result<Bytes> {
    loop {
        if let Some(len) = try_frame_len(buf)? {  // complete frame buffered?
            let msg = Bytes::copy_from_slice(&buf[..len]);
            buf.drain(..len);                     // next call resumes here
            return Ok(msg);
        }
        let mut chunk = [0u8; 8192];
        let n = reader.read(&mut chunk).await?;   // cancel-safe
        if n == 0 {
            return Err(io::ErrorKind::UnexpectedEof.into());
        }
        buf.extend_from_slice(&chunk[..n]);
    }
}
```

**Cancel-safety of the look-alike read/write methods (memorize — the names differ by one word and the safety flips)**:
- `write` / `write_buf` → **cancel-safe** (single-shot, equivalent to `poll_write`; on cancellation nothing was written).
- `write_all_buf` → **cancel-safe** (on cancellation the buffer is left partially advanced — resume from the remaining bytes; do *not* retry from scratch, a restart re-sends the already-written prefix).
- `read_line`, `read_u16` and every wider `read_*` integer method → **NOT cancel-safe** (bytes already taken are lost); `read_until` may be resumed with the same `buf`.
- `write_all` / `read_exact` → **NOT cancel-safe** (a restart re-sends the already-written prefix / loses the partially-read data).
- `read_to_string` → **NOT cancel-safe**: it moves your `String` into the future, so cancellation loses the new data *and* what the string held before (tokio 1.54.0 source).
- `read_to_end` → **no documented guarantee; treat as NOT cancel-safe**. In tokio 1.54.0 the bytes already read stay in your `Vec` and a new call with the same reader and buffer continues, but its returned count covers only that call.

**Also cancel-UNSAFE**:
- `tokio::io::copy` — cancel-safety is not documented in tokio's `AsyncRead`/`AsyncWrite` cancel-safety guide; treat as unsafe pending explicit confirmation against the tokio version resolved in `Cargo.lock`.
- Anything that wraps the above (e.g., custom `read_message` that calls `read_exact` internally inherits the not-cancel-safe property).

**BANNED**:
- Calling a function with `db.write().await; send_ack().await` directly under `tokio::select!` or `tokio::time::timeout`.
- Claiming a function is "cancel-safe because all `.await` points are idempotent" without proving each one — idempotence settles the drop-and-recreate property (or one of its alternatives does), not the abandonment property; both are in REQUIRED above.
- `stream.next().then(|x| async move { ... .await ... })` — if the inner async block contains any `.await`, the entire chain is not cancel-safe: cancellation between `next()` resolving and the inner await completing loses the item from the stream.
- Assuming `tokio::try_join!` / `futures::try_join!` / `try_join_all` lets every branch finish: when it sees an `Err` it **drops the remaining branches mid-flight**, with partial side effects (a half-written file, a message without its ack). Every branch needs the cancel-safety proof of a `select!` arm (§B23). When all must complete — shutdown and cleanup above all — use `join!` and inspect the `Result`s, or spawn the branches and join their handles. The opposite assumption is wrong too: **`try_join_all` does not promise to fail fast**. For more than 30 futures, or an unknown upper bound, futures-util 0.3.32 collects through `FuturesOrdered`, which yields in order, so a later `Err` waits for every earlier future. When the first error must stop the work, use `FuturesUnordered` with `try_next`, or a `JoinSet` (bounded, §B14).

## §B3a. Coordinator loops need a circuit-breaker on persistent error

**The trap**: a leader/drain/flush loop — one task elected by a `flushing`/`leader` flag — retries a fallible op, completing waiters with `Err` but never *leaving* the loop. A *transient* error passes. A *persistent* one (dead segment, full disk, broken fd) livelocks: one core spins, the resource never recovers, and the held flag blocks any fresh attempt. Tests inject only one-shot errors and pass.

**BANNED**:
- A coordinator/leader loop whose only response to a write/sync error is to fail the current waiters and loop again — no exit, no backoff, no bound. Unbounded immediate retry of a persistently-failing operation is a livelock, not resilience.
- Releasing the leadership/`flushing` flag on the success path only, so an early `return`/`?` on the error path strands it set forever — the "leadership stranded" window. (A flag is a resource; this is §B4 RAII discipline applied to it.)

**REQUIRED**:
- On a write/sync error, **release leadership and return** (`flushing.store(false, Release); return;`) so the next attempt starts clean (after a failed `fsync` that means rewritten data or a new file, below). Release the flag on *every* exit path; an RAII guard on the flag (§B4) survives the next `?` someone adds. The election side needs a matching `Acquire` (`compare_exchange(.., Acquire, ..)`): §B13's rule applies to the flag itself.
- `return` helps only if something re-triggers election (an enqueue, a tick, a waiting producer). If the loop is the *sole* driver, a bare `return` turns a visible spin into a silent stall, which is *worse*. On a *persistent* error, escalate: log, alert, or propagate to the owner.
- **A failed `fsync`/`sync_all`/`sync_data` is not retryable on the same data.** Linux reports the error once and marks the pages clean, so the next call can return `Ok` for bytes that never reached the disk. Fail every waiter whose bytes were not yet synced, then rewrite the data from its source (a new file or segment) or stop as fatal, as PostgreSQL does.
- If retry *is* the recovery, bound it: cap the attempts or back off exponentially (`tokio::time::sleep`) **with jitter**. Without jitter (`BASE * 2^attempt`) all clients retry in lockstep and knock the recovering dependency over again. Use full or decorrelated jitter, and with many instances a *retry budget* (a cap on the share of traffic that may be retries). This applies to any reconnect or retry loop.

## §B23. `select!` arm side effects under cancellation

This category applies §B3 to `select!`. Selection drops the losing futures it owns; a branch that only borrows an external future leaves it to its owner. Identify which value is actually dropped before claiming cancellation or lost progress.

**The trap**: `tokio::select!` polls the branches on one task and runs the handler of a ready branch whose pattern matches. Dropping an owned losing future can abandon partial work (DB write, flush, channel send). The compiler does not check this, and tests with one ready branch miss the losing paths.

**Disabled branches still construct their futures.** A false `, if condition` prevents polling, not evaluation of the branch's future expression, so a synchronous prefix or an argument can have side effects even then (§B8). Guard construction outside `select!`, or defer the work into an `async` body.

**BANNED**:
- A `tokio::select!` arm whose pending future performs an **unrecoverable, non-idempotent** side effect: on cancellation it is half-done or not done, with no recovery hook. **"Atomic" alone is no exemption**: `counter.fetch_add(1, Ordering::Relaxed)` runs again when a `loop { select! { ... } }` recreates the dropped future. Tokio's criterion ("Cancellation safety" in the `select!` docs): dropping the future *and creating a fresh one* has the same net result — the effect is **idempotent**, **transactional** with a proven rollback, or the caller can **observe whether it committed**. The finding is lost or duplicated progress, not the presence of a side effect.
- `select! { _ = ch.send(x) => ... }` is **not** cancel-safe, even with `tokio::sync::mpsc::Sender::send`: if the arm loses, the message is **lost**. Use two steps: `let permit = ch.reserve().await?;` (acquires only capacity), then `permit.send(x)` (synchronous, infallible). Verify other channel libraries (`flume`, `async_channel`) per API. `reserve()` protects the **message** but not the sender's **queue position**: recreating it on every iteration re-enters the queue at the back, so a contended sender can starve forever without losing a message. When position matters, keep the pending future outside the repeated selection:
  ```rust
  let reserve = ch.reserve();      // created ONCE — keeps its queue position
  tokio::pin!(reserve);
  let permit = loop {
      tokio::select! {
          p = reserve.as_mut() => break p?,        // same future re-polled every iteration
          _ = shutdown.cancelled() => return Err(...),   // a CancellationToken (§B15e)
      }
  };
  permit.send(x);                  // synchronous, infallible at this point
  ```
  Fair locks behave the same way: tokio's `Semaphore` docs say "cancelling a call to `acquire` makes you lose your place in the queue" (likewise `lock()` and `Notify::notified`), so recreating the future on every iteration can starve it. State which property the design needs — value or position — and hold the future across iterations when position matters, **but only if no other arm awaits anything that needs the same resource**: otherwise it is a futurelock (next bullet). The `reserve` loop above is safe because its other arm returns without awaiting.
- **Futurelock — a started future that the task stops polling while it holds, or is queued for, a resource the same task then awaits.** Shapes: (a) `select! { r = &mut fut => …, _ = tick.tick() => { other.await } }` — a `&mut` branch is **not** dropped when another arm wins, and the handler, **or code after the `select!` while `fut` is still alive**, awaits; (b) `timeout(d, &mut fut).await` followed by further awaits; (c) a `FuturesUnordered` / `buffered` drain loop whose body awaits (§B14); (d) `poll!` / `now_or_never` on a future that is kept.
  - *Why it hangs*: tokio's `Mutex`, `Semaphore` and bounded `mpsc` serve waiters in order, so the freed lock, permit or slot goes to the parked future, which nobody polls. Everyone behind it waits forever, at 0% CPU, with no panic or log. A larger channel only postpones it, and a timeout inside the parked future does not help, because it must be polled to expire ("Using `send_timeout()` is not a mitigation", Oxide RFD 609). Tests pass because the parked future must first reach the head of the queue.
  - **Since tokio 1.54.0 shape (c) hangs with no other task involved**: `Mutex::lock()` takes the permit before it checks the task's cooperative budget, so with the budget spent it returns `Pending` while owning an uncontended lock. A few hundred members that lock a mutex the loop body also locks are enough. tokio calls this intended (tokio#8772): upgrading does not fix it, and moving past 1.53 can expose a loop that used to pass. `Semaphore`, `RwLock` and bounded `mpsc` share that code.
  - REQUIRED: a task never stops polling a future it has started, unless it drops it. Next to a `&mut fut` branch keep every handler synchronous **and await nothing after the `select!` until `fut` has finished or been dropped**, or spawn the work and select on its `JoinHandle` ("This construction cannot result in futurelock"). If a drain loop must await, use a `JoinSet` instead of `FuturesUnordered`, or push the follow-up work into the set; inside such loops prefer `try_send`, handling its error, to `send().await`, and `std::sync::Mutex` for data never held across an `.await`. `join!` / `join_all` are not affected. Real case: oxidecomputer/omicron#9259.
- Side-effecting `async` helpers called from `select!` arms without a documented cancel-safety annotation per §B3.

**REQUIRED**:
- For every future that selection or its scope can drop while pending, prove cancellation safety at each suspension point under §B3's drop-and-recreate test: idempotent, rolled back, observable as committed, or resumable without duplication. Freedom from races is not enough. If a borrowed future survives selection, verify that its owner keeps driving it.
- Move side effects **after** the `select!` returns, on the winning branch only (with a surviving `&mut fut` branch, drop or finish `fut` first — futurelock, above):
  ```rust
  let outcome = tokio::select! {
      r = pure_read(&mut stream) => SelectOutcome::Read(r?),
      _ = shutdown.cancelled() => SelectOutcome::Shutdown,
  };
  match outcome {
      SelectOutcome::Read(msg) => { db.write(msg).await?; ack.send().await?; }  // not cancellable by this select! (an outer timeout/abort can still cancel between the two awaits — §B3)
      SelectOutcome::Shutdown => { /* clean up */ }
  }
  ```
- If an operation must continue after selection moves on, drive its future through an owner that lives long enough, or spawn it and keep the `JoinHandle` (§B21). A future merely pinned outside `select!` does not run in the background (§B8).
- When one arm of a looping `select!` is a run-once future (a handshake, a first read), disable it afterwards with a `done` flag (`r = &mut op, if !done`) and add `else => break`: re-polling a completed `async fn` future panics (a completed `tokio::time::Sleep` does not: it can be ready again on every iteration, a silent spin), and so does a `select!` with every arm disabled and no `else` (§B15e).
