# Rust Intel — Async: tasks, blocking, tracing, cost

> Sphere §B8, §B11, §B21, §B22, §C9, §E1 of the **rust-intel** skill, group **Async**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `async-locks-cancel.md`, `async-machinery.md`.
> **Tiers in this file:** §B8 🟡 · §B11 🟡 (🔴 for `timeout`/`abort` around a `spawn_blocking` closure whose duration the attacker influences) · §B21 🔴 · §B22 🔴 · §C9 🟡 (secrets reaching `#[instrument]` are 🔴 under §B12) · §E1 🟡/🟢. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B8. Silent task dropping (forgotten `.await`)

**The trap**: an `async fn` body's work is abandoned when its future never reaches something that polls it. The code compiles, and a test that checks only that the caller returned stays green while the request or write never runs. The defect is the missing execution path, not merely a missing `.await` token.

**Why this happens**: LLMs confuse constructing an operation with driving it. An `async` body starts when polled, but an ordinary `fn -> impl Future` runs its synchronous prefix at the call, and a `JoinHandle` observes work already scheduled (§B21). Inspect the actual API and the future's final owner.

**Prompt triggers**: "send a notification", "log this event", "fire and forget", "make an HTTP call after the response", any background-task framing.

**BANNED**:
- `let _ = some_async_fn(...);` dropping a lazy future whose body was required to run, without handing it to a polling owner.
- Calling an async function and abandoning its required work, with no caller, combinator or executor responsible for driving the result. Deliberate cancellation/discard under the operation's contract is not a forgotten-await finding.
- `let _fut = async_fn();` whose future is never driven or forwarded and drops with required work unperformed. Boxing it (`Pin<Box<dyn Future>>`), adding an adapter (`.map(...)`, `.then(...)`), or obtaining it from an `async ||` closure does not itself schedule that lazy body.
- An `impl Future` that reaches no polling owner although its work is required. A non-`async` factory that returns the future to a caller who drives it is fine: trace the consumer chain instead of adding a spawn.
- `let _ = tx.send(value);` on a `tokio::sync::oneshot` **when the caller must deliver or recover that value**: the `Err(value)` returned when the receiver is gone is the only sign of the loss, so log or propagate it. If the receiver was dropped because it no longer wants the result (a cancelled request, a timed-out caller), ignoring the error is a legitimate idiom — Tokio's tutorial says it "indicates the receiver is no longer interested in the response". The finding is the *unstated* case: say in a comment which one applies.
- `rx.await.unwrap()` on a `tokio::sync::oneshot::Receiver` (it *is* a `Future`; there is no `.recv()`) when the producer can fail or be dropped: `RecvError` becomes a panic at a distance. Handle it.

**REQUIRED**:
- Every required operation reaches a polling owner: a direct `.await`, a driven combinator or collection, a caller that receives the future, or a spawn. Storing a lazy future does not drive it. Verify who observes completion.
- For fire-and-forget **lazy work** use `tokio::spawn` for a `Send` future, or `tokio::task::spawn_local`/`LocalSet::spawn_local` for a `!Send` one, inside a `LocalSet` or `LocalRuntime` (`task::spawn_local` panics elsewhere). If the API already scheduled the operation, follow its handle contract instead of spawning again. §B21 applies to the resulting handle.
- `let _ = fut;` silences `unused_must_use`; `clippy::let_underscore_future` (suspicious, warn by default) is the lint that catches that shape — keep it on.
- `unused_must_use` is warn-by-default and fires for an ignored future; promote it to an error in CI (`#![deny(unused_must_use)]` at crate level, or `-D unused_must_use`) so the warning cannot be skipped — a warning nobody reads is not a control.
- For functions returning `impl Future`, follow the result to its eventual consumer; flag required work that is actually abandoned, not the absence of `.await` at the factory site.

A spawned task that *did* run but produced a result the caller never observes is a different failure mode — see §B21 (`JoinHandle` drop ≠ abort).

