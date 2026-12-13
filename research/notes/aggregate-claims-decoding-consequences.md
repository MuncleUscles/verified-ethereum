# Research note: what a decoded `AggregateClaims` can still do — duplicates, order, and the two places sortedness is actually enforced

Date: 2026-12-06. Track: `verified-ethereum`. Sources, all at the pinned
commits: `leanEthereum/leanVM@d3228718` (`crates/claims`,
`crates/aggregation`, `crates/lean_vm`, `bench`, `guests/lean_ethereum.py`,
`formal/Statement/LeanVmGuest.lean`) and `ethereum/EIPs` `EIPS/eip-8288.md`
(master, read 2026-12-06). Reproduction script: `note_ve1_examples.py`
beside this note in the contributor's workspace; every digest below is
recomputed from the quoted byte strings with Keccak-256 (Keccak padding,
`crates/keccak256/src/lib.rs:41` `PAD_FIRST = 0x01`).

## Claim

Credited `pr-95-618eb5ed811b-22f5c3641bb0` proves the `AggregateClaims`
byte form is a canonical bijection and that `from_bytes` does not enforce
the documented strict sorting. Open PR #117 (JspIIV, still open at
2026-12-06, head `fc78c704`) proves `claim_list_digest` binds a list's
length, order, and contents up to a Keccak collision. This note does not
re-open either result, and claims neither a broken digest binding nor two
byte forms for one value. It answers the question both results leave:
**who, concretely, is protected against the duplicate and unsorted lists
the codec admits, and who is not?** Answer, from source: exactly two call
sites enforce the invariant, `AggregateProof::verify` and `aggregate`;
the digest function, the in-circuit guest, and every counting consumer
do not. On the EIP-8288 side the same variations are canonicalized away
before hashing, so order and duplication are statement-changing in
leanVM and no-ops in EIP-8288, a concrete divergence under the relation
the track README's Frontier goal 6 names.

## 1. The admitted values, byte for byte

The type documents its invariant, it does not carry it:
`crates/claims/src/lib.rs:17` — "Each list is strictly sorted (so without
duplicates), and may be empty" — while the decoder's own comment
(`lib.rs:36`) is "Order is kept, sorted or not." `decode_claims`
(`lib.rs:49-57`) checks only that the byte string holds the counted
number of 64-byte pairs; `from_bytes` (`lib.rs:90-102`) checks the DA
flag and exact length. Neither compares two claims.

Take `A = (pk 0x11×32, msg 0x22×32)` and `B = (pk 0x33×32, msg 0x44×32)`
as leanXMSS claims, so `A < B`. The byte form of
`AggregateClaims { lean_xmss: [A, A], lean_sphincs: [], da: None }` is
145 bytes: count `0200000000000000`, the pair `A` twice, count
`0000000000000000`, flag `00`. Simulating `decode_claims`/`from_bytes`
line by line (script above) accepts it and returns `[A, A]`; it likewise
accepts the unsorted `[B, A]`. This is pr-95's point 3 made byte-exact.

## 2. The consumer map at `d3228718`

Enforcing consumers:

- `AggregateProof::verify` (`crates/aggregation/src/proof.rs:63-67`)
  returns `false` before any proof check unless `is_sorted(claims)`,
  strict adjacent increase over both lists (`proof.rs:41-42`). The
  crate's own test already exercises this against a duplicated list
  (`crates/aggregation/src/tests.rs`, `aggregate_with_a_da_payload`:
  `verify` of `[claim, claim]` is `false`).
- `aggregate` (`crates/aggregation/src/node.rs:94-100`) rejects
  unsorted child claims with `InvalidChild` and an unsorted
  `OutputClaims::Only` request with `InvalidInput("the requested claim
  lists are not strictly sorted")`, before proving. What it publishes
  is never a decoded value: `plan_coverage` builds the union by
  sort-then-dedup (`crates/aggregation/src/coverage.rs:58-62`), and
  repeated input claims are absorbed into duplicate slots outside the
  hashed prefix (`coverage.rs:98-111`, `take_slot`).
- The one in-tree caller of `AggregateClaims::from_bytes` outside the
  codec's own test, the bench leaf cache
  (`bench/src/benchmark.rs:260-266`), decodes a cached leaf and
  immediately calls `proof.verify(&claims)`, so it inherits the first
  check transitively.

