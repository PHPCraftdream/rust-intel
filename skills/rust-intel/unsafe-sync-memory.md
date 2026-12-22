# Rust Intel — Unsafe: stack and arena, Send/Sync, variance, the C library’s own concurrency

> Sphere §B7, §B18, §B18a, §B25a of the **rust-intel** skill, group **Unsafe**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`. Siblings: `unsafe-core.md`, `unsafe-ffi-abi.md`.
> **Tiers in this file:** §B7 🟡 (🔴 when untrusted input sets the size, depth or quota) · §B18 🔴 · §B18a 🔴 · §B25a 🔴. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B7. Large stack allocations and arena pitfalls

**The trap**: `[u8; 1_048_576]` on the stack can overflow, especially in debug builds with their larger frames. Whether it does depends on the executing thread's budget, so the trigger is "a meaningful fraction of that budget", not "1 MiB always dies". `Box::new([0u8; N])` builds the array on the stack first; optimization may or may not remove that.

**The threshold to think in** is the thread's stack budget: **8 MiB for the Linux main thread**, **1 MiB for the Windows main thread** (a linker default), **2 MiB for `std::thread::spawn`**, **2 MiB for a tokio worker** — tasks share the worker's stack, so a deep async call chain competes for it (`Builder::stack_size`, `tokio::runtime::Builder::thread_stack_size`). **Default guideline**: keep routine stack values below ~64 KiB; one larger value in a shallow main-thread frame is fine if it is a small part of that platform's budget. It becomes a defect under recursion, a deep call chain or a reduced stack.

**BANNED**:
- A `[T; N]` that takes a meaningful fraction of the stack, passed or returned by value through a function chain, **especially** a recursive one or one on a spawned task's stack. A single large array in one shallow main-thread frame is judged by the guideline above, not banned.
- `Box::new([0u8; N])` for any N at risk — this is the trap: the array is built on the stack first and *then* moved to the heap, so the stack-overflow window is unchanged from the by-value form. Use `vec![0u8; N].into_boxed_slice()` or `Box::<[u8]>::new_uninit_slice(N)` instead.
- Recursive functions with large local arrays.
- **Unbounded recursion depth over input you don't control** — a recursive-descent parser or a tree/JSON/expression walk without a depth limit. A stack overflow is `SIGSEGV`/abort, **not** a catchable panic. Severity: 🔴 when an attacker can reach it (remote DoS), 🟡 otherwise.
  - **REQUIRED: a finite budget — input size, depth and total work — before the AST is built**, valid for its whole life: later traversal and the recursive `Drop` overflow too (§B4: write an **iterative** `Drop`). `serde_stacker` or an iterative walk are implementation choices within the budget, not substitutes: a growing stack still lets memory and work grow.
  - **A parser's own limit covers only parsing from text, and only the values it builds.** `serde_json`'s 128 guards `from_str`/`from_slice`, also through `#[serde(flatten)]` and `untagged`. A *skipped* unknown field is **not** depth-limited: `ignore_value` is iterative, so it cannot overflow the stack, but it accepts any depth. Stack safety is no depth check, and neither bounds input size, memory or work. The limit does **not** guard `from_value` on a `serde_json::Value` built in code, by another format, or with `Deserializer::disable_recursion_limit` (`unbounded_depth`), nor a `Deserialize` impl that recurses without consuming input (a recursive `untagged` enum, §B20).
  - Require `serde_json` ≥ **1.0.157**: before it, with the `raw_value` feature (enabled by axum 0.8, sqlx, deno_core through unification), a `"$serde_json::private::RawValue"` key re-parsed nested text with a fresh budget (RUSTSEC-2026-0650).
  - In a parser or `Deserializer` you write, the path that *skips* an unknown field needs the same depth budget, or must be iterative and count toward the size and work budget: otherwise the payload hides under an ignored key.
  - `serde_yaml` had an alias/anchor recursion abort, fixed in 0.8.4 (RUSTSEC-2018-0005), and is unmaintained.