## §B11. Blocking the async executor

**The trap**: `std::thread::sleep`, `std::fs::*`, blocking HTTP clients or synchronous DB drivers inside `async fn`. They compile, and short single-threaded tests pass. At about N concurrent requests (N = tokio workers, often the CPU core count) every worker is blocked and latency jumps to seconds.

**Why this happens**: corpus statistics. `std::fs::read_to_string` is *vastly* more common in training data than `tokio::fs::read_to_string`.

**Prompt triggers**: "read a config file", "fetch from URL", "sleep for N seconds", "wait", "make an HTTP request", anything that does I/O.

**BANNED in any `async fn` or function called from `tokio::spawn`**:
- `std::thread::sleep`  →  `tokio::time::sleep`
- `std::fs::*` (read, write, metadata, etc.)  →  `tokio::fs::*` (each call runs on the blocking pool: cancelling the future stops only the *waiting* — a `write()` already polled still writes the data, §B23)
- `std::io::Read` / `Write` on real files/sockets  →  `tokio::io::AsyncReadExt` / `AsyncWriteExt`
- `reqwest::blocking::*`  →  `reqwest::Client` (async)
- `rusqlite`, synchronous `postgres` crate  →  `sqlx`, `tokio-postgres`, or wrap in `tokio::task::spawn_blocking`
- CPU-bound work long enough to starve the worker (rule of thumb: more than ~10–100µs between `.await` points) *and* rare enough to pay for a thread hand-off — wrap in `tokio::task::spawn_blocking`. For short, frequent bursts prefer `consume_budget`/`yield_now` (below); for data-parallel work use `rayon` through `rayon::spawn` + a `oneshot`, never inline (below). `yield_now` is no substitute for offloading blocking work.
- Treating `tokio::time::timeout(dur, tokio::task::spawn_blocking(closure))` or `JoinHandle::abort()` as a way to **stop** a running blocking closure. Neither can: `timeout` returns `Err(Elapsed)` while the closure keeps running, and aborting a *running* blocking task "will not have any effect" (only one not yet started). Every timed-out request leaves a busy thread; attacker-shaped input (a slow regex, a large decompression — §B16, §B7) fills the pool (512 threads), and every new `spawn_blocking` *and* `tokio::fs::*` call queues behind it (§B14). 🔴 when the duration is attacker-influenced.
- Calling `rayon` **inline** from async code — `par_iter()` / `rayon::join` / `ThreadPool::install` / `rayon::scope` in an `async fn` or handler. The worker blocks until the whole job finishes, and two pools of one thread per core oversubscribe the CPU about 2×. PostHog (post-mortem 2026-04-08) saw p99 spikes of about 2.5 s and 504s from this. REQUIRED: `rayon::spawn(move || { let _ = tx.send(work()); })` and `rx.await` on a `tokio::sync::oneshot`; **a policy for a panic in `work()`, which otherwise aborts the whole process** — a `panic_handler` on the `ThreadPoolBuilder` (the sender then drops and `rx.await` returns `Err`), or send the result of `catch_unwind`; a `Semaphore` to cap parallel jobs (§B14); pool sizes that together fit the CPU budget (`available_parallelism()` reports the container *limit*, not the request, and the host's CPU count when the quota is set above the container's cgroup namespace — set `TOKIO_WORKER_THREADS` there). Never hold a lock across a call into rayon: a waiting thread can steal a job that takes the same lock (§B9).
- A child process that outlives its future: `timeout(d, Command::new(..).output()).await`, a `select!` arm or an early `?` drops the `Child`, and the process keeps running with its locks, ports and files, because tokio's `kill_on_drop` defaults to `false` (as in std). Dropped children are reaped only on a best-effort basis, so zombies count against process limits. REQUIRED: `.kill_on_drop(true)` on every `tokio::process::Command` whose future can be cancelled, and an explicit `child.kill().await` (it also reaps) on the timeout/shutdown path. For `sh -c …` or a child with children, use a process group (`process_group(0)` on Unix; a Job Object on Windows) and signal the group.