Non-enforcing consumers:

- `claim_list_digest` / `statement_digest`
  (`crates/aggregation/src/statement.rs:38-43, 84-89`) hash any list
  as the sequence it is: preimage `pk‖msg` per claim in list order
  (`formal/Statement/LeanVmGuest.lean:74-87`, `claimListPreimage`),
  length bound only by the hash's padding. No comparison, no dedup.
- The guest (`guests/lean_ethereum.py`, claim-lists section) computes
  the same digests over the declared table as hinted and states the
  assumption in a comment: the declared list is "strictly sorted,
  checked by the outer verifier, which holds it". In-circuit,
  sortedness is trusted, not checked.
- Counters: `num_signature_claims` (`crates/claims/src/lib.rs:59-64`)
  is `lean_xmss.len() + lean_sphincs.len()`; its doc says the count is
  "not of distinct signers". List lengths also size the guest's
  hashing frames (`list_split`, `statement.rs:22-31`) and the
  `child_meta` hints (`node.rs:210`). Every in-tree path feeds these
  only sorted, deduplicated lists, but the functions themselves count
  a duplicated entry twice.

So the invariant lives in two call sites, not in the codec, the type,
or the digest. A future consumer that decodes bytes and feeds
`statement_digest` or a counter directly, skipping `verify` and
`aggregate`, inherits duplicates and order exactly as decoded.

## 3. Axis (a): the duplicate `[A, A]`

