# Rust Intel — Semantic Conformance

> Sphere §F1–§F4 of the **rust-intel** skill, group **Semantic conformance** — defects of *meaning*: code that compiles, passes its own tests and clippy, and implements the wrong thing. Not found by pattern-matching; see SKILL.md → "Tier F — how to review for meaning".
> **Tiers in this file:** §F1 🔴/🟡 · §F2 🔴/🟡 · §F3 🟡 (🔴 when attacker-extendable) · §F4 🟡. Derived from SKILL.md → Enforcement tiers (canonical); the conditional-🔴 rule is restated in the "Tier F — how to review for meaning" section there.
> **Audit semantics:** the finding here is often an *absence* (a mandated state not handled, a missing round-trip test, an unenforced guarantee). Name the reference it is absent *from* — "the spec requires X (section), the code has no path for X" — never a bare "looks incomplete".

---

## §F1. Spec / reference conformance — *self-consistent, green, and wrong*

**The trap**: the code names an external source of truth — an RFC, a file format, "a port of <upstream>" — and diverges from it: a field in the wrong order or width, a flipped endianness, a length prefix counting bytes where the spec counts elements, a state machine that absorbs rare transitions in `_ =>`, an error mapped to the wrong code. The tests share the misreading and pass. It surfaces only against a *real* counterpart, when the wrong format may already be stored or deployed.