The first five substitutions above (`sleep`, `std::fs`, `std::io`, `reqwest::blocking`, synchronous database drivers) do not apply to `main` before the runtime starts serving requests, nor to a one-shot CLI — nothing else shares the thread there. The remaining bullets apply in every async context.

**REQUIRED**:
- For a blocking section that would monopolize a worker (compression, hashing, parsing, a blocking library call), use `tokio::task::spawn_blocking(|| { ... }).await?` or a CPU executor. Admission and work-size limits still apply (§B7/§B14).
- The blocking pool is **bounded** (default `max_blocking_threads` = **512**) and meant for *short* operations. A `loop { recv() }` actor, a permanent listener or a `std::sync::mpsc` drain pins a thread for the process lifetime. When the pool is exhausted, every `spawn_blocking` *and* `tokio::fs::*` call **silently waits** in an **unbounded** queue (§B14). Put long-lived blocking loops on a dedicated `std::thread`.
- For blocking work with a deadline or shutdown: **cooperative cancellation inside the closure** — check an `AtomicBool` or `tokio_util::sync::CancellationToken::is_cancelled()` between bounded chunks — or run it in a subprocess the OS can kill. `timeout`/`abort` only detach.
- `tokio::task::yield_now().await` is cooperative scheduling, not offloading. It lets other tasks run between bounded chunks, but promises neither which task runs next nor an I/O-driver poll, and an enclosing combinator may swallow the yield. It cannot interrupt a long synchronous section: offload that. For short chunks, measure.
- `consume_budget().await` yields *only when the task's coop budget is exhausted*. Prefer it to `yield_now` in a tight async loop. Path: `tokio::task::consume_budget` through tokio 1.43, `tokio::task::coop::consume_budget` since **1.44.0** (the old path is `#[deprecated]`).
- Verify with `tokio-console` or `tracing` spans that no task holds a worker thread longer than its budget.

## §B21. `JoinHandle` semantics: drop ≠ abort

§B8 covers required lazy work that never reaches a polling owner; this category covers already-scheduled work whose spawning code loses its handle-based observation or control.

**The trap**: dropping a `tokio::task::JoinHandle` **does not abort the task**, and neither does dropping a `std::thread::JoinHandle`. The work stays scheduled and keeps its connections, locks, file descriptors or CPU, while its result is discarded. A short task hides this in tests. Decide the lifetime and who observes the result.

**BANNED**:
- Dropping a `tokio::task::JoinHandle` without `.await`, `.abort()`, or an explicit "detached on purpose" comment. Default drop detaches still-active work and loses that handle's result/control; an independently retained `AbortHandle` or cancellation signal may still control the task but does not recover the dropped join result.
- Storing `JoinHandle`s in a `Vec` that is later dropped without the intended completion policy — this detaches any still-active tasks and discards unobserved outputs; resources can remain held until those tasks finish.
- Letting a `JoinSet` go out of scope — by an early `?`, say — while its tasks must still finish. Unlike a `JoinHandle`, "When the `JoinSet` is dropped, all tasks in the `JoinSet` are immediately aborted". (A `spawn_blocking` closure already running cannot be aborted, §B11.) If the work must finish, drain the set with `join_next()` on every path, or move it to an owner that drains it. `detach_all()` only prevents the abort: nobody waits for the tasks, their results and panics are lost, and a runtime shutdown drops them at the next yield. Use it only for work that is detached on purpose.
- Treating `std::thread::JoinHandle` the same way: drop also detaches, but the OS thread does not share async-runtime cleanup; resources held by the thread (locks, files) outlive the dropped handle.
- Assuming a detached task's panic reaches its spawner. Tokio catches an unwinding panic and exposes it as a `JoinError` through the handle; without the handle only the panic hook's stderr line remains. (Under `panic = "abort"` the process ends, §B4.) If failure must trigger an alert or restart, await the handle, use a `JoinSet`, or report explicitly.
- Using a `clone()` of a shared `CancellationToken` for a sub-scope that cancels *itself*: a clone is the *same* node, so `child.cancel()` in one connection's error path cancels the whole service. Use `token.child_token()` there — its `cancel()` does not touch the parent, while the parent's reaches it. Clones are for observers only.