Against each consumer, the decoded `[A, A]` of §1: rejected by `verify`
(not strictly sorted); rejected by `aggregate` as a child or as an
`Only` request; counted as **2** by `num_signature_claims`, against the
documented reading that the number is of claims, not distinct signers;
and hashed by `claim_list_digest` as a genuine two-claim list (§4,
digest `42e656…`, distinct from `[A]`'s `3e92e0…`). No in-tree path
lets it reach a statement today. The exposure is the boundary itself:
the byte form is public API (`crates/lean_vm/src/lib.rs:12` re-exports
`AggregateClaims`), and its only guard is that today's consumers happen
to pass through the two enforcing call sites.

## 4. Axis (b): order and duplication vs EIP-8288 `deduplicate_and_sort`

EIP-8288 canonicalizes before hashing: `dependencies` applies
`deduplicate_and_sort` (sort, then drop adjacent repeats, in the EIP's
own Python) and `get_deps_hash` hashes the surviving
`data_hash‖verification_key_hash` concatenation. leanVM hashes the raw
list. With `A`, `B` as above (EIP triples `tA = (0x10, msgA, pkA)`,
`tB = (0x10, msgB, pkB)`, scheme `LEANSPHINCS_SCHEME`):

| input | leanVM `claim_list_digest` preimage hash (Keccak-256) | EIP-8288 canonical table |
| --- | --- | --- |
| `[A]` | `3e92e0db88d6afea9edc4eedf62fffa4d92bcdfc310dccbe943747fe8302e871` | `[tA]` |
| `[A, A]` | `42e656927e9f3f0cf17c2e1f2d42a57bc7455371492ae3b921ba8c34abdacb3e` | `[tA]` |
| `[A, B]` | `72710f6499c8928f4ac3fa4df9309244e2ecdf204c9e6952b435fb21c146a830` | `[tA, tB]` |
| `[B, A]` | `b216ef145f963e912e81a5e3ad67a358f083f8b7756383f9889dbb9e07d4d002` | `[tA, tB]` |

(The digest shown is the Keccak-256 of the preimage; `claim_list_digest`
carries it as two `F128` scalars via `hash_to_scalars`, an injective
packing of the 32 bytes.) Running the EIP's `deduplicate_and_sort`
verbatim gives one canonical table, hence one `get_deps_hash` input
byte string, for `[tA, tB]` and `[tB, tA]`, and `[tA]` for `[tA, tA]`.
One claim set, two orders: two leanVM statements (the digest sits in
`statement_digest`'s header, `statement.rs:84-89`), one EIP-8288
dependency set. Duplication: a changed leanVM statement, a no-op in
EIP-8288. This is the order/duplication slice of the relation Frontier
goal 6 asks to formalize between `claimListPreimage` and the
`deduplicate_and_sort` table, building on pr-17's `NodeStatement`
leaf-binding; the collision-complete adapter that goal wants is formal
work and is not attempted here. Field order (`pubkey‖message` vs
`data_hash‖vk_hash`) and hash choice are separate axes, already named
in the README's note direction 2, and are out of scope.

## 5. Axis (c): adjacent-only dedup — a negative result

A consumer that deduplicates by comparing adjacent entries only (Rust
`Vec::dedup` semantics) would pass `[B, A, B]` unchanged: no adjacent
pair is equal, yet `B` occurs twice; its digest is `8a8ce553…`
(full: `8a8ce553be47ca6ccced673bea146a3765303e35c2ae5bdcd38a442b7e7ec7ea`),
distinct from `[A, B]`'s. **No claim consumer in leanVM at `d3228718`
does this.** Both dedups over claim data sort first
(`sorted_claims`, `node.rs:301-305`; `Region::plan`,
`coverage.rs:58-62`), so position does not matter. Adjacent-only
`dedup` does occur in-tree, but not on claims: `group_runs`
(`crates/aggregation/src/child.rs:67-71`) dedups runs of column/block
group indices in an order already sorted by construction, and
`crates/aggregation/src/placeholders.rs:511-512` sorts before dedup.
The hazard is therefore a pattern to check at future call sites, not a
present defect; this note reports it as checked-and-absent rather than
implying a vulnerability the source does not contain.

## 6. Limitations

- The consumer map is exhaustive over the `leanVM@d3228718` tree as
  cloned (workspace crates, `bench`, `bindings`, guest, `formal/`
  statement model) by call-site search for `AggregateClaims`,
  `from_bytes`, `num_signature_claims`, `sort`/`dedup`; consumers
  outside this tree (downstream services, other clients) are not
  covered, and §3's boundary exposure is about them.
- #117 was open when checked (2026-12-06, head `fc78c704`); if it
  merges, its digest-binding theorem becomes a credited record and
  should be cited as this note's foundation alongside pr-95. Nothing
  here depends on its proof, only on the digest definition it shares
  with `statement.rs`.
- Digest values are byte-level Keccak-256 of the preimages, recomputed
  in Python (Keccak-f[1600] implemented from the spec, checked against
  the empty-string and `abc` vectors); the Rust workspace was not
  compiled in this environment, so `from_bytes` acceptance is shown by
  line-by-line simulation of `decode_claims` plus pr-95's credited
  statement, not by running the crate's tests.
- The EIP-8288 side uses the draft on `master` as read today;
  `DEPS_HASH` is still the draft's own function name, so §4 compares
  canonical tables and hash inputs, not a final EIP digest value.
- This is an audit note (`verification: "not-formal"`), not a Lean
  refinement of the codec; a machine-checked version of §2's
  enforcement claim would be a separate formal contribution.

## References

- `pr-95-618eb5ed811b-22f5c3641bb0` (credited, 500 points, formal):
  `AggregateClaims` byte form is a canonical bijection; decoding does
  not enforce the documented sorting. This note is its consequence
  analysis, not a restatement: §2–§5 are not in pr-95.
- PR #117, JspIIV, open 2026-12-06: `claim_list_digest` binds length,
  order, and contents of a claim list up to a Keccak collision
  (`crates/aggregation/src/statement.rs`).
- pr-17 (PR #17): recursive `NodeStatement` leaf-binding, the binding
  result Frontier goal 6 builds on. (Not pr-2, which is the
  duplex-transcript goal bundle.)
- Track README, Frontier goal 6 and note direction 2: the
  `claimListPreimage` ↔ `deduplicate_and_sort` relation and the
  encoding audit axes.
- Precedent note format: pr-36 (wire-format canonicality audit) and
  pr-69 (leanXMSS conformance audit), both credited 300 on this track.
- Upstream files cited inline by path and line at `d3228718`:
  `crates/claims/src/lib.rs`, `crates/aggregation/src/{proof,node,coverage,statement,child,placeholders}.rs`,
  `bench/src/benchmark.rs`, `guests/lean_ethereum.py`,
  `formal/Statement/LeanVmGuest.lean`; `ethereum/EIPs` `EIPS/eip-8288.md`
  (`deduplicate_and_sort`, `get_deps_hash`).
