# EIP-8288 vs leanVM public-input encoding audit

Date: 2026-12-04.

## Scope

EIP-8288 (Draft) says the block header and the aggregation circuit share one dependency digest, `DEPS_HASH`. leanVM is the tooling the EIP says it reuses. This note checks, field by field, whether the public-input encoding EIP-8288 specifies is the encoding leanVM's guest program actually computes. It is an audit of two pinned texts, not a proof, and it proves nothing about the soundness of either scheme.

## Sources (all primary, all read 2026-12-04)

- `ethereum/EIPs`, `EIPS/eip-8288.md`, master as fetched 2026-12-04
  (1,119 lines; Draft, created 2026-06-03, authors Vitalik Buterin and
  Thomas Coratger). Cited as "EIP-8288" with line numbers.
- `leanEthereum/leanVM` at pinned commit
  `d3228718029c792de015f75f469624ba2ac8f080`:
  `formal/Statement/LeanVmGuest.lean` (399 lines),
  `formal/Statement/LeanVmGuestBatching.lean` (158 lines),
  `formal/Statement/LeanSphincs.lean` L141-150,
  `formal/Statement/HashSignatures.lean` L35, L50-62.
- `ethereum/EIPs` PRs 12657, 12710, 12787 — titles, state, bodies as read
  2026-12-04. All open and unmerged. Cited only as direction of travel.

Not read: EIP-8141's full text, `guests/lean_ethereum.py`, or EthLib.

## Compatibility matrix (as of 2026-12-04)

| # | Field | EIP-8288 | leanVM guest | Verdict |
|---|-------|----------|--------------|---------|
| 1 | Dependency-digest hash | `DEPS_HASH`: `TBD`; BLAKE2s in current tooling, BLAKE3 leading replacement | Keccak-256 for every digest | DIVERGE |
| 2 | Per-claim byte order | `data_hash \|\| verification_key_hash` (64 bytes) | key bytes, then message (64 bytes) | DIVERGE (reversed) |
| 3 | leanSPHINCS key layout | `PK.seed (16) \|\| PK.root (16)` | `publicSeed (16 LE) \|\| root (16 LE)` | AGREE |
| 4 | Scheme field | Triple carries a scheme byte; digest input drops it | No scheme field; xmss and sphincs are separate lists | DIVERGE |
| 5 | List ordering | `deduplicate_and_sort`: lexicographic sort, then dedup | No sort; list order is hashed as given | DIVERGE |
| 6 | Outer statement | Public inputs `[deps_hash, AGGREGATED_VK]` | Public input is `statementDigest` under an IV | DIVERGE |
| 7 | Zero-hash substitution | `data_hash == bytes(32)` stands for `compute_sig_hash(tx)` | No substitution; message is literal | DIVERGE (EIP-only) |
| 8 | leanSTARK dependencies | Reserved: invalid until `get_deps_hash` is defined for them | No STARK claim type in the guest | DIVERGE (no counterpart) |
| 9 | DA digest / deferred claim | No such components | Both hashed into `statementDigest` | DIVERGE (leanVM-only) |
| 10 | Aggregation mechanism | Recursive STARK, union-and-remove with discards | Fiat-Shamir lambda-weighted sumcheck batching | DIVERGE |

## 1. The digest hash diverges

EIP-8288 lists `DEPS_HASH` as `TBD` (L83-L85) and defines
`get_deps_hash` only as `DEPS_HASH(concat([t.data_hash +
t.verification_key_hash for t in deps]))` (L303-L309). Security
Considerations gives the actual value: "`DEPS_HASH` is the hash the
aggregation circuit uses for its claim-list digest, BLAKE2s in the
current tooling, with BLAKE3 the leading choice to replace it. The
header follows the circuit, so the two change together" (L1076-L1077).
leanVM hashes every digest with Keccak-256: "Each digest is Keccak-256
of its preimage" (`LeanVmGuest.lean` L69); `claimListDigest` (L85-L87),
`daClaimDigest` (L92-L93) and `statementDigest` (L112-L113) are all
`keccak256`. No leanVM claim-list digest can therefore equal an
EIP-8288 `deps_hash` for the same claims. Fix: pin `DEPS_HASH` to
Keccak-256, or give leanVM a BLAKE2s/BLAKE3 claim-list digest.

## 2. Per-claim byte order is reversed