**REQUIRED**:
- If you spawn for fire-and-forget, document the intent at the spawn site: `// fire-and-forget: detached by design — task self-terminates within N seconds`. The comment is load-bearing — it tells the next reader that the missing `.await` is intentional.
- If you spawn for joinable work, hold the `JoinHandle` and call `.await` on it (or use `tokio::task::JoinSet` for fan-in across many tasks).
- For **graceful** shutdown: signal the task (a `tokio_util::sync::CancellationToken` polled in `select!`, or a channel message), let it run its cleanup (flush, ack, protocol close), then `.await` the `JoinHandle`. This is tokio's own guidance (tokio.rs/tokio/topics/shutdown); `.abort()` is not part of it.
- `.abort()` requests forced cancellation: the runtime drops the future once it regains control. Synchronous destructors run; async cleanup does not. Where graceful cleanup is required, use it only as the fallback after a grace period: `tokio::time::timeout(grace_period, &mut handle).await`; on expiry abort, then await the still-unjoined handle. Handle all outcomes: normal completion may win the race, cancellation gives a cancelled `JoinError`, a panic a panic `JoinError`. Do not await the handle again if the first wait consumed its result. Disposable work may be aborted at once. A running `spawn_blocking` closure cannot be aborted (§B11).
- Severity: report `.abort()` in place of cooperative signaling when a documented graceful-shutdown guarantee protects durable data, a protocol close or other visible state. For disposable work, calling it "graceful" is only imprecise wording: do not report.
- In the post-flight summary list every spawn whose `JoinHandle` is dropped and not detached by design. This is a **semantic** rule for every Tokio API that returns a `tokio::task::JoinHandle`: `tokio::spawn`, `tokio::task::spawn_local`/`LocalSet::spawn_local`, `tokio::task::spawn_blocking`, `Handle::spawn`, `Handle::spawn_blocking`, `Runtime::spawn`, `Runtime::spawn_blocking` (neither `Handle` nor `Runtime` has `spawn_local`). Assess the lost result and the task's lifetime against the intended policy.
- A spawned **periodic** task (flush, reaper, sweeper) whose life should follow its owner's holds a `Weak<T>`, not an `Arc<T>`, and exits when `upgrade()` returns `None`; a strong clone keeps the owner alive forever. Add a `..._exits_on_drop` test: drop the last strong ref, assert the task ended. For *explicit* shutdown use `AbortHandle`/`CancellationToken` instead; the two are not interchangeable.

## §B22. `async Drop` is not real (yet)

§B4 covers synchronous RAII contracts (transactions, file handles, locks). This category covers what is **not** possible with `Drop` in async code — async cleanup must happen *before* the drop, not inside it.

**The trap**: `impl Drop` for a connection, file, socket or cache flusher that calls `tokio::spawn(async move { self.close().await })` or `block_on(async { ... })`. In tests the runtime lives long enough and the resource closes by luck. In production the spawned task may not run before shutdown, and `block_on` panics or deadlocks. Silent result: the resource never closes, the pool exhausts, the log buffer never flushes.

**BANNED**:
- `impl Drop` that calls `tokio::spawn(async move { ... self.close().await ... })` from the `drop` method — the spawned task may outlive the drop (fine but irrelevant) and may not run before runtime shutdown (lethal). The async cleanup is **fire-and-forget**, not RAII.
- `tokio::runtime::Handle::block_on(...)` inside `Drop::drop` for a resource owned by a tokio runtime: when the drop runs on a thread driving async tasks, it panics with "Cannot start a runtime from within a runtime" **on every flavor**, current_thread and multi_thread alike.
- `futures::executor::block_on(...)` in `Drop::drop` blocks the thread the runtime needs. It does not panic on tokio nesting: it may complete or hang silently, depending on whether the awaited work can progress meanwhile (cases in §B15c). Tests can pass, so this variant is the more insidious. Guaranteed cleanup belongs in an explicit `.close().await`.
- Treating `Drop` as a place to "flush the buffer" or "send the close frame" — `Drop` cannot do async work, period.

