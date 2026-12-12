# EIP-8288 `DEPS_HASH` is not leanVM's `claimListDigest`: a concrete preimage and hash-choice gap

This note answers the second research direction in the track README: whether EIP-8288's dependency digest and leanVM's public-input encoding can be the same object. It is non-formal. It uses no collision assumption: the failures below are failures of preimage layout, hash choice, ordering, or domain coverage, and each has a concrete witness.

## Pins and scope

**M8288:** `ethereum/EIPs` `EIPS/eip-8288.md` at master `7188434ff8a816c192663fb8b150ae344ad52fa3`, fetched 2026-12-06. The file is draft; line numbers are those of this commit.

**LV:** `leanEthereum/leanVM` at `d3228718029c792de015f75f469624ba2ac8f080`, files `formal/Statement/LeanVmGuest.lean` (cited as `G:`) and `formal/Statement/LeanSphincs.lean` (cited as `S:`).

I compare only the byte-level commitments. I do not claim that either digest is cryptographically broken, and I do not model gas, mempool propagation, or the recursive STARK's knowledge soundness.

## What each side commits to

EIP-8288 defines a dependency as `(scheme, data_hash, verification_key_hash)` (`M8288` L60-64). For `LEANSPHINCS_SCHEME = 0x10`, `data_hash` is the message hash and `verification_key_hash` is the 32-byte `PK.seed || PK.root` key. The dependency list is sorted and deduplicated by the full triple (`M8288` L109-117), and the header field is:

```text
get_deps_hash(deps) = DEPS_HASH(concat([t.data_hash + t.verification_key_hash for t in deps]))   (M8288 L159-162)
```

`DEPS_HASH` is `TBD` in the constants table (`M8288` L44). The security section says it is **BLAKE2s in the current tooling**, with BLAKE3 the leading replacement (`M8288` L577). `get_deps_hash` is currently defined only for `LEANSPHINCS_SCHEME`; `LEANSTARK_SCHEME = 0x11` is reserved until a definition exists (`M8288` L75, L165).

The recursive STARK's public input is `[deps_hash, AGGREGATED_VK]` (`M8288` L174), and `AGGREGATED_VK` is a separate fixed, protocol-level value (`M8288` L221-223).

leanVM's node statement is different. `claimBytes` is the key bytes followed by the 32-byte message (`G:72-76`); `claimListDigest` is `keccak256` of the concatenation of those 64-byte claims (`G:85-87`). The statement preimage is

```text
statementPreimage(iv, st) =
  iv || xmssListDigest || sphincsListDigest || daDigest || deferredClaim.toWords   (G:102-107)
```

and the public input is `statementDigest = keccak256(statementPreimage)` (`G:112-113`). The leanSPHINCS key encoding is `PK.seed || PK.root`, each 16 bytes little-endian (`S:149-150`), matching the field description in `M8288` L64. The *rows*, however, are ordered `(public key, message)`, not `(message, public key)`.

## The concrete gap

### 1. The preimages are reversed

Take one leanSPHINCS dependency with `data_hash = H = 0x11...11` (32 bytes) and `verification_key_hash = P = 0x00...00` (32 bytes). With `DEPS_HASH = Keccak-256` (the most favorable assumption for equality), EIP-8288 hashes

```text
H || P = 1111...1111 0000...0000
```

while leanVM hashes

```text
P || H = 0000...0000 1111...1111
```

The two Keccak-256 values are

```text
Keccak-256(H || P) = 0x5c75bb376affa44a4f06c8a768453c2f7945122a65eb322a0dd3cc2edcbd6f0a
Keccak-256(P || H) = 0x8e4b8e18156a1c7271055ce5b7ef53bb370294ebd631a3b95418a92da46e681f
```

so no preimage-order-free equality holds. With the `DEPS_HASH` the EIP currently names, the mismatch is unconditional:

```text
BLAKE2s-256(H || P) = 0x08aa0c4600602e820466f014409aab9083a29bef143d07b10e98f34716d120b2
Keccak-256(P || H) = 0x8e4b8e18156a1c7271055ce5b7ef53bb370294ebd631a3b95418a92da46e681f
```

This is a layout witness, not a collision. An adapter cannot repair it by changing only the hash name.

### 2. The hash choices are not interchangeable

`DEPS_HASH` is BLAKE2s (or BLAKE3) while leanVM uses Keccak-256 (`M8288` L577; `G:87,113`). Even after aligning the row order, the two digests differ for every input unless the EIP selects Keccak-256. Conversely, selecting Keccak-256 for `DEPS_HASH` does not by itself identify the EIP digest with `claimListDigest`, because the preimage and list structure still differ. The two choices are independent: `DEPS_HASH = Keccak-256` is necessary, not sufficient.

### 3. EIP sorting and leanVM order are different objects

EIP-8288 sorts the full triple lexicographically and deduplicates equal triples (`M8288` L109-117). leanVM hashes an ordered list: `claimListPreimage` is `flatMap`, not a sorted set (`G:78-80`), and the statement preimage places the two scheme lists in fixed slots. For two dependencies with `data_hash` values `0x11...11` and `0x22...22`, the EIP digest is over the sorted concatenation; a leanVM list built in the opposite order has a different `claimListDigest`. The set is the same; the commitment is not. A converter must choose one canonical order and use it on both sides. It is not enough to sort only the EIP list.