- `Vec::with_capacity(n)` / `vec![0u8; n]` / `String::with_capacity(n)` / `Vec::reserve(n)` with `n` from untrusted input (a length prefix, `Content-Length`, a count field): `n = u32::MAX` exhausts memory in one allocation. Tests on small `n` pass. Severity: 🔴 when an attacker can reach it (remote DoS), 🟡 otherwise.
- **Decompression bomb**: `GzDecoder::new(compressed).read_to_end(&mut out)?` (gzip/zlib/deflate/zip/tar) turns ~1 KiB into gigabytes with **no attacker-controlled integer in the code**. Capping the compressed body (`Content-Length`, the `zip` crate's internal `.take(compressed_size)`) is **false safety**; `flate2` has no output limit and size hints lie (CWE-409). REQUIRED: limit the decoder's *output* and fail when it is hit: `let mut limited = GzDecoder::new(compressed).take(MAX + 1); limited.read_to_end(&mut out)?; if out.len() as u64 > MAX { return Err(/* bomb */); }`. Severity: 🔴 when an attacker can reach it (remote DoS), 🟡 otherwise.
- **Extracting a multi-entry archive without an *aggregate* quota.** A per-entry cap still allows a million tiny entries (disk, inodes) or nested archives. Cap **total bytes, entry count and nesting depth**, from one shared budget. (Path traversal and links are the other half, §C2's `Path::join` bullet; both apply.) Severity: 🔴 when an attacker can reach it (remote DoS), 🟡 otherwise.

**REQUIRED for heap-allocated buffers**:
- `vec![0u8; N].into_boxed_slice()` — guaranteed heap, zero-initialized, stable Rust.
- `Box::<[u8]>::new_uninit_slice(N)` (Rust 1.82) + `.assume_init()` when zeroing is wasted work, with a `// SAFETY:` block (§B5). **Only** sound when the buffer is filled by an API documented to accept uninitialized memory — an out-pointer or FFI callee that overwrites the whole allocation (§B25). **Not** with `read`/`read_exact`: they take `&mut [u8]`, and a reference to uninitialized bytes is UB even if every byte is later written (a green Miri run does not clear it), and a safe `Read` impl may read the buffer. (`Read::read_buf`/`BorrowedBuf` solve this but are nightly-only: `#[unstable(feature = "read_buf")]`, 2026-12-22.) For plain `Read` use `vec![0u8; N]` or `bytes::BytesMut::zeroed(N)`, which also keeps the tail after a short read safe.
- `bytes::BytesMut::zeroed(N)` for buffers headed into `tokio::io`.
- For untrusted recursive input enforce the budget above; within it use depth-checked recursion or an iterative walk with a bounded worklist, and cover later traversal and teardown (§B4). Moving the call stack into a `Vec` bounds neither memory nor work.
- Clamp any allocation size from untrusted input first (`if n > MAX_LEN { return Err(...) }`), and prefer incremental growth or `Read::take(limit)` / `Iterator::take(limit)` to preallocating a wire-supplied size.
- **Compute a `count * item_size` budget with `checked_mul` before clamping it.** In release `count * size_of::<Record>()` (or `width * height * 4`) wraps to a *small* product that **passes** `if bytes > MAX { .. }`, and then the original `count` OOMs (CWE-190 → CWE-789). The clamp *looks* correct (§B26).

## §B18. Manual `unsafe impl Send` / `unsafe impl Sync`

**The trap**: a type with a raw pointer, FFI handle or `Rc<T>` fails `tokio::spawn`'s `Send` bound, and the LLM writes `unsafe impl Send for MyType {}`. It compiles and passes tests at low concurrency; under contention the unsynchronized access races. A correct compile-time refusal became a run-time data race.

**BANNED**:
- `unsafe impl Send for MyStruct {}` or `unsafe impl Sync for MyStruct {}` without a `// SAFETY:` proof of the relevant ownership, access, thread and destruction constraints.
- Manual `Send`/`Sync` for a raw-pointer owner/view without proving the corresponding ownership, aliasing, thread-access and destruction requirements. Synchronization is one possible proof, not a requirement for a uniquely owned transferable value.
- `static mut COUNT: u64 = 0;` mutated as `unsafe { COUNT += 1 }` from several threads (or a signal/interrupt handler) "because it's just a counter": a data race. Edition 2024's `static_mut_refs` lint covers only *references*; direct reads and writes still compile. Between threads use `AtomicU64` / `Mutex` / `OnceLock`; in a signal handler only lock-free atomics, because a lock that the interrupted thread already holds deadlocks; on bare metal `critical_section::Mutex<RefCell<_>>`.
- Manual `Send` for a type whose field is `Rc<T>` "because the Rc is never cloned across threads in practice" — if the field is morally `Arc`, fix the field, do not lie via `unsafe impl Send`.

**REQUIRED**:
- Prove `Send` and `Sync` separately in `// SAFETY:`. A Box-like unique owner may be `Send` when `T: Send` and it may be used and destroyed on the other thread; no lock is needed. Sharing `&T` needs `T: Sync`. State the bound on every generic impl: a view that acts like `&T` is `Send` only if `T: Sync`; a lock or cell that gives out `&mut T` or `T` through `&self` is `Sync` only if `T: Send`, and also `T: Sync` if it allows concurrent `&T` (as `RwLock` does). Aliased mutable state needs synchronization, and a lock does not cover aliases outside its protocol. A value that is only reached through `&mut self` or by value needs no `unsafe impl Sync` at all: wrap it in `std::sync::SyncView` (Rust 1.101; the `sync_wrapper` crate before that).
- `NonNull<T>` is `!Send`/`!Sync` and covariant, and proves nothing about threads or ownership. A per-handle lock helps **only if the handle may be used and destroyed on the calling threads**; library-global state, reentrancy and thread affinity are separate (§B25a). A mutex cannot make a main-thread-only destructor callable on a worker. Keep `!Send`/`!Sync` where required, or marshal the calls to an allowed thread.
- Surface every manual `unsafe impl Send` / `unsafe impl Sync` in the post-flight summary.

## §B18a. Variance and `PhantomData` soundness in raw-pointer wrappers

**The trap**: a type built on `*const T` / `*mut T` / `NonNull<T>` gets its **variance**, **drop-check** or **auto-traits** wrong through a wrong or missing `PhantomData`. The hole is **not in any `unsafe` block**: the compiler derives variance silently from the fields, so a flawless `// SAFETY:` comment can sit in an unsound type. Safe Rust cannot have this problem; it starts with the raw pointer. This is §B5's relational class made concrete.

**Why it bites**: if the type is covariant and it gives out `&mut T` either **without an exclusive borrow of the container** or from storage it only **borrows**, a lifetime substitution lets safe callers reach a dangling value. A covariant owner such as `Vec<T>` is sound because it owns its elements and yields `&mut T` only through `&mut self`: audit ownership and the access path, not the return type. Audit drop-check separately: an explicit generic `Drop` already makes Rust assume the parameters are used, so missing `PhantomData<T>` is **not by itself a hole** there. `#[may_dangle]` needs its own proof.

**REQUIRED** for any type holding a raw pointer / `NonNull` / using internal `unsafe`:
- **Inspect the fields and `Drop` before adding a marker.** `*const T`/`NonNull<T>` are covariant, `*mut T` invariant, raw pointers `!Send`/`!Sync`; an explicit generic `Drop` constrains drop-check. Add `PhantomData` only for a constraint nothing else encodes, and record why none is needed otherwise. A non-owning view still needs its lifetime. A drop-check proof says nothing about variance or auto-traits.
- Where a `PhantomData` *is* needed, choose it to match the *real* ownership and access:
  - `PhantomData<T>` — **covariant** in `T`, with drop-check ownership. For a type that **owns** the data and hands out `&mut T` **only through `&mut self`**: the `Vec<T>` / `Box<T>` pattern.
  - `PhantomData<&'a T>` — **covariant** in both `T` and `'a`; a shared, read-only view. The default starting point for non-owning wrappers.
  - `PhantomData<&'a mut T>` — **invariant** in `T`, covariant in `'a`. For a **borrowed view** that hands out `&mut T` by any route, `&mut self` included (`slice::IterMut` is invariant for this reason), for any type that hands it out **through a shared route**, or where sub/supertype substitution must otherwise be forbidden; it prevents the use-after-free above. Only a type that **owns** its `T`s and yields `&mut T` through `&mut self` alone can stay covariant.
  - Ownership **and** invariance: `PhantomData<T>` plus `PhantomData<fn(T)>` (contravariant) or `PhantomData<Cell<T>>` (invariant, `!Sync`). `PhantomData<T>` alone is **not** invariant.
  - `PhantomData<fn(T) -> T>` — invariant in `T`, `Send + Sync` regardless of `T`, no drop-check. Correct only for the rare marker case; never as a reflex.
- State the chosen variance and *why* in the type's doc / `// SAFETY:` comment — variance is an invisible part of the type's contract, so write it down like any other invariant.
- Where variance is load-bearing for soundness, add a `compile_fail` doctest that attempts the illegal lifetime substitution, so a future edit that flips variance is caught by the test suite, not by a user's UAF.
- `NonNull<T>` is the right field type for the null-niche, but note it is `!Send`/`!Sync` **and covariant** in `T` — it does not make the variance decision for you. Prefer audited safe abstractions (`bytemuck`/`zerocopy`) over re-deriving variance by hand wherever they fit.

🔴 — surface every hand-rolled raw-pointer wrapper's variance / `PhantomData` / auto-trait decision — including why its fields and `Drop` implementation need no additional marker when that is the conclusion — alongside the §B18 manual-`Send`/`Sync` items.

## §B25a. The C library's own concurrency contract (not your wrapper's data)

**The trap**: the LLM wraps a C library and calls it from many tasks or threads, but soundness depends on code it did **not** write: is the library thread-safe or reentrant, and what does it demand of `init` and globals? §B25 is about your boundary code; this is about theirs. The usual §B18 fix **masks it**: `Arc<Mutex<RawHandle>>`, or one handle per thread, protects *the wrapper's data* while two handles still race on the library's process-global state.

**Why it bites**: the library has hidden global state — `errno`-style globals, `getenv`/`setenv`, a config struct, a shared scratch buffer, a one-time init (`curl_global_init`, OpenSSL <1.1 locking callbacks, `Xinit`). Light multi-threaded tests pass; production segfaults. **CVE-2020-26235** (RUSTSEC-2020-0071/0159): `time`/`chrono` called `localtime_r`, which reads `TZ` via `getenv`, racing a `setenv` elsewhere; it shipped for years.

**BANNED**:
- `unsafe impl Send`/`Sync` for an FFI handle (or calls spread across threads) **without citing the library's documented thread-safety level** in `// SAFETY:`. "Each thread owns its own handle" does **not** establish that the *library* may be called concurrently.
- Per-handle locks (`Arc<Mutex<RawHandle>>`) around a **non-thread-safe or non-reentrant** C library called from several threads: they do not serialize its *global* state.
- Reading `std::io::Error::last_os_error()` (or `errno`) **after** any intervening call — logging, an allocation, another FFI call — that may overwrite it.
- `unsafe { std::env::set_var(...) }` / `unsafe { std::env::remove_var(...) }` anywhere but the very top of `main`, before any thread or runtime exists. The environment is process-global C state, and any concurrent reader races the write (the CVE above); `#[tokio::main]` has started its workers before your code runs. The `// FIXME: Audit that the environment access only happens in single-threaded code.` comment (older: `// TODO:`) that `cargo fix --edition` leaves is a **prompt to audit, not an audit**. REQUIRED: set variables at the top of `main`, or pass the value explicitly. A Rust-side lock does **not** help: C libraries don't take it. The exception is Windows, where the OS API is thread-safe. Elsewhere the required `// SAFETY:` proof of single-threadedness is a §B5 block-and-ask.

**REQUIRED**:
- **Audit allowed threads, concurrency, reentrancy and initialization before choosing `Send`/`Sync`.** They are independent: per-handle serialization needs documented distinct-handle concurrency; global state needs a process-wide protocol; init-once needs initialization before use. A mutex or `OnceLock` answers only its own part. Cite the rule for each wrapped operation.
- **Check thread affinity separately from serialization.** A library may require creation, use, callbacks or destruction on one thread (GLFW: the main thread). A global mutex cannot authorize the wrong thread, and a dedicated worker does not replace a mandated main thread. Marshal every restricted call there, teardown included. A `Send` proof covers where destruction may run; a `Sync` proof covers what a caller on another thread may do.
- Capture `Error::last_os_error()` **immediately** after the FFI call whose failure you are inspecting, before any other call runs, and store the value — do not let logging, allocation, or a second FFI call sit between the failing call and the `errno` read.
- If the library documents callbacks delivered from its own threads (see §B25's callback-lifetime rule), the context's contents and any shared state they touch fall under this same contract — audit it here, not just at the `Send` impl.

🔴 — surface every FFI wrapper that spreads calls across threads/tasks without a proved, cited library contract covering concurrency and thread affinity (including destruction), alongside the §B18 manual-`Send`/`Sync` items.
