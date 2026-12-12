# ADRS word confusion breaks SPHINCS-style verifiers silently: a reproduced failure mode, and why gas cannot detect it

**Track:** verified-ethereum, Target 3 (EthLib `leanSPHINCS` ADRS tweak-injectivity conformance, README §Open Goals). **Pins.** `ethereum/EthLib@212d502f` (`EthLib/Cryptography/Sphincs/Address.lean`, `Verify.lean`); FIPS 205 §4.2–§4.3; `ethereum/EIPs` PR #12672 (EIP-8504, `leanSPHINCS` proof frames). Test vehicle: the fixed-shape SPHINCS+-style kernel from `MuncleUscles/pq-ratchets` baseline `sphincs-fors-wots-evm` (`Reference.sol`, selector `920c83b2`, FORS K=10/A=6, WOTS w=4, Merkle height 8, 129 tweakable-Keccak calls).

## What this note establishes

1. **A one-word ADRS transposition breaks verification while looking cheaper.** In an EVM implementation of the FIPS 205 address schedule, placing the node index in the height word instead of the index word corrupts the FORS hashes, rejects every valid signature, and *lowers* measured frame gas from 16,653 to 1,706 on the same vectors. Gas-only evaluation therefore ranks the broken verifier as ~10x cheaper than the correct one.
2. **The failure is reproduced, not hypothesized.** A buggy hand-optimized verifier and the corrected verifier were both deployed on a local Anvil (Prague) instance and run against the same 13-vector suite (8 valid, 5 single-bit-corrupted). Buggy: 5/13 agreement, all 8 valid vectors rejected. Corrected: 13/13, gas constant at 16,653.
3. **The corrupted word is exactly the word Target 3 asks about.** The confusion is between the height word and the index word — EthLib's `word2`/`word3` in `encodeAdrs`, i.e. `adrsFors(idx, z, j) = enc(0, tau, 3, e, z, j)`. Spec-level injectivity of the address layout does not protect an implementation that transposes those two words.
4. **Consequence for conformance testing.** An EIP-8504 verifier acceptance check that measures gas (or the 515-permutation bound) without an equivalence check against the reference address schedule can accept a verifier that rejects valid signatures. The note proposes a minimal differential suite (defined in §4) as a required conformance check.

## Prior art