EIP-8288's per-dependency hash input is `data_hash` then
`verification_key_hash`, 32 bytes each (L303-L309). leanVM's per-claim
bytes are the key first, then the message: `claimBytes` is "the key's
bytes (`publicKeyBytes`), then the message" (`LeanVmGuest.lean` L74-L76).
The 64-byte strings also mean different things: EIP-8288's `data_hash`
is a hash of the message (`msghash` / `pub_input_hash`, L120-L121),
while leanVM's second 32 bytes are the raw message value itself
(`HashSig.Message` is `BitVec 256`, `HashSignatures.lean` L35). An
adapter would still have to hash the leanVM message first, or the EIP
would have to accept raw messages.

## 3. The leanSPHINCS key layout agrees

EIP-8288: for `LEANSPHINCS_SCHEME`, the verification-key hash "is the
leanSPHINCS public key itself, laid out as `PK.seed (16 bytes) ||
PK.root (16 bytes)`, the order the aggregation circuit hashes it in"
(L123-L124). leanVM: `Sphincs.PublicKey.toBytes` is
`littleEndianBytes 16 publicKey.publicSeed ++ littleEndianBytes 16
publicKey.root` (`LeanSphincs.lean` L149-L150), "The public key,
`PK.seed` then `PK.root`" (L141). The leanXMSS key is likewise `root`
(16 LE) then `parameter` (16 LE) (`HashSignatures.lean` L50-L62). The
32-byte key encodings line up exactly; only what is hashed with them,
and in which order, differs.

## 4. The scheme byte is hashed by neither side — differently

