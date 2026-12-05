# leanXMSS conformance audit: EthLib's XMSS against its own specification and RFC 8391

Research computation for the verified-ethereum track. Sources, all
pinned: EthLib at `212d502f` (`EthLib/Cryptography/Xmss/*`); the scheme's
specification draft in leanVM at `4af2cdd` (`doc/lean_xmss/main.tex`,
cited as "the note"); EthLib's committed test vectors (the known-answer
cases computed by an independent implementation per the EthLib README);
RFC 8391, Sections 3 to 6 and Tables 1 to 5.

Method: the scheme was transcribed into Python (stdlib only; Keccak-256
from FIPS 202) from the Lean sources, and had to reproduce EthLib's
committed vectors before any number below was trusted. A conformance audit, not a security claim.

## Headline findings

1. **leanXMSS is not an RFC 8391 XMSS variant, and does not claim to be
   one on any checkable point.** It shares only the hypertree idea with
   XMSS^MT (two tree layers, one-time keys at the leaves). Every
   load-bearing parameter and format differs from every RFC 8391 set: the
   hash, the one-time encoding, the address, the tree parameters, the
   public key and the message hashing (Sections 1 and 4 give each). The
   note's abstract calls the scheme "two layers of XMSS of height 16 over
   WOTS+C one-time keys": the layering is XMSS-like, everything below it
   is not RFC 8391's.
2. **Against its own specification, the EthLib code conforms on every
   checkable point, exactly** (Section 3): the independent known-answer
   public parameter reproduced byte for byte, the known-answer signature
   verified, all 36 committed verify test cases reproduced, both layers'
   leaves recomputed from the seed to the known-answer roots, the exact
   codeword count equal to the README's published constant, and the
   counted key-generation schedule equal to the unit to the bound proved
   in EthLib's own `Proofs/Xmss/Cost.lean`.
3. **The sharpest contrast is the verification schedule.** leanXMSS
   verification costs a *fixed* 172 hash calls (186 Keccak-f permutations)
   for every valid signature, because the target-sum code fixes the chain
   walk at 3v - T = 68 steps per layer. An RFC 8391 WOTS+ verification
   walks a message-dependent number of steps, compresses through an
   L-tree leanXMSS does not have, and is reported by the RFC itself at
   1,149 F-and-H calls for XMSS-SHA2_10_256 (Table 3).

## 1. The scheme and its parameters

A stateful hash-based signature scheme for a post-quantum Ethereum
consensus layer. One key signs at 2^32 leaf indices, each at most once.
Bottom layer: 2^16 Merkle trees of height 16 whose leaves are WOTS+C
one-time keys; bottom key `idx` signs the 32-byte message. Top layer: one
height-16 tree; top key `b = floor(idx / 2^16)` signs the 16-byte root of
bottom tree `b`. The top root with the public parameter P is the public
key. Every hash is one call of `Th(P, A, M) = H_0(P | A | M)`, the first
16 bytes of Keccak-256 over the 16-byte parameter, a 16-byte address and
a payload. WOTS+C replaces the WOTS+ checksum with a target-sum code
(Construction 6 of ePrint 2025/055, cited in the code): a digest is
signable only when its 64 base-4 digits have their last 6 equal to zero
and their first 58 summing to exactly T = 106, and the signer grinds a
randomizer (about 2^20 trials) until the digest is such a codeword.

| Parameter | leanXMSS | RFC 8391 analogue |
| --- | --- | --- |
| Hash | Keccak-256, output cut to 16 B | SHA2-256/512, SHAKE, full output |
| n | 16 bytes | 32 or 64 bytes, never truncated |
| Public parameter P | 16 B, derived from the seed | public seed, independent |
| Address | 16 bytes | ADRS, 32 bytes |
| Chains per key | v = 58 (of 64 digits, 6 forced 0) | len = 67 or 131 |
| Chain positions | 4 (base-4 digits, 3 steps) | w = 16 (15 steps) |
| Target sum T | 106, replaces the checksum | checksum in len2 = 3 chains |
| Layers / height | 2 x 16, lifetime 2^32 | h in {10,16,20}; MT (h,d) to (60,12) |
| Public key | 32 bytes | 64 or 128 bytes |
| Signature | 2,404 bytes | 2,500 to 104,520 bytes |

