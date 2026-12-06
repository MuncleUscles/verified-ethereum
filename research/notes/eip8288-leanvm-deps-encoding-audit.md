# EIP-8288 `get_deps_hash` vs leanVM `claimListDigest` / `statementDigest`: a byte-level compatibility audit

**Track:** verified-ethereum, Wave 2 note direction 2 ("EIP-8288 vs leanVM
public-input encoding audit"), extended to the full statement digest that
Target 6 (IV-D conformance) relates to the EIP-8288 dependency digest.

**Pins.** leanVM `formal/Statement/LeanVmGuest.lean` at
`leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080` (the track pin).
EIP-8288 at `ethereum/EIPs` master, last commit touching `EIPS/eip-8288.md`:
`c7cc5197513cd062a0fa0dc81cb66e5760228ac6`. Line numbers hold only at these
pins; EIP-8288 is a Draft and both sides can move.

## What this note establishes

The aggregation circuit's public input on the leanVM side (a node's
`statementDigest`) and on the EIP-8288 side (a block's `block_deps_hash`) are
**not two encodings of one digest**: they differ in the hash function, in the
claim-row field order, in whether the scheme is hashed, in sorting,
deduplication and multiplicity, in a context-dependent substitution the EIP
performs and leanVM does not, and in the outer structure (IV, DA digest,
deferred bytecode claim, node scope vs block scope). Section 2 gives the
line-cited matrix; Section 3 gives computed byte-level witnesses; Section 4
lists exactly what a Target 6 adapter must therefore do. One component is
byte-compatible: the leanSPHINCS public-key layout.

## Prior art and scope limits (read before judging novelty)

- **pr-19** (credited, 300) audited the Wave 2 brief's *premises* (signature
  size 7740, the 515-permutation bound and the serialization bijection already
  being upstream theorems, ADRS facts). Its F5 observed that leanVM's leanXMSS
  and leanSPHINCS claim rows are byte-identical 64-byte strings separated only
  by `statementPreimage` position. This note does not re-audit brief premises;
  it compares the two *digest constructions* against each other.
- **pr-28** (credited, 300) compared how an *account* reads the leanSPHINCS
  dependency triple across EIP-8504 and four EIP-8288 draft heads against
  EIP-8141 frame data. It did not compare the digest functions
  (`claimListDigest`/`statementDigest` vs `get_deps_hash`); that is the whole
  subject here.
- **pr-20 / pr-41** (credited) concern the D3 duplex algebra, a different
  component; nothing here restates them.

## 1. The two constructions

**leanVM** (`LeanVmGuest.lean`). "Each digest is Keccak-256 of its preimage"
(L69). A claim row is key bytes first, then the message:
`claimBytes` (L74–76) `= publicKeyBytes claim.1 ++ littleEndianBytes 32 claim.2`
(64 bytes). `claimListPreimage` (L78–80) is the plain concatenation
(`flatMap`) of the rows **in list order, duplicates kept, no length prefix, no
count**. `claimListDigest` (L85–88) is Keccak-256 of that preimage. The node's
public input is one level up: `statementPreimage` (L102–109) `= digestBytes iv
++ digestBytes (xmss list digest) ++ digestBytes (sphincs list digest) ++
digestBytes daDigest ++ deferredClaim words`, and `statementDigest` (L112–113)
is its Keccak-256. Multiplicity is semantically load-bearing on this side:
`SignatureClaimsHeld` requires the declared claims to be a sub-multiset
(`List.Subperm`) of the held ones — "a claim declared `n` times is held `n`
times".

**EIP-8288** (`eip-8288.md`). A dependency is a 96-byte triple: 31 zero bytes
++ 1 scheme byte (`LEANSPHINCS_SCHEME = 0x10`, `LEANSTARK_SCHEME = 0x11`),
then `data_hash` (32 bytes), then `verification_key_hash` (32 bytes)
(L62–64). `dependencies(tx)` (L96–101) substitutes `compute_sig_hash(tx)` for
any zero `data_hash`, and both `dependencies(tx)` and `dependencies(block)`
(L102–107) pass through `deduplicate_and_sort` (L109–120): the list is
**sorted and deduplicated**. The block digest is (L157–165):

```
get_deps_hash(deps) = DEPS_HASH(concat([ t.data_hash + t.verification_key_hash for t in deps ]))
```

