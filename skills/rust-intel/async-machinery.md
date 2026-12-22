# Rust Intel — Async: futures machinery (AFIT, Pin, Waker, bridging, tokio primitives) and runtime coherence

> Sphere §B15, §B15a, §B15b, §B15c, §B15d, §B15e, §C3 of the **rust-intel** skill, group **Async**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `async-locks-cancel.md`, `async-tasks-blocking.md`.
> **Tiers in this file:** §B15a/c/d/e 🟡 · §B15b 🔴 (Pin::new_unchecked) · §C3 🟡. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B15. Advanced async pitfalls (AFIT, Pin, Waker, block_on)

Narrow, high-impact traps of non-trivial async code. Each compiles in isolation and fails in production or under composition. `§B15` means all five sub-sections; `§B15a`–`§B15e` name one.

### §B15a. Async fn in traits (AFIT vs RPITIT)

**AFIT vs RPITIT — terminology matters, they are not interchangeable:**

- **AFIT** (async fn in trait) — `trait Foo { async fn bar(&self) -> T; }`, stable since Rust 1.75. The method returns an anonymous `impl Future` whose `Send`-ness is **not bounded in the trait signature**, and `+ Send` cannot be added to an `async fn`. rustc's warn-by-default `async_fn_in_trait` flags it on a `pub` trait. The trait and its impls compile, and `tokio::spawn(x.bar())` then fails for one of three independent reasons: (1) **`dyn`** — the trait is not `dyn`-compatible, so there is no `x: &dyn Foo` at all (last table row). (2) **`Send`** — in generic code (`T: Foo`) the future is not known to be `Send`; with a concrete type the compiler sees through it. (3) **`'static`** — the future of `bar(&self)` borrows `x`, while `spawn` needs a `Send + 'static` future and output: move an owned value or an `Arc` in, `tokio::spawn(async move { x.bar().await })`.
- **RPITIT** (return-position impl trait in trait) — `trait Foo { fn bar(&self) -> impl Future<Output = T> + Send; }`. It can state bounds on the future, so use it when the methods will be spawned onto `tokio`. AFIT desugars into it, but only RPITIT can write `+ Send`: do not treat the two as interchangeable in source.

**Decision table for async-returning trait methods**:

| Need | Use |
|---|---|
| Internal trait, no `tokio::spawn`, single executor | Plain **AFIT** (`async fn bar(&self) -> T`). |
| Method must be `Send` for `tokio::spawn` | **RPITIT** with explicit `+ Send`. |
| Library trait, want both Send-bounded and non-Send variants | `trait-variant`. The **two-name form** `#[trait_variant::make(SendName: Send)]` adds a Send-bounded variant beside the untouched original, plus a blanket `impl<T: SendName> Name for T`. The one-name form `#[trait_variant::make(Send)]` **rewrites the original trait in place**; no non-Send trait remains. |
| Need `dyn Trait` (trait objects) for async methods | `async-trait`, which boxes every call. AFIT and RPITIT traits are not `dyn`-compatible on stable; without a crate, write the method to return `Pin<Box<dyn Future<Output = T> + Send + '_>>`, which is what `async-trait` generates. `dyn` support is a nightly experiment (`async_fn_in_dyn_trait`, rust-lang/rust#133119) with no accepted RFC found: check its status before relying on it. |

**REQUIRED**:
- Pick the construct deliberately and state it in a comment on the trait: `// AFIT (no Send)`, `// RPITIT + Send`, `// trait-variant`, or `// async-trait (dyn)`.
- Note each async-returning trait method inline (at write time), with the syntax used and whether `Send` is bounded.
- Never describe RPITIT as "AFIT with a Send bound" in source comments — pick the form deliberately (the desugar-vs-written-syntax reason is in the terminology note at the top of this sub-category).

### §B15b. Manual futures machinery (Pin, Waker)

**`Pin::new_unchecked` without justification**: it is `unsafe` because it asserts that the pointee will never move again. LLMs reach for it when they don't understand `Pin`. Use `Box::pin(...)`, the `pin!` macro or `pin-project` wherever they work.

- Default to `Box::pin(future)` (owning, heap-allocated, `Pin<Box<T>>`) or the `pin!` macro (borrowing, stack-allocated, `Pin<&mut T>`). LLMs frequently mix these up when adapting examples — they have different lifetimes and different ownership. State which one you mean.
- `Unpin` is an auto-trait, and most types have it, which makes `Pin<&mut T>` effectively free to use. Pinning matters only for `!Unpin` types: futures with internal references, generator state machines, `PhantomPinned`. Don't confuse "this code involves a `Pin`" with "this type is `!Unpin`".
- For projecting through `Pin`, use the `pin-project` or `pin-project-lite` crate, never manual `Pin::new_unchecked`.
- `Pin<Box<dyn Future>>` is rarely the right answer for a return type — usually `impl Future` works; reserve the boxed form for type erasure (`dyn` async traits, §B15a; heterogeneous collections).
- Every `Pin::new_unchecked` requires a `// SAFETY:` block proving the pointee is genuinely never moved (per §B5) — and the type must actually be `!Unpin` for the assertion to mean anything.

**Forgotten Waker in manual `Future::poll`**: returning `Poll::Pending` without registering the task's `Waker` hangs the task forever, because the executor does not poll spontaneously. Registration must also be *ordered* against completion: one that lands between "not ready" and storing the waker wakes nobody.

- Before any `return Poll::Pending`, arrange a re-poll. When *this* future owns the completion source, close the check/complete/register race with one of these protocols:
  - **register-then-check**: store `cx.waker().clone()` into the shared waker slot FIRST, then read the readiness state; if it is already ready, return `Poll::Ready` now (the stored waker is never called or is called redundantly — a spurious wake is legal and costs one extra poll).
  - **check/register/recheck**: read the state, store the waker, then re-read the state; if the recheck sees ready, return `Poll::Ready` instead of `Pending`.
  - **a lock/atomic protocol with the same ordering**: completion publishes readiness (a `Release` store, or a write under the mutex) *before* it takes the waker slot, and poll registers the waker *before* its final `Acquire` read. `futures::task::AtomicWaker` implements exactly this; prefer it to a hand-rolled slot.
  The naive shape — observe "not ready", store the waker, return `Pending`, with nothing re-read after the store — is the banned completion-between-check-and-register shape even though a waker was "eventually" stored.
- When the implementation delegates to a child future (`self.inner.poll(cx)`) or otherwise self-schedules before returning `Pending`, confirm the delegated call itself registers the waker and don't add a redundant clone of your own.
- Default to combinators (`async/.await`, `FutureExt`, `tokio_util::sync::PollSender`) rather than manual `Future` impls.
- If hand-rolling is unavoidable, write a comment naming who will call the stored waker, under what condition, and which of the protocols above closes the race.

**Hand-written `poll_write` / `poll_flush` / `poll_shutdown` that loses `Pending` or skips its own buffer**: a `Poll<io::Result<()>>` has three outcomes, and only `ready!(…)?` handles all three. hyper discarded a `poll_flush` result with `let _ =` and shut the connection down with data still buffered: HTTP 200, `Content-Length` about 14.9 MB, about 219 KB delivered, no server log (Cloudflare, 2026-06-22; hyperium/hyper#4018). It needs a full socket buffer — a slightly slower reader — so local tests and `curl` never showed it.

- BANNED: `let _ = self.poll_flush(cx)?;` / `let _ = inner.poll_write(cx, buf);` — `?` keeps the error and throws `Pending` away, and the state machine advances as if the bytes were written. Require `hyper` ≥ 1.11.1: 1.11.0 has the #4018 fix, 1.11.1 fixes a second lost flush from 1.10.0 (hyper#4143). "Every byte is in my buffer" is not "the write completed".
- BANNED: a wrapper's `poll_shutdown` that forwards to the inner writer without first draining its own buffer — `ready!(self.as_mut().poll_flush(cx))?;` comes before the inner shutdown.
- BANNED: `cx.waker().wake_by_ref(); return Poll::Pending;` as "try again" when no progress is possible — a busy loop that pins a core. Return `Pending` only after the inner poll has registered the waker (the protocols above).
- Dropping a `tokio::io::BufWriter` with buffered data: unlike `std::io::BufWriter` (§C4) it **discards** the buffer. Call `flush().await?` or `shutdown().await?` on every exit path, errors included (§F3). `tokio::fs::File` needs `flush().await?` too: its `write` "will return before the write has finished", and only the next operation reports a failure.
- REQUIRED test: a mock writer that accepts N bytes and then returns `Poll::Pending` before accepting the rest (`tokio_test::io::Builder` with a `wait`, or a hand-rolled `AsyncWrite`), asserting that every byte reaches the sink before shutdown completes.

### §B15c. Sync↔async bridging

**`block_on` inside an async runtime** — the two functions people reach for behave differently, and the difference is the trap:
- `tokio::runtime::Handle::block_on` (and `Runtime::block_on`) called on a thread that is driving async tasks **panics on every flavor**, from a spawned task or from `Drop` on a worker: "Cannot start a runtime from within a runtime. This happens because a function (like `block_on`) attempted to block the current thread while the thread is being used to drive asynchronous tasks." A test catches it.
- `futures::executor::block_on` is a **different function** that knows nothing of tokio's runtime. It panics only on re-entry, when a `futures` executor is already running on this thread (another `block_on`, or `LocalPool::run_until`); tokio's context alone does not trigger that guard. Inside a tokio task it blocks the worker. On a multi-thread runtime it usually completes by luck, because another worker drives the timer or I/O. On `current_thread` it hangs silently unless the future needs nothing from the parked reactor. **On any flavor even a lock nobody holds can hang it**: once the task's cooperative budget is spent, the tokio primitives that take part in cooperative budgeting (mutexes, semaphores, channels, timers, sockets; not `Notify`) return `Pending` and defer their wakeup to the scheduler this thread is blocking. A silent hang is worse than a panic: tests may not catch it.
This happens when an LLM writes a sync-looking helper that internally calls `block_on`, then invokes it from async code.

- Inside async code, use `.await`, not `block_on`.
- For blocking or CPU-bound work inside async, use `tokio::task::spawn_blocking` (a separate thread pool, any flavor) or `tokio::task::block_in_place` (the current worker; its other **tasks** move to another thread).
  - **`block_in_place` panics on a current-thread runtime and inside a `LocalSet`, even on a multi-thread one.** `#[tokio::test]` is current-thread by default (as is `#[tokio::main(flavor = "current_thread")]`), so this is easy to hit; use `spawn_blocking` when the flavor is not guaranteed.
  - **A sibling branch of `join!`/`try_join!` is not a sibling task.** All branches are polled as one task, so while one is inside `block_in_place` the others stop. If the blocking call waits for something a sibling branch produces, it deadlocks: use `spawn_blocking`, or `tokio::spawn` the dependency.
  - On a thread that is polling tasks, the only exception to "never `block_on`" is `block_in_place(|| Handle::current().block_on(fut))`, on a multi-threaded runtime outside a `LocalSet`. Every other `block_on` there is banned.
  - On a thread that polls no task — a `std::thread` or a `spawn_blocking` closure — `handle.block_on(fut)` is allowed. On a `current_thread` runtime I/O and timers then progress only while another thread is inside `Runtime::block_on`.
- If a helper function is shared between sync and async callers, prefer making the helper async and forcing sync callers to bridge explicitly.

### §B15d. `Stream` vs `Iterator`

**`Stream` vs `Iterator`**: `Iterator::next(&mut self) -> Option<Item>` is synchronous; `futures::Stream::poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Item>>` must be polled. LLMs write `for x in stream { ... }` (illegal) or call `.next().await` without importing `StreamExt`.

- Use `futures::StreamExt` or `tokio_stream::StreamExt` to get adapter methods (`.next()`, `.collect::<Vec<_>>()`, `.map`, `.filter`, `.then`).
- For async iteration: `while let Some(x) = stream.next().await { ... }`, not `for x in stream`.
- Choosing the extension trait matters: `tokio_stream::StreamExt::next` returns the same shape as `futures::StreamExt::next`, but `tokio_stream` adds tokio-specific combinators (`.timeout(...)`, `.chunks_timeout(...)`). Pick one per module and stick with it.

**BANNED**:
- Dropping a half-consumed `Stream` without stating that buffered items are lost. (Dropping `tokio_stream::wrappers::ReceiverStream` signals the sender; with `BroadcastStream` in-flight items are gone.) If they must be consumed, do **not** drain in `Drop`: draining is async (§B22). Provide `async fn close(self)` that closes the stream and drains with `.next().await` until `None`. tokio's `mpsc::Receiver` is the model: "after calling `close()`, `recv()` must be called until `None` is returned". On tokio < 1.55.0 put a timeout on that drain: `close()` racing a queued `reserve()`/`send()` could lose a permit, and `recv()` then never returned `None` while a `Sender` lived (tokio#8934).

### §B15e. tokio sync / timing primitives

**BANNED**:
- `notify.notified().await` with **several concurrent waiters and a condition check**: two waiters check the condition, both `notify_one()` calls fire, only one permit is stored, and the second waiter sleeps forever with its predicate true. Creating and `pin!`-ing a `Notified` future does **not** arm it for `notify_one()`; `.enable()` (or the first poll) does. A single `if` is not enough either: another waiter can consume the state between the wakeup and the resumption. Enable before the check, **inside a loop** that replaces the spent future:
  ```rust
  let notified = notify.notified();
  tokio::pin!(notified);
  loop {
      notified.as_mut().enable();        // (re)arm BEFORE the check — closes the check/enable race
      if condition() {                   // predicate re-checked on EVERY iteration
          break;
      }
      notified.as_mut().await;           // consume one wakeup
      notified.set(notify.notified());   // spent future replaced — never re-polled
  }
  ```
  Both halves matter: `enable()` catches a `notify_one()` that lands between the check and the await; the loop re-checks after every wakeup. Never re-`.await` a completed `Notified` future — replace it with `set(notify.notified())` (tokio's own example, docs.rs/tokio/latest/tokio/sync/struct.Notify.html). Negative control: with one item, a second waiter woken after the first consumed it must go back to sleep.
  With **at most one waiter** `enable()` is not needed, because a `notify_one()` before the await stores a permit that the next `notified().await` consumes (tokio: the lost wakeup "can only happen if there are two concurrent calls to `recv`"). The loop still is, because that permit may be stale: `while !condition() { notify.notified().await; }`. `enable()` is needed for several waiters, and care is needed for `notify_waiters()`, which stores no permit: it wakes only `Notified` futures that already exist.
- `tokio::select! { ... }` without `biased;` when one arm must win (shutdown over data). By default the first branch to check is random on each poll: fair, but without priority, so a ready shutdown arm sometimes loses.
- `loop { iv.tick().await; do_work().await; }` with `tokio::time::interval(period)`, assuming the first `do_work` runs after `period`: the **first** tick returns **immediately**. And the default `MissedTickBehavior::Burst` fires all missed ticks back-to-back after a delay, a load spike.
- Waiting on `tokio::sync::watch` for a value that is already there. `borrow()` returns the latest sent value, or the **initial** one before any `send`; the value present when the receiver is created (`watch::channel(initial)` or `subscribe()`) is already marked **seen**, so `changed().await` waits for the next `send`. In `while changed().await.is_ok() { let v = rx.borrow_and_update().clone(); ... }` use `borrow_and_update()`, not `borrow()`. This loop **skips the value present at creation**; if you need it, call `borrow_and_update()` once before the loop.
- Re-polling a completed future in `pin!(op); loop { select! { r = &mut op => ..., _ = tick.tick() => ... } }`: after `op` resolves, the next iteration panics with `'async fn' resumed after completion` (a completed `tokio::time::Sleep` does not panic but can be ready every time, so the loop spins). A `select!` whose arms are *all* disabled and that has no `else =>` panics too (`all branches are disabled and there is no else branch`). Fix: a `done` flag with `, if !done`, an `Option` set to `None` on completion, `fuse()`, or `break` on completion.

**REQUIRED**:
- For arm-priority, use `tokio::select! { biased; _ = shutdown.cancelled() => ..., msg = rx.recv() => ..., }` — top-to-bottom priority is now deterministic. Make `shutdown` a `CancellationToken`, which stays cancelled; a `Notify` future recreated on each iteration misses a `notify_waiters()` sent while the handler runs. Fairness becomes your job: put the rarely-ready arm first, because an always-ready arm above it starves everything below.
- For "do X every N": either consume and discard the first immediate tick, or use `tokio::time::interval_at(Instant::now() + period, period)`, and set `MissedTickBehavior::Delay` (at least one `period` between ticks; the schedule shifts) or `Skip` (stays on multiples of `period` from the start; drops missed ticks) explicitly rather than relying on the `Burst` default.

## §C3. Async runtime and ecosystem coherence

**The trap**: mixing `async-std` types with `tokio` dependencies (`async-std` is itself discontinued, RUSTSEC-2025-0052), or using `tokio::fs` on `wasm32-unknown-unknown`. It may compile if features align, and is broken at run time.

**REQUIRED**:
- Verify the runtime once at the start (`Cargo.toml`). Do not mix `tokio` and `async-std` in one crate without an explicit reason. `async-std` is **discontinued** (RUSTSEC-2025-0052; the advisory names `smol`): migrate, don't just separate.
- For `wasm32`, scope every claim to the target triple and enabled features; "WASM is unsupported" is wrong. tokio (`WASM support` in its crate docs): without `tokio_unstable` only `sync`/`macros`/`io-util`/`rt`/`time` build, and any other feature, `full` included, fails to compile; with it, `tokio::net` is available on WASI, with socket-creation caveats on `wasip1`; 1.55.0 added `wasm32-wasip3` and `net` on Emscripten, which has its own wider set.
  - `wasm32-unknown-unknown` (browser): no threads, no blocking I/O, no `tokio::time::sleep` (use `gloo-timers`), and `std::time::Instant::now()`/`SystemTime::now()` **panic** (§B27) — use `web_time::{Instant, SystemTime}`.
  - `wasm32-wasip1`/`wasip2`: tokio's subset, `tokio::time::sleep` and the std clocks work. "Works on WASI" and "works in a browser" are different claims.
- For `#![no_std]` crates: no `String` or `Vec` without `extern crate alloc`; no `std::*` paths.
- For embedded with `embassy` or `embedded-hal-async`: do not mix with `tokio`-flavored APIs.