**REQUIRED**:
- Provide an explicit `async fn close(self) -> Result<...>` and require callers to call it. Mark the type `#[must_use = "call .close().await to release resources cleanly"]` so the unused-handle is at least a warning. It fires only when the value is discarded at once, not when a bound variable is dropped without `close()`.
- For RAII-like ergonomics return a `CloseGuard` that, when dropped without `.close().await`, **logs an error and emits a metric — and never panics**: its `Drop` often runs during unwinding, and a second panic aborts the process (§B4). Enforce the explicit close with `#[must_use = "call .close().await to release resources cleanly"]`, a consuming `async fn close(self)`, review, or tests that fail on an unclosed guard. It is a discipline, not a guarantee; document it.
- Document what synchronous `Drop` releases and which guarantees need `.close().await` (flush, acknowledgement, protocol close, pool readiness). A missing async close is not automatically a leak if the handle closes on drop. State what happens after an error or cancellation of `close` itself (§B4/§F3).
- Where synchronous best-effort release is available, use it as the `Drop` fallback and distinguish it from the explicit async close guarantee. Report a resource leak only when the type's actual ownership/cleanup behavior leaves that resource unreleased.

## §C9. `tracing` span leakage across `tokio::spawn`

**The trap**: a span is current only while the code that entered it runs. `tokio::spawn` hands the future to the scheduler, which polls it outside the parent's span — on any flavor, without thread migration. Unless the future carries the span, its logs and traces lose the request context and appear as orphans.