i.e. the hashed row is `data_hash ++ verification_key_hash` (64 bytes), the
**scheme byte is not hashed**, and `DEPS_HASH` is **TBD** in the constants
table (L44); Security Considerations (L577): it is "the hash the aggregation
circuit uses for its claim-list digest, **BLAKE2s in the current tooling,
with BLAKE3 the leading choice to replace it**".

## 2. Compatibility matrix

| Aspect | leanVM @ d3228718 | EIP-8288 @ c7cc5197 | Compatible? |
|---|---|---|---|
| List-digest hash | Keccak-256 (L69, L85–88) | `DEPS_HASH` = TBD (L44); BLAKE2s in current tooling, BLAKE3 leading candidate (L577) | **No** (unless DEPS_HASH is finally fixed to Keccak-256, which the text does not say) |
| Row field order | key (32B) ++ message (32B LE) (L74–76) | `data_hash` ++ `verification_key_hash` (L159–163) — message-side first | **No** (reversed) |
| Scheme separation | XMSS and SPHINCS lists hashed separately; separation by position in `statementPreimage` (L102–109) | Scheme byte present in the triple but **excluded** from `get_deps_hash` input (L159–163); separation only via the sort order of triples | **No** (different mechanism; a leanSPHINCS dep and a hypothetical same-bytes leanSTARK dep would hash identically — currently moot because `get_deps_hash` is defined only for LEANSPHINCS lists, L165) |
| Sorting | None — order is part of the preimage (L78–80) | `deduplicate_and_sort` at tx and block level (L96–120) | **No** |
| Duplicates / multiplicity | Kept; multiplicity is proved about via `List.Subperm` | Removed by dedup (L112–120); gas is still charged per declaration, but the digest cannot see multiplicity | **No** — information-destroying direction (see §3) |
| Zero `data_hash` | No substitution; the message element is hashed as-is | Zero `data_hash` is replaced by `compute_sig_hash(tx)` inside `dependencies(tx)` (L96–101) — the digest depends on the containing transaction | **No** |
| Message semantics | The 32 bytes are the message itself, a field element in little-endian (`littleEndianBytes 32`, L74–76) | `data_hash` is the *message hash* (`msghash`) for LEANSPHINCS (L63) — one hash level higher | **No** — an adapter must hash the message first |
| leanSPHINCS key bytes | `Sphincs.PublicKey.toBytes` = seed (16B) ++ root (16B) | `verification_key_hash` = `PK.seed (16 bytes) \|\| PK.root (16 bytes)`, "the order the aggregation circuit hashes it in" (L64) | **Yes** |
| Outer structure | Two-level: IV, both list digests, DA digest and the deferred bytecode claim are bound into `statementDigest` (L102–113); scope = one aggregation node | Flat: one hash over the block's whole sorted dep list; no IV, no DA component, no deferred claim; scope = one block (L157–165) | **No** |
| Recursion | Structural: child statement digests enter the parent through the batching of child claims (`childClaims`, `DeferredClaimBatched`) | Proof-level: the recursive STARK's public input is `(get_deps_hash(inner_deps), AGGREGATED_VK)` (Recursive STARK Proof Structure) | Different layer entirely |
| Cardinality limits | Claim lists are unbounded `List`s | `MAX_DEPENDENCIES_PER_FRAME = 256`, `MAX_SIGS_PER_TX = 16` | Adapter must enforce |

## 3. Computed witnesses

Reproduction script (Python 3, pycryptodome Keccak; BLAKE2s from `hashlib`).
Toy claim: `pk = 0x00..0x1f` (seed `00..0f`, root `10..1f`), `msg = 0x42×32`;
second claim `c2`: `pk = 0xaa×32`, `msg = 0x07×32`. The same 32 bytes are fed
as the EIP `data_hash`, isolating *encoding* differences from the
message-hash level difference in the matrix.