- **PR #62 (open)** — line-by-line audit that EthLib's ADRS layout *does* separate domains (positive conformance result: cross-role separation, 7,740-byte canonicality, 271/352/433/515 permutation counts). This note is the converse direction: it shows what happens when an *implementation* transposes two words of that same layout, with a reproduced counterexample. It does not re-audit EthLib's layout and does not dispute PR #62's findings.
- **PR #134 (closed, unmerged)** — leanSPHINCS signature serialization as a 7,740-byte bijection (Goal 3b). Serialization, not address-word confusion; untouched here.
- **PR #151 (open)** — three costs of one leanSPHINCS verifier (491 calls, 515 permutations, 879 budget). A cost accounting of a *correct* verifier; it does not test what a wrong verifier costs.
- **PQS PR #232 (open)** — measured verifier execution puts the q_s=2^16 SPHINCS- gas floor on a value for *correct* verifiers. My §3 shows the floor is meaningless without equivalence: the broken verifier sits far below it.
- **pr-135 / PQS research note** — unverified Python float parameter sweep under the compressed FORS+C predicate. A parameter search, not an implementation failure-mode study.
- No merged note on verified-ethereum (7 merged notes: #237, #182, #154, #132, #82, #78, #69) concerns ADRS misplacement or gas-vs-equivalence. The author's 1-credited-note cap on this track is unused.

## 1. The two address layouts (cited, not re-derived)

**FIPS 205 / EthLib** (`Address.lean` L55–85, L243–250). An address is 32 bytes: layer (4) | tree (12, first 4 bytes zero) | type (4) | key pair `u_1` (4) | `word2` (4) | `word3` (4). `adrsFors(idx, z, j) = enc(0, tau, 3, e, z, j)`: the FORS height `z` goes in `word2`, the node index `j` in `word3`. Every addressed hash is `H(PK.seed | ADRS | M)` (L40).

**Test kernel** (`Reference.sol` `adrs(kind, a, b, c) = bytes32((kind << 192) | (a << 128) | (b << 64) | c)`). A simplified 4×64-bit address: kind | a | b | c. The FORS node call is `adrs(3, i, j+1, idx>>(j+1))` — height in field `b`, node index in field `c`. Fields `b`/`c` play exactly the roles of EthLib's `word2`/`word3`; the layout is simplified, the failure class is identical.

## 2. The reproduced failure

The buggy implementation (fully unrolled Yul, `Optimized3`) builds the FORS node address as `or(CONST, shl(64, shr(j+1, idx)))`. The shift `shl(64, …)` lands the node index `idx>>(j+1)` in field `b` (bytes 16–23) instead of field `c` (bytes 24–31); field `c` stays 0 and field `b` becomes `(j+1) | (idx>>(j+1))` instead of `j+1`. Concretely, at level `j = 0`, tree `i = 0`: correct `adrs(3, 0, 1, idx>>1)`, buggy `adrs(3, 0, 1 | (idx>>1), 0)`.

Measured consequences on the 13-vector suite (Anvil, Prague, `cast trace` frame gas; vectors: 8 valid, 5 with one bit flipped in `pkRoot` / `forsSig` / `wotsSig` / `authPath` / `md`):

| Verifier | Valid 8 | Corrupted 5 | Agreement | Frame gas |
|---|---|---|---|---|
| Buggy (`Optimized3`, 8,169 B) | 0/8 TRUE | 5/5 FALSE | 5/13 | 1,706 (constant) |
| Corrected (`Optimized7`, 10,600 B) | 8/8 TRUE | 5/5 FALSE | 13/13 | 16,653 (constant) |

Address-level count (Python model of `Reference.sol`, same 8 valid vectors): **326 of the 480 FORS node addresses differ** (35–46 of 60 per vector; the rest coincide only when `idx>>(j+1) = 0`, i.e. high levels of small indices). Every differing address feeds a `Th` call, so the FORS roots — and hence the WOTS leaf, the Merkle root, and the final comparison — are wrong. The verifier rejects valid signatures deterministically, not flakily.

## 3. Why gas cannot detect it

The buggy verifier's frame gas (1,706) is ~10% of the correct verifier's (16,653) on identical inputs, by the same measurement method. The mechanism is not "fewer hashes": the buggy code executes the same 129-call schedule. The gas collapse comes from the *result* being wrong, not the work being less — and a gas ladder that scores candidates by gas alone therefore prefers the broken implementation. Any EIP-7623 gas floor (PQS PR #232) or 515-permutation bound (Target 3c) presupposes a *correct* verifier; a verifier that fails equivalence is off the floor entirely, below it. Gas is a cost metric, not a correctness oracle.

## 4. Required conformance check (proposal)

Before any gas or permutation-bound claim is accepted for an EIP-8504 `leanSPHINCS` verifier, the candidate must pass this differential suite against the pinned reference address schedule:

- **8 valid vectors** (random `pubSeed`/`md`, `leafIdx < 256`, signatures built forward from the reference `forsRoot`/`wotsLeaf`/`merkleRoot`): candidate must return TRUE on all 8.
- **5 corrupted vectors** (one bit flipped in each of `pkRoot`, `forsSig[0]`, `wotsSig[0]`, `authPath[0]`, `md`): candidate must return FALSE on all 5.
- **Address audit**: for every FORS node call, the candidate's address bytes 16–23 must equal the height and bytes 24–31 the node index (in the kernel's 4×64-bit layout; `word2`/`word3` in FIPS 205 terms). A candidate that places the index in the height word fails even if its gas is lower.

Reproduction: implement `Th = trunc_128(keccak256(pubSeed ‖ adrs ‖ m))` and the `forsRoot`/`wotsLeaf`/`merkleRoot` schedule exactly as in `Reference.sol` (`adrs(3,i,j+1,idx>>(j+1))` for FORS nodes, `adrs(0,leafIdx,i,t)` for WOTS steps, `adrs(2,j+1,leafIdx>>(j+1),0)` for Merkle nodes, `adrs(5,0,0,0)` for the final check); build valid vectors forward from random seeds; flip one bit per corrupted vector; deploy candidate and reference on Anvil and compare all 13 outcomes plus frame gas.

## Limitations

Research note, not a formal proof: no Lean theorem is claimed. The finding is demonstrated on the simplified 4×64-bit kernel address, not on EthLib's full 8-word layout; the mapping `b`/`c` ↔ `word2`/`word3` is by role, and a reviewer should confirm it against `Address.lean` at the stated pin. The gas figures are local-Anvil frame-gas measurements (Prague), not the track's symbolic worst-case checker values; the *ordering* (broken ≪ correct) is the claim, not the absolute numbers. EIP-8504 is a moving draft; line citations are valid only at the stated pins.
