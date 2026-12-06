# leanSPHINCS signature serialization is a byte-exact bijection at 7,740 bytes

Track `verified-ethereum`; pinned `ethereum/EthLib@212d502f`
(`EthLib/Cryptography/Sphincs/`); research note, 2026-12-06.

## Result

In the pinned EthLib, `encodeSignature` is a bijection from `Signature` onto the
set of byte arrays of length `SIG_SIZE = 7740`, and `decodeSignature` is its
inverse. So the encoding is canonical in the strict sense: every 7,740-byte
string decodes to exactly one signature and re-encodes to itself, and every
signature encodes to exactly 7,740 bytes. Both sides have cardinality
`2^61920 = 2^(8*7740)`.

Precisely:

```
∀ b : ByteArray, b.size = SIG_SIZE →
  ∃! s : Signature, decodeSignature b = .ok s ∧ encodeSignature s = b
∀ s : Signature, (encodeSignature s).size = SIG_SIZE ∧
  decodeSignature (encodeSignature s) = .ok s
```

This is part (b) of Wave-2 Goal 3, the canonical `Serialization.lean`
bijection. The only in-flight Goal-3 PR, #25, proves parts (a) ADRS injectivity
and (c) the 515-permutation bound and says part (b) is "intentionally left for a
separate follow-up bundle". This note is that part at the research-note level;
it claims nothing about (a) or (c).

## The pinned objects

All line numbers are at `EthLib@212d502f`.

- `Constants.lean`: `N = 16` (L29), `RANDOMIZER_LEN = N` (L45), `COUNTER_LEN = 4`
  (L56), `V = 64` (L77), `TOP_HEIGHT = 10` (L101), `LOWER_HEIGHT = 8` (L104),
  `FORS_TREES = 24` (L117), `FORS_HEIGHT = 10` (L119),
  `TREE_OPENING_SIZE = N + FORS_HEIGHT * N` (L162),
  `layerSigSize h = COUNTER_LEN + V * N + h * N` (L165), and
  `SIG_SIZE = RANDOMIZER_LEN + FORS_TREES * TREE_OPENING_SIZE
  + 2 * layerSigSize LOWER_HEIGHT + layerSigSize TOP_HEIGHT` (L172-174).
- `Verify.lean`: `PublicKey` (L24), `LayerSignature` with `counter : UInt32`,
  `chainValues : Vector Digest V`, `path : Vector Digest layer.height` (L32-39),
  and `Signature` with `randomizer`, `fors`, `bottom`, `middle`, `top` (L42-55).
- `Serialization.lean`: `encodePublicKey` (L31), `treeOpeningBytes` (L38),
  `encodeFors` (L42), `encodeLayerSignature` (L47), `encodeSignature` (L61),
  `decodePublicKey` (L76), `treeOpeningOfBytes` (L85), `decodeFors` (L96),
  `decodeLayerSignature` (L101), offsets `forsOffset`, `bottomOffset`,
  `middleOffset`, `topOffset` (L112-121), `decodeSignature` (L129).
- `Types.lean`: `toInt` (L32), `toByte` (L41), `packDigests` (L145),
  `splitDigests` (L161). `Base/Bytes.lean`: `packBytes` (L36), `readBytes` (L88).

The layout is a fixed concatenation with no offsets and no length prefixes:
`R || FORS || bottom || middle || top` (Serialization.lean L61-66).

## Exact arithmetic

| field | bytes | offset | contents |
|---|---:|---:|---|
| randomizer | 16 | 0 | `Vector UInt8 16` |
| FORS openings | 4224 | 16 | 24 trees × 176 |
| bottom layer | 1156 | 4240 | counter 4 + 64 chains × 16 + 8 path × 16 |
| middle layer | 1156 | 5396 | same shape |
| top layer | 1188 | 6552 | counter 4 + 64 chains × 16 + 10 path × 16 |
| **total** | **7740** | | |

One FORS opening is `176 = 16 + 10*16` (secret, then ten 16-byte path nodes).
Hence `4224 = 24*176` and

```
7740 = 16 + 4224 + 2*1156 + 1188.
```

Counting 16-byte words: `483 = 1 + 24*11 + 2*(64 + 8) + (64 + 10)`, so the
signature is `483*16 + 3*4 = 7728 + 12 = 7740` bytes. Equivalently it holds 482
`Digest`-typed fields plus one digest-sized randomizer (483 words) and three
4-byte counters. In log space:

```
61920 = 128                          # randomizer
      + 24*11*128                    # 24 FORS openings, 11 digests each
      + (32 + 64*128 + 8*128)        # bottom
      + (32 + 64*128 + 8*128)        # middle
      + (32 + 64*128 + 10*128)       # top
```