Derived sizes check: one layer's signature is 16 (randomizer) + 58 x 16
(chain values) + 16 x 16 (path) = 1,200 bytes; the signature is 4 (leaf
index) + 2 x 1,200 = 2,404 bytes; the public key is 16 + 16 = 32 bytes.

**Address layout** (16 bytes): bytes 0..3 LE32(lo) (key or node index),
bytes 4..6 LE24(hi) with `hi = a + 2^23 * layer`, byte 7 is
`tau + 32 * mu`, bytes 8..15 zero. Type codes tau: prf 0, chain 1, leaf 2,
node 3, param 5, rnd 7, msg 12. The layer is only bit 23 of hi; the chain
index is not in the address at all, it is appended to the payload, so all
58 chains share one address per step position. The RFC ADRS is 32 bytes
of big-endian words with types {0,1,2} and a keyAndMask word; leanXMSS
has no L-tree (the leaf is one hash of the 58 chain ends), no keyAndMask,
no separate layer/tree words, and little-endian fields throughout. The
two layouts share no field. Derivations use the full 32-byte output of
`H(P | A | S | suffix)`: scheme seed `S = H("leanXMSS" | S_0)`, public
parameter `P = H_0(0^128 | A_param | S)`, the 58 chain starts are the two
halves of 29 derivations at A_prf, and trial randomizers are a sum on the
randomizer base, not a hash, so each grinding trial costs one hash.

## 2. Hash-call schedules

One "call" is one Keccak-256 evaluation; "permutations" charges a k-byte
input `floor(k/136) + 1` Keccak-f permutations (the note's accounting;
only the 960-byte leaf hash input costs more than one, at 8).

Verification, per layer (identical on both): message digest 1 call; chain
walks `sum (3 - x_i) = 3v - T` = 68 calls; leaf hash 1 call / 8
permutations; path fold 16 calls. Layer total 86 calls / 93 permutations;
**full verification 172 calls / 186 permutations**. The 68 is not an
average: a codeword's digits sum to exactly T, so the walk total is the
same for every valid signature; a non-codeword digest stops verification
after that layer's single digest call.

One-time signing per layer, deterministic part: 1 randomizer-base
derivation + 29 chain-start derivations + T = 106 chain steps = 136
calls, plus grinding (mean 2^20.0045 trials at 1 call each, capped at
2^32). One height-16 tree: per key 204 calls; per tree 13,434,879 calls,
13,893,631 permutations. Key generation total: 13,434,881 calls,
13,893,633 permutations, exactly the bound proved in
`Proofs/Xmss/Cost.lean`.

RFC side, for scale (Tables 3 and 5, F-and-H calls, BDS worst-case
convention): verification 1,149 (XMSS-SHA2_10_256), 1,155
(XMSS-SHA2_16_256), 2,298 (XMSSMT-SHA2_20/2_256); key generation
1,238,016 for a 2^10-leaf tree. The units differ (an RFC chain step is
one F plus two PRF calls; the WOTS+ walk varies with the digest), and
counting every underlying evaluation puts an XMSS-SHA2_10_256
verification on the order of 1,800 evaluations against leanXMSS's fixed
172 calls. Indicative, not exact: the RFC's table convention cannot be
reconciled term by term from its text.

## 3. Validation gate

The transcription checks, in order (30 of 30 pass):

1. Keccak-256 against its two canonical vectors. Pass.
2. The public parameter derived from the known-answer seed
   (`S_0[i] = 37i + 11 mod 256`) equals bytes 16..32 of the committed
   known-answer public key, byte for byte. This pins the scheme seed, the
   derivation layout, the A_param encoding and the H_0 half selection.
3. The known-answer signature (message `m[i] = 7i + 3`, leaf
   `0xA5C37E19`) verifies under the known-answer public key.
4. All 36 committed verify test cases reproduce: valid cases verify;
   every tampered case (either layer), wrong-message, wrong-root,
   wrong-public-parameter and next-index cases, and the twelve
   codeword-edge cases (digit sum 105 or 107, nonzero tail digit) are
   rejected. 36/36.
