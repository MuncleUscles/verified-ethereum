# Wire-format canonicality at `leanVM@d3228718`: what `readProof` already enforces

Track `verified-ethereum`, Target 5 (`README.md` on `research`, L41–44). This is a non-formal conformance note. It answers the byte-level half of the target — `parse bytes = some (x, []) → serialize x = bytes` — by reading the pinned parser and pruner line by line, and by checking the padding/dedup invariant exhaustively on a bounded model. It does not claim a Lean proof of the full `WireDecodable` round trip.

## Pins

- `leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080`:
  - `formal/lean_vm/LeanVM/Wire/Encoding.lean` (called **E** below)
  - `formal/lean_vm/LeanVM/Wire/Spec.lean` (called **S** below)
  - `formal/Statement/Field.lean` (called **F** below)
- `MuncleUscles/verified-ethereum` `research` `README.md`, Target 5 (L41–44).
- Line numbers refer to those revisions.

## 1. The grammar is prefix-free by construction

Every field is read by a fixed-length primitive: `readBytes` (E L92–94), `readU32` (E L96–98, always four bytes), `readU32s` (E L100–106), `readWords` (E L108–111, always `8 * count` bytes), `readDigest` (E L113–117, always 32 bytes), and `readRows` (E L127–132). Counts are read as `u32` before the variable-length tail, so the parser always knows how many items to consume. There is no varint, no delimiter, and no length inferred from remaining bytes.

`readProof` (E L195–205) closes the grammar: after the stream and `phaseCount` phases it executes `guard input.isEmpty`. A byte string with trailing garbage is rejected, not silently accepted as a different proof. Therefore no accepted byte string is a strict prefix of another accepted byte string, and no two accepted strings differ only by field boundaries: boundaries are determined by the count fields.

## 2. Field limbs are already canonical

`K` is `BF64`. `K.ofLane` is `BF64.ofBitVec w.toBitVec` and `K.lane` is its inverse on the underlying bit vector (F L99–102); `K.toBytes` writes exactly that lane as eight little-endian bytes (F L105). `E` is the quadratic extension with basis `1, y` and irreducible `y² + g·y + 1` (F L52–76), so `E.ofLimbs`/`E.toBytes` (F L85, L108–109) are a unique two-limb representation. There is no non-canonical `K` limb of the kind that arises in prime-field packings: all 64-bit lanes are distinct `BF64` elements. A byte-level malleability attack cannot re-encode one field element with a different limb word.

## 3. Leaf padding is canonical exactly because of the minimal-row guard

`readPhase` (E L168–183) performs, in order:

1. read `count`, guard `count ≤ wireMaxQueries`, read `count` positions;
2. read `height`, `leafWords`, `rowWords`; compute `positions = distinctPositions queries` (E L70–72);
3. guard `height ≤ wireMaxHeight`, `leafWords ≤ wireMaxLeafWords`, `rowWords ≤ leafWords`, and `∃ last ∈ positions.getLast?, last >>> height = 0`;
4. read exactly `rowWords` words per distinct position (E L127–132); set `leaves = rows.map (paddedLeaf · leafWords)` (E L179);
5. guard `¬ (0 < rowWords ∧ ∀ leaf ∈ leaves, leaf.getD (leafWords - rowWords) 0 = 0)` (E L180).

Step 4 prepends exactly `leafWords - rowWords` zero words to each row. Step 5 says at least one leaf has a nonzero word at index `leafWords - rowWords`. Hence

```
min_{leaf ∈ leaves} leadingZeros(leaf) = leafWords - rowWords .
```

`prunePhase` (S L285–300) computes `zeros` as the leading zeros of the leaves after sorting and deduplicating positions, drops `zeros` words from every leaf, and writes only the remaining `rowWords` words. The reader's padding undoes exactly that drop: the value recomputed by the reader equals the value used by the writer. If step 5 were absent, an input with an all-zero first row word would be accepted with `rowWords` larger than needed, and the same proof object would have two byte encodings. The guard is therefore the canonicality condition, not merely a size check.

