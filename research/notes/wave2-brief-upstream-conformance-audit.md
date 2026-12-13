# Wave 2 Targets 1, 2 and 4 checked against the pinned upstream sources

Pins: `ethereum/EthLib@212d502f4cdecf59985e427a7c31e5a623be5416` (`E/` below means `EthLib/Cryptography/`) and `leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080` (`F/` means `formal/`). I read every cited line at these commits. Line numbers refer to those commits.

The Wave 2 brief (`README.md` on `main` at `47e88ee`: Target 1 at L18–21, Target 2 at L23–26, Target 4 at L33–36) sets the scope of three Target goals. This note checks the constants, file paths and "open" status that the brief gives for them against the pinned code. Six findings follow. Two are factual errors that a closer would otherwise put into a theorem statement. Three show that the goal, as worded, is already proved upstream. One is a precondition the goal statement has to carry.

## F1. Target 2(b): the signature is 7,740 bytes, not 7,732 or 7,738

- `E/Sphincs/Constants.lean` L172–174: `SIG_SIZE = RANDOMIZER_LEN + FORS_TREES * TREE_OPENING_SIZE + 2 * layerSigSize LOWER_HEIGHT + layerSigSize TOP_HEIGHT` = 16 + 24·176 + 2·1156 + 1188 = **7740**.
- This is proved: `sig_size_eq : SIG_SIZE = 7740 ∧ …` (`E/Proofs/Sphincs/Constants.lean` L78), plus `fors_size_eq` = 4224 (L67), `lower_layer_sig_size_eq` = 1156 (L70) and `top_layer_sig_size_eq` = 1188 (L73).
- The encoder's docstring (`E/Sphincs/Serialization.lean` L55–60), the module README (`E/Sphincs/README.md` L220) and leanVM's own statement (`F/Statement/LeanSphincs.lean` L171–172, "bottom first: 7740 bytes") all say 7740.

Neither 7,732 nor 7,738 appears in either repository. They are 8 and 2 bytes short of the real size. No per-layer counter accounting gives them either: the three 4-byte counters total 12. A bijection theorem stated at either length would describe a format that does not exist upstream.

## F2. Target 2(c): the 515-permutation bound is an upstream theorem

- The brief's decomposition `2 + 264 + 4 + 3 + 192 + 24 + 26 = 515` is copied word for word from the docstring of `verifyWith` (`E/Sphincs/Verify.lean` L84–96).
- `VERIFY_PERMUTATIONS` (`E/Sphincs/Constants.lean` L185–199) charges `permutations len = len / 136 + 1` per call (L179–182). `verify_permutations_eq : VERIFY_PERMUTATIONS = 515 ∧ …` is proved in `E/Proofs/Sphincs/Constants.lean` L85.
- `isChargeBound_verifyWith_permutations` (`E/Proofs/Sphincs/QueryBound.lean` L491) proves that on every path `verifyWith` is charged at most `VERIFY_PERMUTATIONS`, for any `H` charged `permutations x.size` per call.
- The call count is also proved: 491 calls (`verifyCalls_eq`, `E/Proofs/Sphincs/Unforgeability/VerifyQueries.lean` L330), and exactly 491 on an accepting signature (`length_verifyQueries_of_verify`, L366).

"Exact conformance to the 515 bound" is therefore not an open problem at this pin. All that is left is a restatement inside the track's Mathlib-only image.

## F3. Target 2(b): the signature-serialization bijection is an upstream theorem

In `E/Proofs/Sphincs/Serialization.lean`:

- `decodeSignature_encodeSignature` (L188)
- `encodeSignature_decodeSignature` for `bytes.size = SIG_SIZE` (L272)
- `encodeSignature_injective` (L297)
- `decodeSignature_badSize` (L309)
- the public-key analogues (L173, L260, L292, L304)

The decoder accepts exactly the 7740-byte strings, and every one of them decodes (`E/Sphincs/Serialization.lean` L123–144).

## F4. Target 2(a): ADRS injectivity is upstream, `H_msg` has no ADRS, and a precondition is needed