5. Independent leaf recomputation: both layers' leaves recomputed from
   the seed alone (29 PRF derivations, 58 full chain walks, leaf hash)
   fold through the known-answer paths to the known-answer roots. This
   pins A_prf, the chain-start halves and the chain schedule end to end.
6. The codeword count, computed exactly:
   `[z^106] (1 + z + z^2 + z^3)^58 = 323504418562481994618807509487594`,
   equal to the constant published in the EthLib README, giving
   p = 2^-20.0045 and `ln P(all 2^32 trials fail)` about -4083,
   consistent with the README's "below exp(-4000)" (the note states the
   looser exp(-2^11); both are true).
7. The schedule arithmetic of Section 2 reproduces the note's tree-build
   cost and equals the key-generation bound proved in
   `Proofs/Xmss/Cost.lean` to the unit, and the 172/186 verification
   figures stated in `Verify.lean` and `Proofs/Xmss/QueryBound.lean`.

Not re-executed: a full key generation (13.4 million calls) or a full
signing search in pure Python. Every operation those computations consist
of is individually pinned by items 2 to 5, and their counts by item 7;
the one component exercised only at small scale is the grinding loop
itself (EthLib's generic `Wots.findFirst`).

## 4. Row-by-row against RFC 8391, and two design notes

Beyond the parameter table: forcing the RFC's own formulas at n = 16,
w = 4 gives len1 = 64, len2 = 4, len = 68; leanXMSS's 58 matches none of
these. Chain step: 1 hash call with the index in the payload, vs 1 F + 2
PRF with a per-chain address. Leaf: one hash of the 58 chain ends, vs an
L-tree of len - 1 masked H calls. Message hashing: per layer with a
ground randomizer, vs once with `H_msg(r | root | idx, M)`. Signature
randomness: 16 bytes per layer inside the signature, vs one n-byte r.
Index encoding: 4 bytes little-endian, vs big-endian. Lifetime 2^32
appears in no RFC set; at 2,404 bytes the leanXMSS signature is smaller
than every RFC set's while outliving all but the 2^40 and 2^60 MT sets.

Two differences are design choices, not defects. **P is derived, not
sampled:** the RFC's public seed is independent and keys the PRF
bitmasks; leanXMSS has no bitmasks, P's only job is domain separation
between keys, and it is a PRF output on the secret seed published in the
public key. **The security target differs:** the note targets NIST level
1 with 127 bits of classical security proved in Lean (the quantum bound,
about 64 bits, is a stated conjecture); the 16-byte digest is sized for
that target, while RFC 8391's n = 32 sets target 256-bit classical
security. Comparing the two on n alone would misread both.

Against the scheme's own note, no discrepancy was found: the parameter
table, chain and leaf formulas, randomizer construction, tree and path
formulas, serialization, address table, verification equation and its
cost, tree-build cost and codeword probability all agree, several byte
for byte or to the exact integer. Two presentational ambiguities: the
note states costs in permutations while code comments and the README mix
calls and permutations (the numbers agree once the unit is fixed), and
the note describes a stateless signer while the shipped secret key caches
up to 8 bottom trees, an implementation detail the proofs show produces
byte-identical signatures (`SecretKey.Reachable.signWith_fst`) but which
the note does not mention.

## 5. Limitations and relation to the track ledger

The transcription was validated on the verification path, both
derivations, and leaf recomputation for the known-answer key; full key
generation and signing were counted, not re-run (Section 3). The RFC-side
estimate is indicative for the reason given in Section 2. The audit
covers the scheme layer only (parameters, addresses, serialization,
schedules); it does not re-audit EthLib's Keccak beyond the canonical
vectors and the committed cases that exercise it, and makes no statement
about the security proofs in `Proofs/Xmss/` or other implementations.

On this track's ledger (36 records at survey), no record treats
leanXMSS: the only "xmss" mentions are incidental, and all credited
address and schedule work is leanSPHINCS. This audit is the first
leanXMSS record proposed on the track.