**BANNED**:
- Implementing a named spec/format from memory of how it "usually works", without the reference text (or reference implementation) at hand. A protocol detail recalled is a protocol detail guessed.
- A `match` on a protocol state / opcode / message type with a `_ => ` (or `_ => unreachable!()` / silent-ignore) arm covering values the spec defines. Wildcards are for values the spec leaves reserved, and then the arm implements the mandated behavior (reject? ignore? echo?) with a comment citing the section.
- Verifying conformance by round-tripping against your own implementation only (`assert_eq!(decode(encode(x)), x)` proves inverse-consistency — §F4 — not conformance; both halves can share the same misreading).
- "Compatible with X" in docs/README when no test exchanges bytes with X itself, X's reference implementation, or X's published test vectors.
- Silently extending or restricting the spec ("we also accept...", "we never send...") without a `// DEVIATION from <spec §>: <what and why>` comment. Undocumented deviation is indistinguishable from a bug.
- **Accepting an interface element of the reference and not implementing it** — an option, config key, header, field or opcode that is parsed (a `clap` `Arg`, a serde field, a `match` arm) but never acted on, so the call succeeds with default behavior. uutils 0.2.2 `date -r <file>` (Ubuntu 25.10, Launchpad #2127970) printed the *current* time: backup scripts skipped backups and unattended upgrades never ran, without an error. REQUIRED: every accepted option either changes behavior — proven by a test whose expected output comes from the reference and **differs from the no-option output** — or is rejected as "unsupported". When porting, use the reference's surface (`--help`, man page, grammar, message table) as the checklist.
- Treating **a green run of the reference's own test suite** as proof that a port conforms: it does not probe where the new language behaves differently. Bun's Zig→Rust rewrite (2026-07-08) passed 100% of its suite and shipped 19 known regressions, mostly "syntactically identical in both languages but semantically different": an argument that `debug_assert!` drops in release (§B26), a trailing odd byte on which `bytemuck::cast_slice` panics (§B5). A translator's own check is no better: all eleven re-tested LLM C-to-Rust translators released defective translations, and for 81 of the 86 their checks had accepted, no exposing input was ever compared (arXiv:2611.23839). REQUIRED for ports: differential testing against the reference on *generated* inputs, comparing output and error class (`proptest`, a fuzzer, a grammar generator), plus a list of constructs whose semantics differ (assertion macros, overflow, slice casts, encodings, evaluation order), checked at every site.
- **Treating your crate's own released encoding as exempt from conformance.** `bincode`, `postcard`, `rkyv` and `borsh` by default write an enum as its variant index and a struct as unnamed fields in order, so every released layout is a spec for stored data. Inserting, reordering or removing a variant or field silently reinterprets old bytes when the shapes are compatible (`Created, Deleted` → `Created, Updated, Deleted`: a stored `Deleted` reads as `Updated`; swapping two `u32` fields swaps every stored pair). Appending a variant at the end keeps old `bincode`/`postcard`/`borsh` bytes readable, though older readers reject the new variant; `rkyv` requires an unchanged schema. §F4's round trip stays **green**, because both sides were regenerated. REQUIRED:
  1. **A golden-bytes corpus from the previous release** (cite its version) over the **finite graph of distinct serialized type/variant definitions** reachable from each persisted root type: every struct field and enum variant, nested types included, once per monomorphization. A recursive type gets **two representatives, not every runtime depth**: one terminating, one recursive.
  2. **Decode that corpus with the exact proposed layout** (the schema-mutation negative control). The oracle is **decode-observable, not typed-value-level**: each changed position must make some fixture fail to decode or give a value different from the expected one. Under bincode `{ n: 0, flag: false }` and `{ n: 1, flag: true }` differ as typed values but have equal bytes in both positions, so they survive a swap. Give sibling fields distinct *encoded* bytes; for `bool`s use one-hot fixtures; for a zero-byte or single-value type pin the exact bytes.
  3. **Ship the change only if the new version's code still decodes every old fixture to its original value**, directly or through the decoder for its version, or explicitly rejects that version under the stated policy (item 5). A fixture that fails or changes in item 2 proves that the new layout is incompatible; that is a warning, not a pass.
  4. **Do not reduce item 2 to pairwise swaps**: `struct Record { a: [u8; 2], b: u8, c: u8 }` = `01 02 01 02` detects every swap but not the rotation to `b, c, a`. A corpus meant to catch *future* reorders must cover every permutation of a sibling group.
  5. **With more than one deployed layout, carry a version byte from the first release** and decode per version, with a stated migrate/reject policy for each. A version byte added later can collide with old data, and so can a longer magic sequence: it only lowers the probability. Use a prefix that is **provably impossible as the start of any valid old record**; if the old format allows any first bytes, keep the version in external metadata or migrate the old records explicitly.

  Notes: the bytes also depend on the serializer: its major version, its configuration and, for `rkyv`, the endianness, alignment and pointer-width features, which any dependency can enable. Run the corpus on those changes too. `borsh` explicit tags (`#[borsh(use_discriminant = true)]` with `= N`) fix variant order only, not field order. `#[derive(PartialOrd)]` also depends on declaration order. `bincode` is unmaintained and 3.0.0 does not compile (§A1): keep the version that wrote the data and plan the migration. `prost` and `capnp` are designed for evolution if you follow their rules.

**REQUIRED**:
- Cite the reference at the implementation site: `// RFC 9293 §3.5.2` / a link to the upstream function being ported. Uncited conformance claims are unreviewable.
- Test against an *external* oracle wherever one exists: published vectors, golden bytes captured from the reference, or an interop test. Fixtures generated by the code under test are the §D1a circular oracle.
- For state machines: enumerate the spec's states and transitions in a table (comment or doc) and ensure each row has a code path and each spec-mandated rejection is tested. The enumeration is the review artifact; "looks complete" is not.
- On review (audit mode): list spec-mandated behaviors first, tick off against the code, report the unticked. See SKILL.md → Tier F stance, rule 3.

**Example — compiles, green, wrong**:
```rust
/// Encodes a length-prefixed frame "per the wire spec".
fn encode_frame(payload: &[u8]) -> Result<Vec<u8>, std::num::TryFromIntError> {
    let len = u16::try_from(payload.len())?;
    let mut out = Vec::with_capacity(payload.len() + 2);
    out.extend_from_slice(&len.to_le_bytes()); // spec says big-endian
    out.extend_from_slice(payload);
    Ok(out)
}
// decode_frame reads to_le_bytes too — round-trip test green, clippy silent,
// interop with any conforming peer: every frame length is byte-swapped.
```

## §F2. The project's own documented guarantees — *the bug is only visible after reading the README*

**The trap**: the README / SECURITY.md / design doc states guarantees in prose — "tokens are never logged", "all input on this port is untrusted", "writes are durable after `commit` returns", "events are in order per key" — and a locally reasonable diff breaks one: a `debug!("{request:?}")` with a token inside, a parser that trusts a length field, a fast path that returns before `fsync`. No category in Tiers A–E fires, because the guarantee is project-specific and lives in a document the reviewer didn't open.

**BANNED**:
- Reviewing or modifying code in a project with stated guarantees without first extracting them into a checklist (SKILL.md → Tier F stance, rule 4). A Tier-F review that cites no project doc has not performed §F2.
- Weakening a documented guarantee "internally" (the doc still promises it) — e.g. adding a config flag that disables an invariant the README states unconditionally — without updating the doc in the same change.
- Treating data as trusted because the *code path* looks internal, when the *docs* classify its origin as untrusted (the doc, not the call graph, defines the trust boundary).
- New logging/telemetry/error messages formatting types that the project's docs classify as sensitive (see also §B12 Debug-leak — that category catches `password`/`token` field *names*; this one catches what the *docs* declare sensitive regardless of name).

**REQUIRED**:
- Before generating or reviewing code in such a project: read the guarantee-bearing docs, list the guarantees touched by this change, and state in the response which were checked ("guarantees checked: ordering-per-key (unaffected), no-token-logging (touched — see line N)").
- When a change makes a documented guarantee false, the doc change ships in the same diff — or the code change is rejected.
- When the docs and the existing code already disagree, that is a finding in itself (report it; don't silently pick a side).

**Example — compiles, green, wrong**:
```rust
// README: "the bridge treats everything received from the client socket as
// untrusted and never allocates based on client-supplied sizes."
let n = read_u32(&mut client).await?;          // client-supplied
let mut buf = Vec::with_capacity(n as usize);  // violates the documented guarantee
// §B7's trigger needs the reviewer to *know* `n` is untrusted; only the README says so.
```

## §F3. Resource lifecycle at the boundary and on the error path — *the happy path cleans up; the `?` path leaks*

**The trap**: connection, stream and file handlers are written happy-path-first. Cleanup (shutdown, flush, unregister, decrement, abort) sits at the tail, and every early `?` / `return` / `break` skips it. `read` returning `Ok(0)` is looped on or treated as an error instead of a half-close; the write side is never `shutdown()`, so the peer waits forever; a silent peer without a read deadline pins a task, a buffer and an FD. The test peer is polite and fast; production peers are not.

**BANNED**:
- Cleanup that runs only on the `Ok` path. A resource that needs teardown needs an RAII guard (§B4) or a single exit funnel; "clean up before each `return`" does not survive the next `?`.
- `.read()` / `read_exact` / `next()` on an untrusted peer's stream without an **absolute** deadline for the whole frame or handshake (or a minimum rate plus a finite size or duration). Not enough: `timeout(dur, read_exact(..))` per read, a resettable idle timer, or a rate floor alone — a peer that trickles one byte per window, or sends forever at the floor, never trips them. Connect-then-silence is the cheapest DoS. 🔴 when peer-extendable.
- Treating `read() == Ok(0)` as anything but EOF: retrying it (busy loop), failing when the protocol allows half-close, or closing a write direction that still has data. (With a zero-length buffer `Ok(0)` does not mean EOF.)
- In a bidirectional proxy: an unbounded buffer between the directions (§B14), and copy loops that don't propagate shutdown — when one direction reaches EOF, `shutdown()` the matching write side.
- Spawning a per-connection sibling task (heartbeat, writer half) without aborting/joining it on every exit path of the main handler — the `Err` path included (§B21 twin, scoped to the connection lifecycle).

**REQUIRED**:
- For every acquired boundary resource, name the release point and verify it is reached from *every* exit: each `?`, each `select!` arm losing the race (§B3/§B23), panic (does Drop suffice?). The review move is path enumeration, not pattern recognition.
- A finite cap on each stage: a **whole-frame/whole-handshake deadline** counted from its start and **not** reset by progress, **or** a minimum rate **combined with** a maximum size or duration. Document what happens on expiry. An idle timer is only an *additional* policy, e.g. for closing a healthy long-lived connection that went silent; alone it stops only silence, not a slowloris trickle.
- A fired read deadline is TERMINAL for the connection: close it, never retry the read. `read_exact` is not cancel-safe (§B3): after `tokio::time::timeout` drops it, "some data may already have been read into buf", in an unknown amount, so a retry resumes misaligned. If reads must survive cancellation, use the cancel-safe `read()` into a persistent framing buffer.
- Explicit EOF policy per stream: on `Ok(0)` — flush and `shutdown()` write side? close both? Document it; "whatever the code happens to do" is where the bug lives.
- Tests must include the rude peer: connects and stalls, sends a partial frame and dies, half-closes mid-stream. An in-memory duplex that always behaves is the §D1a stub-oracle trap.

**Post-handler lifetime:** connectrpc (RUSTSEC-2026-0304; fixed in 0.8.2 and 0.9.1) kept a background body reader alive after the handler returned, an interceptor rejected the call, or the timeout fired, so a stalled peer held it and its buffer indefinitely. Bound any deliberate drain in time and size and make its end observable: a finished handler does not cancel a sibling reader (§B21/§B14).

**Example — compiles, green, wrong**:
```rust
async fn handle(mut client: TcpStream) -> io::Result<()> {
    let upstream = TcpStream::connect(UPSTREAM).await?;
    register_conn(&client).await;            // metrics: conn count +1
    let creds = read_handshake(&mut client).await?;  // early `?`: +1 never unregistered; no graceful close of upstream
    proxy(client, upstream, creds).await?;           // until Drop, conn count never -1:
    unregister_conn().await;                         // skipped on every error path
    Ok(())
}
// Tests use a polite in-memory peer: handshake always succeeds, count always balanced.
// In prod, a scanner that connects and disconnects drifts the gauge upward forever.
// Not a socket leak: the owned `TcpStream`s drop and close on the early return.
// The real defects: the +1 registration never balances (unmatched unregister) and
// upstream gets no graceful protocol shutdown (close frame/half-close) — just an abrupt drop.
```

## §F4. Property obligations for inverse pairs — *encode/decode written together, never proven inverse*

**The trap**: an inverse pair — `encode`/`decode`, `parse`/`Display`, `to_bytes`/`from_bytes`, `encrypt`/`decrypt`, `compress`/`decompress` — is tested one half at a time on a few literals. The halves drift: an escape `Display` adds and `parse` doesn't strip, a field `decode` skips, padding truncated wrong at boundary sizes. Unit tests stay green; the *composition* breaks. (§B20 requires this for serde; here it covers every hand-written pair.)

**BANNED**:
- Shipping one half of an inverse pair without a round-trip test of the composition (`decode(encode(x)) == x`, or for parse/Display: `parse(display(x)) == x`) in the same change. The pair is one unit; testing the halves separately tests two functions and zero laws.
- Round trip over literals only, when the domain has structure: empty input, maximum length, every character that needs escaping, boundary sizes (block size ± 1), multi-byte UTF-8 (§B28), values that collapse to defaults (§B20). A `proptest::Strategy` can carry the same blind spots (e.g. ASCII only): review its coverage and keep explicit boundary and invalid-input corpora beside it.
- Asserting the wrong direction only. `decode(encode(x)) == x` and `encode(decode(b)) == b` are different laws; the second is *legitimately false* when several encodings normalize. Know which one your format promises, and don't weaken it to fix a test.
- Letting a round-trip property substitute for §F1 conformance: round-trip proves the pair agrees with *itself*, not with the spec. Both are required for a wire format; neither implies the other.
- Citing a green `prop_decode_encode_roundtrip` as proof that stored data still decodes after a variant/field change in `bincode`/`postcard`/`rkyv`/`borsh`: both halves come from the new declaration. Use the §F1 golden-bytes corpus.

**REQUIRED**:
- One `proptest`/`quickcheck` round-trip property per inverse pair, named for the law (`prop_decode_encode_roundtrip`), generating over the realistic input domain — shipped in the same change as the pair (Pre-flight item 9).
- For fallible decode: also a corpus of *invalid* inputs asserting `Err` (a decoder that never rejects accepts garbage — the negative control, §D1a).
- For `FromStr`/`Display`: `x.to_string().parse() == Ok(x)` is a contract *only when the docs say* `Display` is lossless and machine-parseable; breaking it is then a semver-relevant change — flag inline. std permits a lossy `Display`; test the law the docs state.
- When the pair is intentionally non-inverse (lossy compression, normalizing parser), state the actual law in a doc comment and test *that* (`parse(display(parse(s))) == parse(s)` — idempotence) instead of silently testing nothing.

**Example — compiles, green, wrong**:
```rust
impl Display for Tag { // "key=value;key=value"
    fn fmt(&self, f: &mut Formatter) -> fmt::Result {
        write!(f, "{}={}", self.key, self.value) // value may contain '=' or ';'
    }
}
impl FromStr for Tag {
    fn from_str(s: &str) -> Result<Self, ParseError> {
        let (k, v) = s.split_once('=').ok_or(ParseError)?; // first '=' wins
        Ok(Tag { key: k.into(), value: v.into() })
    }
}
// Unit tests: Display tested on ("env", "prod"), FromStr on "env=prod". Both green.
// Tag { key: "k", value: "a=b" } round-trips fine — the value's '=' survives intact. But
// Tag { key: "a=b", value: "c" } round-trips to Tag { key: "a", value: "b=c" }: the
// key's '=' is exactly where "first '=' wins" breaks — and
// no test composes the two halves over generated values, so nothing ever fails.
```