- **Upstream theorems:**
  - `encodeAdrs_inj` (`E/Proofs/Sphincs/Address.lean` L102)
  - `AdrsType.code_injective` (L124; codes 0–7, `E/Sphincs/Address.lean` L79–87)
  - `keyAdrs_inj` (L211)
  - `adrsNode_inj` (L258)
  - `adrsFors_forsTreeIndex_inj` (L339)
  - `thInput_inj` (`E/Proofs/Sphincs/TweakableHash.lean` L25)
- **`H_msg` cannot be part of an ADRS statement.** Its input is `R | PK.seed | PK.root | M | BE_32(i)`, 84 bytes, with no address (`E/Sphincs/Digest.lean` L57–65). Its separation from addressed calls rests on input length. Addressed inputs are 48 + payload: 64 (`F`), 68 (encoding), 80 (tree node and `PRF`), 432 (`T_k`) and 1072 (`T_v`). None of these is 84. So the brief's "ADRS injectivity across all hash roles (`H_msg`, …)" cannot be stated as written. The `H_msg` case has to be a length-separation lemma instead.
- **Precondition.** The FORS tree index is `kappa * 2^(10 - z) + j` (`E/Sphincs/Fors.lean` L37–38). Without `j < 2^(10 - z)`, two different (tree, node) pairs share an address: `(kappa = 0, j = 2^(10 - z))` and `(kappa = 1, j = 0)`. Upstream carries this bound as a hypothesis (`E/Proofs/Sphincs/Address.lean` L339–342). A "strict" injectivity closer must carry it too, or the claim is false.

## F5. Target 1: wrong file for `PublicKey.toBytes`; cross-scheme separation is positional only

- **Wrong file.** The brief puts `PublicKey.toBytes` in `EthLib/Cryptography/Sphincs/Serialization.lean`. That file defines `encodePublicKey`, which concatenates the raw `pkSeed` and `root` bytes (L31–32). `Sphincs.PublicKey.toBytes` is leanVM's: `littleEndianBytes 16 publicSeed ++ littleEndianBytes 16 root` (`F/Statement/LeanSphincs.lean` L149–150).
- **Bridging step for Target 1.** The two agree only if each 16-byte EthLib field is read as the little-endian `BitVec 128` in leanVM. That is leanVM's convention throughout (`F/Statement/HashSignatures.lean` L57–59), but nothing pinned proves it as a lemma.
- **Identical rows.** The leanXMSS key serializes as root then parameter (`F/Statement/HashSignatures.lean` L51–55, L61–62). The leanSPHINCS key serializes as seed then root. `claimBytes` (`F/Statement/LeanVmGuest.lean` L74–76) adds no scheme tag. Both rows are `LE16 ‖ LE16 ‖ LE32(message)` over `BitVec 128 × BitVec 128 × BitVec 256`. So every 64-byte string is both a valid leanXMSS row and a valid leanSPHINCS row, with the first 16 bytes read as a root in one and as `PK.seed` in the other.
- **Where separation comes from.** The only thing that separates the schemes is position. `statementPreimage` (L102–110) places the leanXMSS list digest at bytes 32–63 and the leanSPHINCS list digest at bytes 64–95. `collisionCandidates` (L246–252) hashes the two lists separately. `claimBytes_inj` (`F/lean_vm/LeanVM/Guest/Binding.lean` L99) is likewise scheme-agnostic.
- **Consequence for Target 1.** "Zero cross-scheme confusion" cannot be proved row by row. It has to be stated at the statement-preimage level. An implementation that merged the two lists, or swapped the two digest slots, would produce a real confusion, and the pinned code rules this out only by fixed layout. D3's single `Claim := Key × BitVec 256` carrier models the bytes of both schemes faithfully, but it carries no information about which field is the root.

## F6. Target 4: no KoalaBear in pinned leanVM; wrong paths; both wire properties are upstream