and `8*7740 = 61920`. The public key is `32 = 2*16` bytes, and
`decodePublicKey` likewise accepts every 32-byte string (Serialization.lean
L76-83).

## Which assumptions the proof uses

The bijection is not literally `rfl`; it rests on exactly these five facts.

**A1. Fixed-size packing.** `packBytes` discards only the length invariant of a
`Vector UInt8 n` (Base/Bytes.lean L36-41), and `readBytes b o n` at
`o + n ≤ b.size` returns exactly the slice `b[o .. o+n)` (L88-94). Hence for
every `n`-byte vector `v`, `readBytes (packBytes v) 0 n = v`, and re-packing the
slice at the same offset reproduces the input bytes.

**A2. Big-endian 4-byte words on the counter domain.** `toByte k x` is `toBE k
x`, the `k` low bytes of `x`, most significant first, and `toInt` is `ofBE`
(Types.lean L32-44). On `[0, 2^32)` the two are inverse for `k = 4`. The
encoder writes `sig.counter.toNat` (Serialization.lean L52-53); because
`counter : UInt32` (Verify.lean L34), that value is below `2^32`, so `toByte 4`
never truncates. Stating the theorem with `counter : Nat` would be false: the
encoder keeps only `x % 2^32`.

**A3. Fixed-width splitting.** `splitChunks` cuts a `(n*m)`-byte vector into `n`
consecutive `m`-byte chunks, and `packDigests` flattens a vector of digests back
(Types.lean L151-169). Hence `splitDigests (packBytes (ds.flatten)) = ds` for a
`Vector Digest n`.

**A4. Length is the only rejection.** `decodeSignature` branches only on
`bytes.size = SIG_SIZE`; every field read is discharged from that equality
(Serialization.lean L129-138). `decodePublicKey` does the same for 32 bytes
(L76-83).

**A5. The size constants are definitionally the field sizes.** The read proofs
in `decodeSignature` use `SIG_SIZE`, `forsOffset`, `bottomOffset`,
`middleOffset`, `topOffset` and `layerSigSize` (Constants.lean L162-174,
Serialization.lean L112-121), so the offsets that decoding reads are exactly the
lengths that encoding writes.

Under A1-A5 the two round trips follow componentwise: the randomizer and FORS
fields by A1/A3, each layer's counter by A2, its chain values and path by
A1/A3, and the top-level concatenation by A5. The `∃!` in the statement is
`decodeSignature b` itself, and encoding it reproduces `b` because the encoding
writes the same component bytes in the same order.

## Consequences and audit observations

1. **No non-canonical signature encodings.** The accepted set is exactly all
   `2^61920` byte strings of length 7,740. Unlike a compressed curve point, no
   string is rejected at the codec boundary; validity is `verify`'s business.
2. **Prefix-free at its boundary by length alone.** Any other length is
   rejected, so a 7,740-byte blob is never a proper prefix of an accepted blob.
   This is the byte-level fact behind carrying a signature as one fixed `data`
   field.
3. **The counter is the only field involving arithmetic.** The other 7,728
   bytes are 16-byte words concatenated verbatim.
4. **Same rule for public keys.** `PublicKey` is `16 + 16` bytes, every 32-byte
   string is one (Serialization.lean L76-83), and `|PublicKey| = 2^256`.
5. **Byte syntax, not semantics.** Nothing here says a decoded signature
   verifies or that a counter reaches a WOTS+C codeword; those are `verify`'s
   obligations and are outside this note.

## Reproduction

Python 3 standard library only. It recomputes every size, offset and cardinality
above as exact integers, implements the same fixed-offset codec, and checks both
round trips on random signatures and random 7,740-byte strings, plus the
counter map on all 16-bit values, the two 32-bit boundaries and random 32-bit
values. It also checks that lengths `SIG_SIZE ± 1` are rejected.