**BANNED**:
- `tokio::spawn(async move { ... tracing::info!(...) ... })` — or any other API that spawns a future (`Handle::spawn`, `Runtime::spawn`, local and builder forms) — in a request handler with an active span, *without* `.in_current_span()` **or** `.instrument(parent_span)` (both from `tracing::Instrument`; either satisfies the rule).
- `let _guard = span.enter();` held across an `.await`: the span stays entered while other tasks run, so their events land in it (tracing's docs warn of this). `EnteredSpan` from `.entered()` is `!Send`, so `tokio::spawn` rejects it, but `block_on` and a `LocalSet` accept it silently; the borrowed `Entered` gets no such check. Use `.instrument(span)`, or `span.in_scope(|| …)` for a synchronous section.
- Reading `Span::current()` *inside* the spawned future body and expecting it to be the parent — by the time the future runs, the parent has exited its span.
- Using `tokio::task::spawn_blocking` (or the `Handle::spawn_blocking`/`Runtime::spawn_blocking` method forms) and assuming the parent span is preserved — `spawn_blocking` moves work to a separate blocking-pool thread; the span is lost there too.
- Per-request context in a std `thread_local!`, written before an `.await` and read after it. Two mechanisms corrupt it, both silent. **Migration**: the task resumes on another worker and reads what another task left there. **Interleaving on one thread**: task A writes `tenant = 1` and yields, task B writes `tenant = 2`, A reads `tenant = 2` — so a current-thread runtime or `LocalSet` does not help. With tenant or auth data this is cross-request security contamination. Use `tokio::task_local!` (it travels *with the task*, and access out of scope fails loudly) or pass the context **explicitly**. `thread_local!` is acceptable only when no other task is polled on the thread between the write and the read, or when the context is restored on **every poll**.
- Logging PII through `{:?}` / `#[derive(Debug)]` / `tracing` fields — email, full name, phone, address, government ID, card number, IP. PII is a separate compliance class (GDPR / PCI / CCPA) from §B12's secrets, and the leak surfaces only at audit time. Classify the fields and redact them (a redacting newtype, `tracing` field filtering, a custom `Debug`).
- Recording secrets through `#[tracing::instrument]`: argument fields, explicit `fields(...)`, and `ret`/`err` events are **independent paths**.
  - `skip` / `skip_all` suppress arguments only: `#[instrument(skip_all, ret)]` still records a returned token, `#[instrument(skip_all, err)]` a secret-bearing error. Use `skip(password)` only when the other arguments may be logged, otherwise `skip_all` plus approved metadata such as `fields(operation = "login")`; an email is not automatically safe metadata.
  - `ret` uses `Debug` by default (or `ret(Display)`), `err` uses `Display` (or `err(Debug)`). Omit them, or redact the formatter actually used. With both, `ret` records the `Ok` value and `err` the `Err`; `ret` **alone** records the whole `Result`, an `Err` included (`tracing-attributes` `expand.rs`; the crate's doc note says otherwise).
  - Assert on captured spans **and** events for arguments, success and error paths, including `ret` alone on an `Err`. 🔴 for secret leakage (§B12); 🟡 for PII or payload volume (§E5).
- Untrusted input logged as `tracing::info!("... {} ...", user_input)`, `format!` or `println!` passes ANSI escapes and newlines through; only `{:?}` escapes them. In a **plain-text or terminal** sink this lets an attacker forge log lines or clear the terminal (JSON sinks are largely immune). Log such values with `{:?}` or sanitize them, and keep the subscriber patched: tracing-subscriber RUSTSEC-2025-0055, fixed in 0.3.20.

**REQUIRED**:
- Wrap spawned futures with the parent span: `tokio::spawn(my_fut.in_current_span())` (needs `use tracing::Instrument;`) binds the span that is *current* at the spawn site. Use `tokio::spawn(my_fut.instrument(parent_span))` when the parent is another span (captured before an earlier `.await`, stored in a struct, passed in). Both are correct.
- For `tokio::task::spawn_blocking`, capture the span explicitly and re-enter it inside the closure:
  ```rust
  let span = tracing::Span::current();
  tokio::task::spawn_blocking(move || {
      let _guard = span.enter();
      // ... sync work ...
  }).await?;
  ```
  This restores only the *span*. `tokio::task_local!` values do **not** travel into a `spawn_blocking` closure: capture tenant, auth, request-id and locale *before* the call and move them in. That failure is *loud* — `with`/`get` panic, `try_with`/`try_get` return `Err(AccessError)` — unlike the stale read of a std `thread_local!` above, whose values persist on the pooled thread.
- For nested spawns (a spawned task spawns another), repeat `.in_current_span()` at each spawn — the property is not transitive automatically without it.

## §E1. Serialism that need not exist — *Independent work done in sequence is latency you chose to pay.*

- **Where it shows up**: `let a = fetch_a().await; let b = fetch_b().await;` when a and b are independent; CPU-bound work (hashing, compression, parsing a large blob) inside an `async fn`; a data-parallel loop on one core; a task spawned per tiny item, whose scheduling costs more than the work.
- **The cheaper move**: independent futures → `tokio::join!`/`try_join!`, after proving independence (a shared `&mut` or lock makes them serial anyway). A dynamic set → `futures::stream::iter(..).buffer_unordered(N)` or a `JoinSet`, bounded (§B14). CPU-bound → `tokio::task::spawn_blocking` (mind the pool, §B11) or `rayon`. Data-parallel → `rayon`'s `par_iter` off the async worker (`rayon::spawn` + `oneshot`, bounded, with a panic policy, §B11). Batch tiny tasks.
- **Leave it when**: the awaits are genuinely dependent, the path is cold, or concurrency adds contention costing more than the serial latency saved. Concurrency changes cancellation — each branch must be cancel-safe (§B3).
- 🟡 — clippy won't see it; surface only on a hot / per-request path. Cross: §B3, §B11, §B14, §C8.
