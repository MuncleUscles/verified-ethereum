# The `pendingLanes` lane map: packing contract, round trip, and two silent-failure assumptions

## Scope and delta

This note documents the *packing contract* of `pendingLanes` in leanVM's transcript sponge —
the exact map from a pending `(scalar, tag)` pair to its four 64-bit lanes — and makes its
round trip and failure modes explicit for client implementers. It does **not** overlap the
credited records it borders: `rust-sponge-refinement` proves the Rust duplex against the Lean
specification at the full-rate and grind boundaries; `transcript-call-refinement` proves the
Rust read/grind calls against `run`; `leanvm-transcript-digest-goals` defines open digest
binding goals. None of the three states the lane-packing contract itself, its round trip, or
the two silent-failure modes identified here (`tag.toUInt64` wrap and queue-overflow drop).

All definitions below are quoted from the pinned upstream revision
`leanEthereum/leanVM@daa959283d51d0c63bb85b475db02f271df5ba84`
(`formal/Statement/Verifier/Transcript.lean`, `formal/Statement/Field.lean`).

## The fields, exactly

- `K = GF(2)[x]/(x^64 + x^4 + x^3 + x + 1)`, carried by a `BitVec 64`: **bit `i` of the lane is
  the coefficient of `x^i`** (little-endian polynomial order inside the lane).
- `E = K[y]/(y^2 + x*y + 1)`: an `E` scalar is two `K` limbs — `x.limb 0` (coefficient of `y^0`)
  and `x.limb 1` (coefficient of `y^1`). `E.ofLimbs (x.limb 0) (x.limb 1) = x` holds for *every*
  `x : E` by the vector-construction of `Ext`, so the limb pair ↔ scalar map is a total bijection
  with no domain restriction.

## The map

```lean
def pendingLanes (pending : List (E × ℕ)) : List UInt64 :=
  pending.flatMap fun (x, tag) ↦ [(x.limb 0).lane, (x.limb 1).lane, 0, tag.toUInt64]

def duplexInput (sponge : Sponge) : KeccakState :=
  Vector.ofFn fun i ↦
    if i.val < 16 then (pendingLanes sponge.pending).getD i 0 else Keccak.lane sponge.state i
```

Per pending pair, in order: `y^0` limb lane, `y^1` limb lane, **a hard zero lane**, then the tag
lane. `duplexInput` overlays the first `min (4 * pending.length) 16` lanes of this list over the
rate (`i.val < 16`) and keeps the capacity lanes `16..24` from the previous permutation. Pairs
beyond lane 16 are dropped by `getD _ 0` — see assumption A1. The third lane is a hard-coded
zero: a domain separator between the limb pair and the tag; a client cannot derive it from input.

## Round trip on the valid domain

**Lane ↔ `K`.** `K.lane (K.ofLane w) = w` and `K.ofLane (K.lane a) = a` hold by construction:
`K` wraps a `BitVec 64` and both maps are `BitVec`-level identity (`K.ofLane w =
BF64.ofBitVec w.toBitVec`, `K.lane a = ⟨a.toBitVec⟩`). No field arithmetic is involved in
packing; the reduction modulo `x^64 + x^4 + x^3 + x + 1` only matters later, inside `π`.

**Limb pair ↔ `E`.** `E.ofLimbs (x.limb 0) (x.limb 1) = x` is unconditional (two-coefficient
extension). So packing is lossless for the scalar part of every pair, with no restriction on
`x` beyond it being an `E`.

**Whole-map injectivity (the round trip that matters).** On the valid domain —
`pending.length ≤ rateScalars = 4` and `tag < 2^64` per pair — `pendingLanes` is injective:
each pair owns a disjoint, ordered 4-lane block `[l0, l1, 0, tag]`, limbs are `K`-bijective, the
zero lane cannot collide with a tag lane because it is position-fixed (index 2 of the block), and
the tag lane is an exact `UInt64` when `tag < 2^64`. `duplexInput` then applies
`pendingLanes ++ zeros-to-16-lanes`, so the rate the permutation sees is fully determined by
`(pending, tags)` plus zero padding. Under these two assumptions the conformance statement a
client must satisfy is: *the rate lanes it feeds to the permutation equal
`pendingLanes pending ++ List.replicate (16 - 4 * pending.length) 0`*.

## The two silent-failure assumptions

- **A1 — queue bound (`pending.length ≤ 4`).** `duplexInput` truncates: with five or more
  pending pairs the fifth pair's lanes land at indices ≥ 16 and `getD _ 0` never reads them —
  the permutation silently absorbs a state missing those scalars. The pipeline stays correct
  only because `absorb` permutes at `pending.length = rateScalars` *before* the fifth push. A
  client that calls the packing (or the permutation) directly, or batches reads, has no guard:
  nothing in the map detects or reports the overflow. The check is an invariant of the call
  sequence, not of the data.
- **A2 — tag domain (`tag < 2^64`).** The tag is a `ℕ`; `Nat.toUInt64` truncates modulo
  `2^64`. Two tags that differ by `2^64` produce identical lanes, and Fiat–Shamir therefore
  binds the transcript to the wrapped value. The verifier's own uses are safe (`dsPowNonce = 4`
  and small protocol tags), but the packing contract itself imposes the bound only by
  convention. Clients accepting arbitrary `ℕ` tags must range-check before packing.

## Client conformance checklist

1. Bit order inside a lane: bit `i` = coefficient of `x^i` (little-endian polynomial order) —
   byte-reversing the lane is the classic wrong-keccak bug.
2. Lane order per scalar: `y^0` limb, `y^1` limb, zero, tag.
3. The zero lane is structural, not derived.
4. Zero-pad the rate after the last pair up to lane 16; never wrap around.
5. Capacity lanes 16..24 are copied unchanged into the permutation input.
6. Enforce A1 and A2 at the call site; packing must be total but the caller owns the bounds.

## Limitations

This note documents and verifies the packing contract by inspection against the pinned
revision; it does not formalize the round trip as a Lean theorem, and it says nothing about the
permutation `π` itself or about the squeeze/grind arms (covered by the credited records cited
above). If the upstream `rateScalars`, `dsPowNonce`, or the `E` modulus changes, A1/A2 must be
re-derived.