```python
import random
N,FORS,FH,V,CTR,HL,HT=16,24,10,64,4,8,10
OPEN=N+FH*N; lsz=lambda h:CTR+V*N+h*N
SIG=N+FORS*OPEN+2*lsz(HL)+lsz(HT)
assert (OPEN,lsz(HL),lsz(HT),SIG)==(176,1156,1188,7740)
words=1+FORS*(1+FH)+2*(V+HL)+(V+HT)
assert words==483 and SIG==16*words+3*CTR
exp=128+FORS*11*128+2*(32+V*128+HL*128)+(32+V*128+HT*128)
assert exp==8*SIG==61920
def be(k,x):return x.to_bytes(k,'big')
def pack(xs):return b''.join(xs)
def split(b,n,w):
    assert len(b)==n*w;return [b[i*w:(i+1)*w] for i in range(n)]
def enc_layer(c,chains,path):
    assert 0<=c<1<<32 and len(chains)==V and len(path) in (HL,HT)
    return be(CTR,c)+pack(chains)+pack(path)
def dec_layer(b,h):
    assert len(b)==lsz(h)
    return (int.from_bytes(b[:CTR],'big'),split(b[CTR:CTR+V*N],V,N),
            split(b[CTR+V*N:],h,N))
def enc_sig(r,fors,bot,mid,top):
    return r+pack(fors)+enc_layer(*bot)+enc_layer(*mid)+enc_layer(*top)
def dec_sig(b):
    assert len(b)==SIG
    o=N+FORS*OPEN
    bot=dec_layer(b[o:o+lsz(HL)],HL);o+=lsz(HL)
    mid=dec_layer(b[o:o+lsz(HL)],HL);o+=lsz(HL)
    top=dec_layer(b[o:o+lsz(HT)],HT)
    return b[:N],split(b[N:N+FORS*OPEN],FORS,OPEN),bot,mid,top
R=random.Random(205)
dg=lambda:[bytes(R.randrange(256) for _ in range(N))]
mk=lambda h:(R.randrange(1<<32),sum((dg() for _ in range(V)),[]),
             sum((dg() for _ in range(h)),[]))
tree=lambda:dg()+sum((dg() for _ in range(FH)),[])
opening=lambda:pack(tree())
for _ in range(2000):
    s=(dg()[0],[opening() for _ in range(FORS)],mk(HL),mk(HL),mk(HT))
    assert dec_sig(enc_sig(*s))==s and len(enc_sig(*s))==SIG
for _ in range(2000):
    b=bytes(R.randrange(256) for _ in range(SIG))
    assert enc_sig(*dec_sig(b))==b
for c in list(range(1<<16))+[0,(1<<32)-1]+[R.randrange(1<<32) for _ in range(4096)]:
    assert int.from_bytes(be(CTR,c),'big')==c
for n in (SIG-1,SIG+1):
    try: dec_sig(bytes(n));raise SystemExit('accepted wrong length')
    except AssertionError: pass
print('SIG_SIZE',SIG,'words',words,'bits',8*SIG)
print('roundtrips 2000 structured + 2000 random bytes; counter map ok')
print('PASS')
```

Output:

```
SIG_SIZE 7740 words 483 bits 61920
roundtrips 2000 structured + 2000 random bytes; counter map ok
PASS
```

## Prior art

- **PR #25** (open, other wallet): proves Goal-3 parts (a) and (c) and explicitly
  leaves (b), the canonical 7,740-byte serialization bijection, to a follow-up.
  This note takes exactly that part and does not overlap (a) or (c).
- **PR #2** (credited, D3): the leanVM duplex-transcript baseline. It contains
  no EthLib Sphincs serialization and no fixed-field codec theorem.
- **PR #7 / PR #9** (credited): multi-chunk transcript recovery and the exact
  `normalize` ambiguity characterization. Different objects, not signature bytes.
- **PR #17** (credited): recursive `NodeStatement` leaf binding. It binds proof
  digests, not the free-standing `Signature` codec at `Serialization.lean`.
- **EthLib@212d502f** itself: defines `encodeSignature`/`decodeSignature` and
  states no round-trip or cardinality theorem; a search of `EthLib` finds no
  `SIG_SIZE` or Sphincs-serialization specification lemma.
- Our own credited notes `post-quantum-signatures#133` (FORS+C last-tree
  omission, a signature-size and security tradeoff in `SPHINCS-`) and
  `pq-evm-blueprints#117` (EIP-8288 batch QROM capacity) are on different
  tracks, layers and constraints; no statement is reused and this note is not a
  re-parameterisation of either.

## Limitations

- Research note, not a Lean formalization. The universal bijection is argued
  from A1-A5 and the pinned definitions; the script checks the arithmetic and
  both round trips on sampled inputs, not on all `2^61920` strings. A formal
  closure needs the five lemmas in the track's Mathlib-only bundle, with `N`,
  `FORS_TREES`, `V` and the heights transcribed as literals.
- Only the `(4,64,128)` leanSPHINCS parameter set at `EthLib@212d502f` is
  examined. Other EthLib serializers (`XMSS`, BLS, Base64) are different objects.
- The note does not relate the codec to EIP-8504's frames, the 515-permutation
  bound, ADRS injectivity, or hash-schedule conformance; it is byte syntax only.
- Cardinalities count `Signature` records, not signatures that verify. The
  number of valid signatures for a key is a hash-security question.
- "Zero non-canonical encodings" holds at this pinned revision; a later EthLib
  that adds a structural check would change it.