A bounded exhaustive check confirms the identity. For `leafWords ∈ 1..3`, `rowWords ∈ 0..leafWords`, two distinct positions, and row words drawn from `{0,1,2}`, all 819 phases accepted by the guard satisfy `zeros = leafWords - rowWords` and `read ∘ write = id` on the phase record:

```python
from itertools import product

def distinct_positions(xs): return sorted(set(xs))
def padded_leaf(row, lw): return [0]*(lw-len(row)) + list(row)
def leading_zeros(leaf):
    n = 0
    for w in leaf:
        if w != 0: break
        n += 1
    return n

def parse_phase(q, h, lw, rw, rows_by_pos):
    pos = distinct_positions(q)
    assert pos and max(pos) >> h == 0 and rw <= lw
    leaves = [padded_leaf(rows_by_pos[p], lw) for p in pos]
    assert not (0 < rw and all(l[lw-rw] == 0 for l in leaves))
    return q, h, lw, pos, leaves

def serialize_phase(parsed):
    q, h, lw, pos, leaves = parsed
    zeros = min(leading_zeros(l) for l in leaves)
    return q, h, lw, zeros, [l[zeros:] for l in leaves]

n = 0
for lw in range(1, 4):
    for rw in range(lw + 1):
        for rows in product(product(range(3), repeat=rw), repeat=2):
            phase = ([0, 1], 2, lw, rw, list(rows))
            try:
                p = parse_phase(*phase[:4], dict(zip(distinct_positions(phase[0]), phase[4])))
                s = serialize_phase(p)
                assert s[3] == lw - rw
                p2 = parse_phase(s[0], s[1], s[2], len(s[4][0]),
                                 dict(zip(distinct_positions(s[0]), s[4])))
                assert p2[4] == p[4]
                n += 1
            except AssertionError:
                pass
assert n == 819
```

## 4. Carried siblings are a function of positions, not of the proof author

`carriedSiblings` (E L77–86) derives the node keys at each level from `positions`. `readCarriedSiblings` (E L134–143) reads `carried.length` digests at each level and zips them with those derived keys. `prunePhase` (S L294–298) writes, for each level, one digest per node in `dedupByKey Prod.fst` after filtering `node ^^^ 1 ∉ nodes.map Prod.fst`. The set of keys and their order are computable from `positions` alone; the bytes carry only digests. Consequently there is no key stream that an adversary could reorder to obtain a second encoding of the same opening list. This is a deterministic-key argument, not a hash-collision assumption.

## 5. The honest-prover precondition the parser does not check

The parser does not check that all openings at one distinct position have equal leaves; `readProof` produces one leaf per distinct position and `fromBytesWithHash` reconstructs each query's path with `(positions.zip leaves).lookup query` (E L241–243). `WireDecodable h` in S L10–22 requires "two paths at one position equal" and agreement on shared nodes. So:

- **Byte-level non-malleability** (`parse bytes = some (x, []) → serialize x = bytes`) holds for the byte grammar described above without that precondition.
- **Proof-level round trip** (`fromBytes (toBytes p) = p`) additionally needs the `WireDecodable` hypotheses. A malformed proof object with conflicting leaves at one position has no second byte encoding either — the bytes simply cannot represent the conflict — but it is outside the round-trip theorem.

This distinction matters for Target 5: a strict byte-level claim can be stated against the parser alone; the full streaming round-trip claim must keep the `WireDecodable` premise.

## Limitations and counter-arguments

- This is a source audit plus a finite model, not a Lean theorem. The exhaustive check covers leaf-width ≤ 3 and two positions; it does not cover `wireMaxQueries`, `wireMaxHeight`, or arbitrary field sizes.
- I did not execute `KeccakHash` or the Rust prover; agreement of `K.toBytes` with the Rust wire writer is taken from the pinned source comments (E L16–21).
- The prefix-free argument depends on `readU32` reading exactly four bytes; a future change to a varint count would invalidate it.
- Prior work: accepted verified-ethereum contributions cover transcript/digest binding (`pr-2`, `pr-7`, `pr-9`, `pr-17`); formal wire-prefix work is an open target, not a credited result here. This note is the first non-formal byte-level canonicality audit of the pinned `Encoding.lean`/`Spec.lean` pair found in the repository's `research/notes` directory and open/merged PR list as of 2026-12-05.
