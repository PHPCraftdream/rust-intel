# Rust Intel — Lifetimes & Public API Surface

> Sphere §B1, §C1, §C1a, §A3 of the **rust-intel** skill, group **Lifetimes and API**. Operating mode, blocking protocol, enforcement tiers (🔴/🟡/🟢), triggers, version pins and the category→module map live in `SKILL.md`.
> **Tiers in this file:** §B1a/b 🟡 · §C1 🔴 (blanket impl in pub API of a published library; rest is 🟡) · §C1a 🟡 · §A3 🟡. Derived from SKILL.md → Enforcement tiers (canonical).
> **Audit semantics:** 🔴 = report every occurrence; 🟡 = write-time discipline — report only load-bearing/non-obvious cases; 🟢 = clippy's, don't hand-report. Audit the *artifact* (a BANNED pattern present, a REQUIRED code artifact absent); process-REQUIREMENTs ("propose first", "ask the user") are not auditable findings.

---

## §B1. Lifetime laundering and lifetime leaking

Two distinct lifetime traps LLMs make with high frequency. They look similar from the outside (both involve `<'a>` in a signature where it shouldn't be) but the diagnostic and the fix are different. Treat them as separate sub-categories.

### §B1a. Lifetime laundering

**The trap**: one `'a` binds both an input and a cached output. The signature compiles in isolation, but the cache's element type captures the caller's input lifetime: every source ever inserted must outlive the cache.

**Why this happens**: the transformer's attention doesn't extend beyond the function body. Locally, `<'a>` looks elegant; the cross-function constraint is invisible.

**BANNED pattern (synthetic):**
```rust
fn lookup<'a>(s: &'a str, cache: &mut HashMap<String, &'a str>) -> &'a str { ... }
//                                                       ^^^ caller's `s` lifetime
//                                                       leaks into the cache type
```
It compiles, and calling it twice with different inputs works: the borrow checker shortens both borrows to a shared region while every source is alive. It fails when a shorter-lived source is inserted and the cache is used after that source is dropped.

**BANNED pattern (realistic — typical LLM output for "add caching"):**
```rust
use std::collections::HashMap;

fn first_word<'a>(s: &'a str, cache: &mut HashMap<String, &'a str>) -> &'a str {
    if let Some(cached) = cache.get(s) {
        return cached;
    }
    let word = s.split_whitespace().next().unwrap_or("");
    cache.insert(s.to_string(), word);
    word
}
```
It passes unit tests with one input, and even two same-scope calls. It fails the moment a *shorter-lived* source is inserted while the cache is used after that source's scope ends, because all entries share the cache's `'a`:

```rust
let mut cache: HashMap<String, &str> = HashMap::new();
{
    let short_lived = String::from("temporary input");
    first_word(&short_lived, &mut cache); // a borrow of `short_lived` enters the cache
}
// error[E0597]: `short_lived` does not live long enough — the cache's element type
// still holds `&'a str` values borrowed from it, and the cache is used again below,
// so `'a` must reach past `short_lived`'s scope.
let long_lived = String::from("another input");
let w = first_word(&long_lived, &mut cache);
```

This is the **intended constraint being enforced**, not a dangling reference that shipped: a cache of references cannot outlive a source it borrows from. A borrowed cache is **sound** and common when the input's lifetime deliberately bounds it: `HashMap<String, &'a str>` for one call's locals, or an arena whose `'arena` is part of the type's contract. The defect is only the shape where one `'a` ties the cache to *each call's* input while the API presents the cache as long-lived.

**Prompt triggers**: "add caching to this function", "memoize", "speed up by storing results", "build a lookup" — whenever an input-derived borrow is captured into a container that outlives the call, returned or written through an argument.

**REQUIRED**:
- Make the cache **own** the stored value (`HashMap<String, String>`), or borrow from a storage/arena lifetime proven to outlive the cache (`HashMap<String, &'arena str>`, where `'arena` is the arena's lifetime, not any single call's input).
- Calibration: **an owning cache is the common default because it removes the coupling, not a safety requirement.** A borrowed cache is legitimate when `'a` genuinely bounds it and the API shows that.
- Splitting into `<'input, 'cache>` is **not** a fix by itself: if the cached value borrows from the input, the compiler demands `'input: 'cache`, the same coupling. Separate lifetimes help only when the cached value does **not** borrow from the input.
- For the laundering shape only, write a comment showing a call that inserts a short-lived source and then uses the cache after that source's scope ends (the `E0597` above). Two same-scope calls do **not** expose it, and a function returning a reference from a single input needs no witness.
- Higher-Ranked Trait Bounds (`for<'a> Fn(&'a T) -> &'a U`) deserve extra care: do not drop `for<'a>` when generalizing.

### §B1b. Lifetime leaking through public APIs

**The trap**: a `'a` in a *public* signature that is an implementation detail. It is "zero-copy", but callers who *store or pass along* the result must track the lifetime in their own types. (Plain call sites need no annotations: elision writes them.)

**Distinct from §B1a**: laundering is *one `'a` binding too many things in one function*; leaking is *a `'a` in a `pub` signature that should not be public API*. Either can occur without the other.

**A tradeoff, not a safety rule — borrowed public returns are an idiomatic Rust "view" pattern**:
```rust
// Callers do NOT write explicit lifetime annotations here; elision handles the common
// call sites (`let doc = parse(s);` compiles with no lifetimes written):
pub fn parse<'a>(source: &'a str) -> Document<'a> { ... }
```
Returning a borrow is not a smell in itself. It costs *flexibility*: the result cannot be stored past its source without a clone. Owned or borrowed is an API-design preference (C-CALLER-CONTROL), but in a published library either is a visible commitment, so make it deliberately:

**REQUIRED**:
- Owned return types (`pub fn parse(source: &str) -> Document { ... }`) are the common ergonomic default: freely storable, at the cost of copying. A borrowed view is idiomatic where callers use the result immediately.
- If you return a borrowed view, document that the result borrows the input, and consider exposing both variants (`parse` returning owned + `parse_borrowed` returning the lifetime-parameterized version) so callers choose per use case.
- Note any `pub fn` with a non-`'static` output lifetime inline (at write time) so the user can confirm the lifetime is intentional, not residual.

## §C1. Blanket impls in public APIs (semver hazard)

**The trap**: *changing* a published blanket `impl<T: Display> Bar for T`. A new blanket impl conflicts with consumers' own impls (`E0119`); a narrower one breaks types that relied on it. The break surfaces months later on consumer CI. Shipping an unsealed blanket impl **at first release** is no break, but a permanent commitment to its coverage: make it deliberately and document it.

**REQUIRED in any `pub` API**:
- A blanket impl at **initial release** is a legitimate decision, sealed or not (`impl<T: Display> MyExt for T`), if you accept and document its coverage as contract. The 🔴 flag on it asks for a conscious decision; it does not call the pattern wrong.
- Seal when downstream must **not** implement the trait at all, or when you want to add or remove impls without `E0119` conflicts. If external implementations are intended, ship it **open** instead. The sealed form (a private supertrait), which then carries the blanket impl:
  ```rust
  mod sealed { pub trait Sealed {} }
  pub trait MyTrait: sealed::Sealed { ... }
  ```
  With rustc's allow-by-default `unnameable_types` enabled, this shape fires: `sealed::Sealed` is `pub` and reachable but cannot be named. `private_bounds` is not the lint here, so allowing it changes nothing. Add a documented `#[allow(unnameable_types)]` to the trait inside `mod sealed`; the pattern is not wrong. (Checked on 1.97.)
- Once **published**, adding a blanket impl or tightening bounds is a **major** breaking change. Sealing gives partial freedom: no conflicts with downstream impls, though narrower coverage still breaks callers. If growth is plausible and you did not seal, write per-type impls or an opt-in marker trait.
- For any public trait being added, explicitly state in a comment whether it is sealed or open to external impl.
- **Evolving a published trait — two separate breaks.** (1) A required method added to an **open** trait breaks every downstream `impl`: give it a default body, or release a major version. Sealing helps only from the first publication; sealing a published open trait is itself a major break (`trait_newly_sealed`). (2) A method that is not dyn-dispatchable — generic over types, no `self`, `Self` outside the receiver, `async fn`, `-> impl Trait` — strips dyn-compatibility unless it has `where Self: Sized`; an associated const strips it with no opt-out. Both appear only in a consumer's build. `cargo semver-checks` (`trait_method_added`, `trait_no_longer_dyn_compatible`) is the backstop.
- Apply the actual orphan rule (Reference, *trait implementation coherence*), not "foreign trait + foreign type is always banned". `impl<P1..=Pn> ForeignTrait<T1..=Tn> for T0` is legal when **at least one of `T0..=Tn` is a local type** and no *uncovered* type parameter appears before the **first** local one. A parameter is covered when nested inside another type (`Vec<T>`), except inside the *fundamental* constructors `&`, `&mut`, `Box`, `Pin` (`T` in `Box<T>` is uncovered).
  - Legal: `impl From<Local> for Vec<Local>`, `impl From<Local> for ForeignType`.
  - Banned: no local type (`impl From<String> for ForeignType`), or an uncovered parameter before it (`impl<T> ForeignTrait<Local> for T`).
  - Check the real shape before reaching for a wrapper.
- When a wrapper is required, newtype it: `pub struct MyWrapper(Foreign);` with the field **private by default** (coherence does not need it `pub`); expose accessors.
- A newtype needs **no** `#[repr(transparent)]` for type safety, and usually adds no cost beyond the field's own initialization and drop. `#[repr(transparent)]` is a **layout/ABI commitment** — the wrapper matches its field; use and document it only when you want that contract. It does **not** make `transmute` sound: §B5's validity, ownership, provenance and lifetime proofs still apply. Default `#[repr(Rust)]` promises no identical layout.

## §C1a. Missing `#[non_exhaustive]` on a published API's enums and structs

**The trap**: a public `enum` or `struct` in a *published* crate without `#[non_exhaustive]` freezes its shape: adding a variant or field later is a **major** break, because downstream `match` and struct literals stop compiling. The author sees nothing. LLMs omit the attribute, most damagingly on **error enums**. (§B6 is the *consumer* side.)

**REQUIRED in a published library** (not bin / internal / workspace-private crates):
- Mark a public `enum` — especially an error or protocol/event enum — `#[non_exhaustive]` when future variants are plausible, which is the default assumption for those kinds.
- Mark a public `struct` `#[non_exhaustive]` when future fields are plausible. That forbids downstream struct literals, so provide a deliberate **construction story**: a constructor or builder, `impl Default`, `From`/`Into`, or factory functions. Or declare the type **producer-only** (your crate creates it, consumers read it), as for results and errors. What is not OK is a type consumers should build and cannot.
- Enum-level `#[non_exhaustive]` reserves future **variants**, not **fields inside an existing variant**. Mark the growing variant itself (`enum Event { #[non_exhaustive] Connected { id: u32 }, ... }`) or wrap its payload in a non-exhaustive struct; otherwise a new field breaks patterns without `..`. The variant-level attribute blocks external construction and requires `..`, and blocks tuple-style patterns. **It does not hide positional fields**: `Event::Tuple { 0: value, .. }` still reads field 0, so inserting or reordering can silently change its meaning. Keep exposed indices, types and meaning, also in non-exhaustive tuple structs; named fields avoid the problem.
- Accept the cost: downstream must write a wildcard arm (`_ => …`) and `..` in patterns. That cost *is* the feature — it buys the right to grow the type without a major version bump.

**Calibration — do not slap it on everything**:
- Only the **public** surface of a **published** crate. In a binary, an internal module, or a workspace-private crate there is no external consumer, so the attribute is pure friction — skip it.
- Not for types complete by definition (`enum Direction { North, South, East, West }`, a fixed `struct Rgb { r, g, b }`): a forced `_ =>` arm there only hides bugs.
- Not for a **named-field** struct with **at least one private field**: downstream already cannot construct or exhaustively match it, so adding private fields is compatible (Cargo's SemVer guide). The attribute matters when **all fields are public**.
  - **Tuple structs differ**: in `pub struct Foo(pub i32, i32)` a field inserted before or between **public** indices shifts `foo.0`. Every public index must keep its position and type; insert only after the last public one.
  - That covers positional access only. A new field can also remove `Send`/`Sync` (`Rc<()>`, `Cell<T>`, a raw pointer), change derived `PartialEq`/`Hash`/`Ord`, or break a documented layout. Check those separately.
- It is **not** retroactive: adding `#[non_exhaustive]` to an *already-published, genuinely exhaustive* type (a struct with all fields public, or an enum without the attribute) is itself breaking. On a named-field struct that already has a private field it is no new break, though still a deliberate decision. Decide at first publication, and flag the decision inline.

This is the §C1/§A3 semver discipline applied to a type's *data shape* rather than its impls or visibility: every detail of a `pub` type's shape is a commitment unless you opt out of it up front.

## §A3. `pub` as a hammer for `E0603`

**The trap**: on `E0603` ("item is private") the cheapest fix is `pub`. It compiles and silently enlarges the public API: in a library every externally reachable `pub` item becomes a semver commitment; in a binary internal abstractions leak out of their module.

**REQUIRED**:
- On `E0603` ask first *where the call site lives*. Same crate: almost always `pub(crate)`. Parent module: `pub(super)`. Plain `pub` only when the item belongs to the public API.
- New types default to private. Promote to `pub(crate)` only when needed across modules; promote to `pub` only when intended as part of the public API.
- Never re-export types via `pub use` from a public module without confirming they should be part of the public surface.
- For library crates keep two questions apart. **Reachable**: an external crate can obtain a value or call the item, including through signature leakage (a public function returns or takes it). **Nameable**: an external crate can write a path to it — a chain of `pub` modules, a `pub use`, **a public type alias** (`pub type PublicS = hidden::S;`), or a public associated-type projection (`<Factory as Has>::Output`). Every nameable item is a semver commitment; an item that is neither is internal.
  - **The trap is reachable but not nameable**: a `pub` type behind a private module that a public function returns or takes. Callers write `let x = my_pub_fn();` and use its methods, so it is API without a path.
  - Enable two allow-by-default lints: `unreachable_pub` (an accidental `pub` that nobody can reach; silent on a leaked type) **and** `unnameable_types` (the leaked case). Treat the second as a **triage signal**: it ignores aliases (rust-lang/rust#120146, open) and associated-type projections, so a hit can be false and a clean run proves nothing. Silence a false hit with a documented `#[allow(unnameable_types)]`, or replace the alias with `pub use`.
  - Flag a newly `pub` item inline so the user can confirm it.

**BANNED**:
- Reaching for `pub` to silence `E0603` without considering `pub(crate)` / `pub(super)` / `pub(in path)` first.
- Adding `pub` to a struct field to silence an access error inside the same crate.

---