```python
import hashlib
from Crypto.Hash import keccak

def k256(b):
    h = keccak.new(digest_bits=256); h.update(b); return h.digest()
def b2s(b):
    return hashlib.blake2s(b, digest_size=32).digest()

pk  = bytes(range(0x00, 0x20)); msg = bytes([0x42] * 32)
pk2, msg2 = bytes([0xAA] * 32), bytes([0x07] * 32)

# leanVM: claimBytes = pk ++ msg; preimage = concat in order, dups kept
def leanvm_preimage(claims): return b"".join(p + m for (p, m) in claims)
def leanvm_digest(claims):   return k256(leanvm_preimage(claims))

# EIP-8288: dedup + sort triples; hash concat(data_hash ++ vk)
def eip_deps(claims): return sorted({(0x10, m, p) for (p, m) in claims})
def eip_preimage(claims): return b"".join(dh + vk for (_s, dh, vk) in eip_deps(claims))

c1, c2 = (pk, msg), (pk2, msg2)
```

Output (run 2026-12-05):

```
keccak256('') self-check: c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470
leanVM preimage [c1]      : 000102...1e1f 4242...42        (pk || msg)
EIP    preimage [c1]      : 4242...42 000102...1e1f        (msg || pk)
leanVM digest  [c1]       : 6bdefa3f7d88ea852965c6c1c38e71f82920ff3aef01beb1251a61be504d6660
EIP deps_hash K256 [c1]   : 01b1e65c5aa24f29467e83ff32ba2100b8fbed055ccb4fc3a109e0e109b8e819
EIP deps_hash B2S  [c1]   : c83819d6e88577a012eed3bd66aee5fff9c42e88c74f312ee595afc0a0ff3ffc
order: leanVM [c1,c2]==[c2,c1] preimage? False | EIP digest equal? True
mult : leanVM [c1]==[c1,c1] digest?   False | EIP digest equal? True
```

Three pairwise-distinct digests for one and the same claim, and the two
invariances (permutation, duplication) hold on the EIP side and fail on the
leanVM side. Concretely: the leanVM statements with claim lists `[c]` and
`[c, c]` have different statement digests but map to the *same* EIP-8288
dependency set and the same `block_deps_hash`; no function of the EIP digest
can recover which leanVM statement was meant. The self-check line confirms
the Keccak implementation against the constant EIP-8288 itself prints for the
empty-proof hash.

## 4. What a Target 6 adapter must do

Target 6 asks for the exact relation between the formalized
`claimListPreimage` and EIP-8288's `dependencies(block)`. From the matrix, a
canonical adapter is a *translation*, not a reinterpretation, and must:

1. Re-hash the message: map each leanVM claim's message element to the
   EIP's `msghash` before forming `data_hash`.
2. Swap the row fields (key-first → hash-first) and re-attach the scheme
   byte for the triple form, knowing the byte is dropped again by
   `get_deps_hash`.
3. Sort and deduplicate — and record, outside the digest, the multiplicity
   and order information this destroys, since leanVM soundness statements
   (`SignatureClaimsHeld`) quantify over multisets.
4. Never carry a zero `data_hash` across: on the EIP side it is not a value
   but a per-transaction substitution instruction.
5. Fix `DEPS_HASH` before any equality statement is even type-correct: as
   long as it is TBD/BLAKE2s, *no* leanVM Keccak-256 digest can equal a
   `block_deps_hash`, for any input.
6. Treat the DA digest, the deferred bytecode claim and the IV as
   leanVM-only components with no EIP-8288 counterpart; they must be bound
   by a separate commitment if a combined statement is wanted.
7. Enforce the EIP cardinality caps (256/frame, 16 sigs/tx) that the leanVM
   model does not have.

## Limitations

- This is an audit note, not a proof: no Lean theorem is claimed. The
  divergences are definitional (read off the two pinned texts) plus the
  computed witnesses of §3.
- `DEPS_HASH` is genuinely TBD in the EIP; §3 therefore evaluates both the
  current-tooling instantiation (BLAKE2s) and the hypothetical Keccak-256
  one. The field-order, sorting, multiplicity, substitution and structure
  divergences are independent of that choice.
- The leanVM side is taken from the pinned Lean formalization, which the
  track treats as normative for the guest program; the Python guest
  (`guests/lean_ethereum.py`) was not re-audited line by line here.
- `digestBytes`/`E.toBytes` widths are as documented in the file's own
  comments (digests as 32-byte values, field elements as two-limb
  little-endian); the claim-list comparison does not depend on them.
- EIP-8288 is a Draft (and EIP-8141/8504 are moving with it); if
  `DEPS_HASH` is fixed or the triple layout changes, the affected matrix
  rows must be re-checked at the new pin.