### 4. The EIP digest drops the scheme tag

`get_deps_hash` concatenates only `data_hash + verification_key_hash` (`M8288` L159-162), while `deduplicate_and_sort` sorts and deduplicates on `(scheme, data_hash, verification_key_hash)` (`M8288` L114-116). Thus the sets `{(0x10, d, v)}` and `{(0x11, d, v)}` have the same digest preimage. The current text avoids this only by defining `get_deps_hash` for `LEANSPHINCS_SCHEME` and rejecting `LEANSTARK_SCHEME` until a definition exists (`M8288` L75, L165). If `0x11` is enabled by giving it a `get_deps_hash` definition, the digest still does not commit to which verifier the entry selects. This is a specification-level ambiguity, independent of the `filterDiscards` issue discussed in the formal record below: it concerns the digest itself, not the discard filter.

### 5. The outer public input has no counterpart in `NodeStatement`

Even if `claimListDigest` were made to equal `get_deps_hash` for the leanSPHINCS list, the EIP public input is `[deps_hash, AGGREGATED_VK]` (`M8288` L174), whereas leanVM publishes `statementDigest` over five components (`G:102-113`). `AGGREGATED_VK` has no field in `NodeStatement`, and `statementDigest` has an IV, leanXMSS list digest, DA digest, and deferred-claim words that `get_deps_hash` does not contain. The EIP's `block_deps_hash` therefore cannot be used directly as leanVM's public input; it can only be one component of an adapter statement, or the EIP public-input definition must be changed.

## What an adapter has to prove, and what it cannot prove

A byte-level adapter from an EIP dependency list `deps` to a leanVM claim list can be defined only under these conditions:

1. `DEPS_HASH` is replaced by Keccak-256, and the EIP's header/circuit hash choice is updated together (`M8288` L577 already says the header follows the circuit).
2. The preimage is `pkBytes || msgBytes`, not `msgBytes || pkBytes`; for leanSPHINCS, `pkBytes = PK.seed || PK.root`, with the same 16-byte half order as `S:149-150`.
3. The message bytes are fed to `littleEndianBytes 32` so that the emitted bytes are the EIP `data_hash` bytes, not their integer-reversed form. If `data_hash` is read as a big-endian integer, the adapter must reverse it; this is a real choice, not an implementation detail.
4. Both sides use the same order. If EIP keeps its sorted list, leanVM must receive the EIP-sorted list; if leanVM keeps its proof's order, EIP's `deduplicate_and_sort` must be changed to that order.
5. Scheme `0x11` is either rejected, or given its own committed slot/list. Dropping the scheme from the digest cannot be sound once more than one scheme is admissible.
6. The outer statement is separately defined. `deps_hash` alone is not `statementDigest`; the adapter must supply the IV, empty/zero leanXMSS and DA fields, and the deferred-claim words, or define a wrapper circuit that proves the relation between the two public inputs.

Under those conditions, the natural theorem is an **equality of byte strings**, not an equality of hash functions:

```text
adapter(deps).preimage = EIP_preimage(deps)
```

That theorem is true by construction if the adapter is written correctly, and it is false for every shorter adapter that changes only the hash name or only the field order. The nontrivial part is the negative direction: no adapter can be the identity map while `DEPS_HASH` remains BLAKE2s/BLAKE3, and no adapter can ignore ordering because leanVM's list digest is order-sensitive.

## Relation to existing records

The `verified-ethereum` research branch already contains a formal record, `guest-8288-conformance`, that bridges EIP-8288/PR #12787 to leanVM. Its own limitations say `H`, the key encoders, and the word encoder are abstract parameters. It does not pin `DEPS_HASH` to a concrete function, and its scheme-aliasing result is about `filterDiscards`/`depPair64`, not about the `get_deps_hash` preimage above. The earlier `ve5-aggregation-tree-binding` record explicitly says the README's second bullet, exact conformance between `claimListDigest` and EIP-8288 `DEPS_HASH`, is **not addressed**. The `eip8504-account-forward-compat` note explicitly excludes the leanVM public-input encoding. This note fills that stated gap at the byte level; it does not restate the formal tree binding or the account-interface result.

## Reproduction

```sh
# EIP side
sed -n '37,44p;60,76p;88,117p;159,174p;570,578p' eip-8288.md
# leanVM side
sed -n '72,113p' formal/Statement/LeanVmGuest.lean
sed -n '141,151p' formal/Statement/LeanSphincs.lean
```

The two hashes above were computed with `viem.keccak256` over the exact byte strings `11*32 || 00*32` and `00*32 || 11*32`, and with Python `hashlib.blake2s(digest_size=32)` over the first string. No collision assumption is used.

## Limitations

This is a specification audit, not a formal proof and not a Rust/Python refinement. Line numbers hold only at the two pinned commits; EIP-8288 is a draft and `DEPS_HASH` is still `TBD`. The note does not prove that a particular deployed circuit uses BLAKE2s or Keccak-256; it uses the EIP's own statement at L577 and leanVM's source at L87/L113. It does not analyze the recursive STARK's soundness, the `AGGREGATED_VK` trust model, gas, mempool policy, or the `filterDiscards` path beyond distinguishing it from the digest issue. The proposed adapter conditions are necessary for byte equality, not a claim that they are sufficient for end-to-end proof-system soundness.