- **Binary fields only.** leanVM's fields are `K = GF(2^64)` and `E = GF(2^128)` (`F/Statement/Field.lean` L14–19, L38, L80). Wire words are read 8 little-endian bytes at a time, through the total map `K.ofLane` (`F/lean_vm/LeanVM/Wire/Encoding.lean` L107–110; `F/Statement/Field.lean` L99). Every 64-bit pattern is a field element, so the pinned wire format has no `< p` check to leave out.
- **The only KoalaBear reference is a comment** naming ArkLib's sampler (`F/lean_vm/LeanVM/Protocol/Field.lean` L27). The brief's KoalaBear non-canonical-limb demonstration therefore has no target at this pin.
- **Wrong paths.** `formal/Statement/Verifier/Wire/Spec.lean` and `LeanVM/Protocol/Verifier/Wire/OneEncoding.lean` do not exist. The files are `F/lean_vm/LeanVM/Wire/Spec.lean` and `F/lean_vm/LeanVM/Wire/OneEncoding.lean`.
- **Both properties are proved upstream.**
  - `roundTrip : RoundTripStatement` (OneEncoding L1967; statement in Spec L145) holds under `WireDecodable`.
  - `oneEncoding : OneEncodingStatement` (L2032; Spec L151) holds for every hash `h`: if `fromBytesWithHash h bytes = some p`, then `p.toBytes = bytes`. So the top-level decoder rejects trailing bytes. The streaming shape `parse (serialize x ++ rest) = some (x, rest)` can only be stated about internal readers such as `readWords` and `readU32s`, not about `Proof.fromBytes`.
- **Where canonical form is enforced.** The checks that keep the encoding unique are structural, not range checks: the leading-zero count `zerosOf`, `dedupByKey` over sorted paths, and sibling pruning (OneEncoding L262–300).

## What is still open (suggested restatements)

1. **Target 2.** Change the size to 7,740 (= 16 + 4224 + 1156 + 1156 + 1188). Mark (a), (b) and (c) as upstream (F2–F4). The new work is a bridge lemma between `encodeSignature`/`encodePublicKey` and leanVM's `Sphincs.PublicKey.toBytes` under the little-endian `BitVec` convention.
2. **Target 4.** Drop KoalaBear and fix the paths. The real gap is refinement. leanVM says that its Lean wire transcription matches `crates/verifier/src/wire.rs` only as test evidence, through `scripts/wire-diff.py` (`F/lean_vm/LeanVM/Wire/Encoding.lean` L18–21). A checked refinement against the Rust would be new. A local-model restatement would not.
3. **Target 1.** State cross-scheme separation over `statementPreimage` positions (F5), not over claim rows.

## Reproduction

```sh
git clone https://github.com/ethereum/EthLib && git -C EthLib checkout 212d502f4cdecf59985e427a7c31e5a623be5416
git clone https://github.com/leanEthereum/leanVM && git -C leanVM checkout d3228718029c792de015f75f469624ba2ac8f080
sed -n 155,199p EthLib/EthLib/Cryptography/Sphincs/Constants.lean
sed -n 75,88p EthLib/EthLib/Cryptography/Proofs/Sphincs/Constants.lean
grep -rn -i koala leanVM/formal
sed -n 99,110p leanVM/formal/lean_vm/LeanVM/Wire/Encoding.lean
```

The arithmetic, using the formulas in `Constants.lean`:

```python
N,V,K,A,P=16,64,24,10,48; layer=lambda h:4+V*N+h*N; perm=lambda n:n//136+1
assert N+K*(N+A*N)+2*layer(8)+layer(10)==7740
assert [2*perm(84),K*(perm(64)+A*perm(80)),perm(P+K*N),3*perm(68),3*64,3*perm(P+V*N),26*perm(80)]==[2,264,4,3,192,24,26]
```

## Limits

This note is non-formal. It proves no new theorem. Where it says something is proved upstream, it relies on the pinned upstream files compiling as their READMEs state; I did not rebuild EthLib or leanVM. It checks Targets 1, 2 and 4 only, and does not cover the EIP-8288/EIP-8504 side of Target 1, which open PR #13 addresses. The aliasing example in F4 is plain arithmetic about the address formula. It is not an attack: honest signers always satisfy the bound.