EIP-8288's dependency is a triple `(scheme, data_hash,
verification_key_hash)` (L28-L31, L111-L112); the frame payload is
`96*k` bytes with the scheme as 31 zero bytes plus 1 byte (L115-L118).
But `get_deps_hash` hashes only `data_hash + verification_key_hash`
per dependency (L303-L309): the scheme byte is dropped, so two
dependencies differing only in scheme contribute identical 64-byte
strings to the digest input. leanVM has no scheme field: it keeps two
separate claim lists — leanXMSS and leanSPHINCS — each with its own
digest, both hashed into `statementPreimage` (`LeanVmGuest.lean`
L102-L110). The scheme id itself is in flux: master pins
`LEANSPHINCS_SCHEME` to `0x10` (L75); open PR 12657 would define it by
reference to EIP-8141's value `0x3`.

## 5. Ordering: EIP-8288 sorts, leanVM does not

EIP-8288 canonicalises every dependency list with
`deduplicate_and_sort`: `sorted(deps)` (Python lexicographic tuple
sort: scheme first, then `data_hash`, then `verification_key_hash`),
then adjacent dedup (L210-L227), applied to `dependencies(tx)`
(L186-L194), `dependencies(block)` (L197-L205), and mempool wrapper
`deps` (L547, L557, L577). Neither `LeanVmGuest.lean` nor
`LeanVmGuestBatching.lean` sorts or deduplicates anything:
`claimListPreimage` is a flat map over the claim list in the order
given (`LeanVmGuest.lean` L78-L81), so the digest is order-sensitive.
The same set of claims in two different orders gives one EIP-8288
`deps_hash` and two different leanVM `claimListDigest` values. An
adapter must sort leanVM's claim lists into EIP-8288's order before
hashing, or the EIP must drop sorting.

## 6. The outer statement layouts do not match

EIP-8288's recursive STARK has public inputs `[deps_hash,
AGGREGATED_VK]` (L331); `AGGREGATED_VK` is a fixed protocol-level
value, listed as `TBD` (L83), "derived from the Lean Ethereum STARK
circuit definition" (L772). leanVM's public input is a single digest:
`statementDigest iv statement = keccak256(statementPreimage iv
statement)` (`LeanVmGuest.lean` L112-L113), whose preimage is the IV,
then the leanXMSS claim-list digest, then the leanSPHINCS claim-list
digest, then the DA digest, then the deferred claim's words (L102-L110).
The IV is `deployedIv`, derived by Fiat-Shamir from the guest bytecode
(L267). There is no `AGGREGATED_VK` in the guest and no second public
input.

## 7. The zero-hash substitution exists only in EIP-8288

In EIP-8288, a `data_hash` of 32 zero bytes stands for the signature hash of the containing transaction: `dependencies(tx)` substitutes `compute_sig_hash(tx)` for it (L186-L194), while `FRAMEDATACOPY` still returns the raw zero bytes (L230-L233). leanVM has no such substitution: a claim's message is a literal 32-byte value. A zero-message leanVM claim and the corresponding EIP-8288 dependency therefore hash different values. Open PR 12710 would remove the placeholder by declaring dependencies in EIP-8141's signature list instead of a frame.

## 8. leanSTARK dependencies have no leanVM counterpart

EIP-8288 reserves `LEANSTARK_SCHEME`: "a frame that uses it is invalid until `get_deps_hash` is defined for it" (L143-L144). The guest has no STARK claim type — its claims are leanXMSS, leanSPHINCS, a DA digest, and a deferred bytecode claim. The EIP's leanSTARK dependencies currently cannot be represented in the leanVM guest statement at all.

## 9. DA digest and deferred claim are leanVM-only

`statementPreimage` hashes the DA digest and the deferred claim's words
alongside the two claim-list digests (`LeanVmGuest.lean` L102-L110).
EIP-8288's statement has no data-availability component and no deferred
bytecode claim. An adapter must decide what to put in those slots; this
note records that the slots exist and the EIP says nothing about them.

## 10. The aggregation mechanisms differ

EIP-8288's circuit is "verify inputs, merge and discard": verify each
direct dependency, verify each recursive proof against
`(get_deps_hash(inner_deps), AGGREGATED_VK)`, union all deps, remove
discards, and assert the final hash matches the public input
(L340-L393). leanVM's batching is a Fiat-Shamir transcript over a
labelled sponge: it absorbs the child count and each child's words,
grinds a proof of work, squeezes a challenge `lambda`, and runs a
sumcheck reducing the lambda-weighted combination of the children's
claims to one point (`LeanVmGuestBatching.lean`, `batchWith` L129-L151,
label `"leanvm/recursion-aggregation/v1"` L54, at most 16 children
L64). These are different constructions; the EIP cannot cite leanVM's
`BatchingSound` result for its own circuit without a separate argument.

## Direction of travel (open, unmerged PRs — not the audited text)

- PR 12657, open: define `LEANSPHINCS_SCHEME` by reference to
  EIP-8141's value (`0x3` today) instead of `0x10`. "Key layout and
  message are already shared, so nothing else moves."
- PR 12710, open draft: declare dependencies in EIP-8141's `signatures`
  list instead of a frame. "The triple, the recursive proof, the
  wrappers, FOCIL and the price per signature (33,000 gas) do not
  change." Removes the zero-hash placeholder (row 7).
- PR 12787, open: adapt EIP-8288 to EIP-8141 proof frames.
  `block_deps_hash` is "a Keccak-256 commitment" and the dependency
  proof is "a bare leanVM aggregate (generic signature aggregation,
  protocol version 1, leanVM `bindings-v0.19.2`), verified against the
  block's claim list. No EIP-specific circuit or verification key."
  If merged, this would resolve rows 1, 6, and 10 in leanVM's favour.
  It is not merged.

## What this note does not establish

- It does not prove any divergence is a vulnerability. Several are
  plain incompatibilities that would make a naive adapter produce a
  digest the other side rejects; none is shown here to let an invalid
  claim pass.
- It does not check EIP-8141 or `guests/lean_ethereum.py` beyond the
  audited texts' own statements about them, and it does not verify the
  leanVM guest's own formal claims (e.g. `StatementDigestBinds`).
- All line numbers are from the fetches dated 2026-12-04 above. Both texts are drafts under active revision; the open PRs above may land and change rows 1, 4, 6, 7, and 10.

## Originality

The matrix and per-row analysis are original work. The verified-ethereum README already states the divergence in one sentence
("hash choice (TBD / BLAKE2s / BLAKE3 vs Keccak-256), per-claim field
order (`data_hash || vk_hash` vs `pubkey || message`), sorting
invariants, and outer statement layout"); this note verifies each of
those claims against the primary sources, corrects the field-order claim
in one respect (the key layouts agree — only the order and the meaning
of the second field differ), and adds the scheme-byte, zero-hash,
leanSTARK, DA/deferred-claim, and aggregation-mechanism rows, plus the
open-PR direction of travel. Assistance: an agent session fetched the sources and drafted this note.
