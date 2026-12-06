# Three costs of one leanSPHINCS verifier: 491 hash calls, 515 permutations, and the 879-call budget of the SUF-CMA bound

Pins: `leanEthereum/leanVM@d3228718` (`formal/lean_sphincs/`, `formal/Statement/LeanSphincs.lean`, `doc/lean_sphincs/main.tex`) and `ethereum/EthLib@212d502f`. Line numbers are these pins.

## Summary

The pinned artifacts give three numbers for the cost of verifying one leanSPHINCS signature: 491, 515 and 879. They are not three estimates of one quantity. 491 and 879 count hash-oracle calls; 515 counts Keccak-f[1600] permutations. 491 is the exact maximum of the deployed verifier; 879 is the verifier's budget inside leanVM's SUF-CMA reduction. The budget is sound, but it is loose by exactly 388 calls (`3·128 + 4`). Both lemmas needed to remove the slack are already proved upstream, so the intermediate constant `265072 = 264193 + 879` can be restated as `264684 = 264193 + 491`; the end statement's slack `2^19` is unaffected. The document's `271361` key-generation permutations and the theorem's `264193` key-generation calls are likewise consistent once the unit is named.

## The three numbers

| quantity | definition | value | unit |
|---|---|---|---|
| EthLib `verifyCalls` | `2 + k(a+1) + 1 + d·66 + h` | 491 | hash calls |
| EthLib `VERIFY_PERMUTATIONS` | the same schedule with `permutations(len) = len/136 + 1` per call | 515 | Keccak-f[1600] permutations |
| leanVM `FORS.Concrete.verifyCalls` | `2 + k(a+1) + 1 + d(v(2^w−1) + 2 + max h_l)` | 879 | hash calls |

- EthLib defines `verifyCalls := 2 + 265 + 3·66 + 26 = 491` (`EthLib/Cryptography/Proofs/Sphincs/Unforgeability/VerifyQueries.lean` L181–184), proves `verifyCalls = 491` (L330), at most 491 on every path (L345), and exactly 491 on every accepting signature (L366). `VERIFY_PERMUTATIONS` is defined in `EthLib/Cryptography/Sphincs/Constants.lean` L185–199, and `verifyWith`'s own cost docstring gives the same `2 + 264 + 4 + 3 + 192 + 24 + 26 = 515` (`EthLib/Cryptography/Sphincs/Verify.lean` L80–96).
- leanVM defines `verifyCalls := digestCalls + k(a+1) + 1 + d(v(2^w − 1) + 2 + maxLayerHeight)` (`formal/lean_sphincs/FORS/Certificates/VerifyCost.lean` L16–21), evaluates it at the deployed parameters as `h26_verifyCalls : verifyCalls = 879` (`formal/lean_sphincs/FORS.lean` L56), and passes that 879 unchanged to the security theorem (`FORS.lean` L59–68; `formal/lean_sphincs/Sphincs/Security.lean` L17–18).
- The document repeats both: `515` permutations in §costs (`doc/lean_sphincs/main.tex` L296–306), and, in §security, `c = 265072`, "key generation's 264193 calls and the verification's 879" (L325).

## Reconciling 491 and 515

Both count the same calls. `permutations(len) = len/136 + 1` exceeds one only for the two long inputs: `T_k` is a single call of 432 bytes (4 permutations) and each `T_v` is a single call of 1072 bytes (8 permutations). Hence

`515 = 491 + (4 − 1) + 3·(8 − 1) = 491 + 3 + 21`.

Component by component, with `n = 16`, `k = 24`, `a = 10`, `v = 64`, `w = 2`, `T = 128`, `d = 3`, and heights `8, 8, 10`:

| component | calls | permutations |
|---|---|---|
| `H_msg`: two 84-byte calls | 2 | 2 |
| FORS: 24 leaves of 64 bytes and 240 nodes of 80 bytes | 264 | 264 |
| `T_k`: one 432-byte call | 1 | 4 |
| encodings: one 68-byte call per layer | 3 | 3 |
| chains: `3v − T = 64` 80-byte calls per layer | 192 | 192 |
| `T_v`: one 1072-byte call per layer | 3 | 24 |
| paths: one 80-byte call per height, `8 + 8 + 10` | 26 | 26 |
| **total** | **491** | **515** |

The FORS row is also proved, as a Rust-to-EthLib refinement rather than a cost row, in credited PR #152: `265` hash calls and `268` permutations for `fors_recover`, with the ordered query trace and 240 path visits. That submission explicitly does not claim the full verifier's totals or the 515 bound; the reconciliation below is about the full verifier.

## Reconciling 879 with 491

The FORS model's verifier (`formal/lean_sphincs/FORS/Scheme/RandomOracle.lean` L2580–2587) hashes the same inputs in the same order as `verifyWith` and `Verification.verify` (`formal/Statement/LeanSphincs.lean` L543–551), so 491 is also its tight maximum. `VerifyCost.lean` proves a coarser syntactic bound instead: `otsLeaf_calls` charges `numChains·(chainLength − 1) = 192` chain steps per layer, every chain walked to its end (L64–70), and `verifyLayers_calls` charges `maxLayerHeight = 10` path nodes on every layer (L110–118). At the deployed parameters both exceed the truth:

- A decoded encoding is a codeword, `Σ_i x_i = T = 128`. The verifier walks `3 − x_i` steps on chain `i`, so each layer walks exactly `3v − T = 64` steps, not 192. Slack: `3·(192 − 64) = 384`.
- The path heights are `8, 8, 10`, not `10, 10, 10`. Slack: `30 − 26 = 4`.

Hence `879 − 491 = 388 = 384 + 4`. The per-layer figures are 204 in the model against 74, 74 and 76 in truth.

The 879 is not an error. `verify_calls` (`VerifyCost.lean` L135–142) is a valid bound on every path, rejections included, and the reduction is entitled to use it; and `otsLeaf` returns `none` before any chain step when the counter does not decode (`RandomOracle.lean` L2458–2466), so no path exceeds 491 either. The point is that 879 is a budget, not the verifier's cost, and §costs' 515 and §security's 879 should not be read as two measurements of one thing.

## Key generation: 264193 calls against 271361 permutations

The same unit split explains the two key-generation numbers.

- `keygenHashCost := 258·2^k + 1 + 2(h_top − k)` (`formal/lean_sphincs/FORS/GraphView/Cost.lean` L2583–2589) is `258·1024 + 1 = 264193` hash calls for the full top tree (`k = h_top = 10`); `hashCalls_keygenFromSeed` proves the count (L2590–2598). Directly: `1024·(64 PRF + 192 chain + 1 T_v) + 1023 nodes + 2 derivations = 264193`.
- §costs (`main.tex` L308) gives `264·2^10 + (2^10 − 1) + 2 = 271361` permutations.

The gap is `7168 = 1024·7`: each of the 1024 top-tree leaves hashes one 1072-byte `T_v` input, which is one call but eight permutations. Both numbers are correct in their units.

## The slack is removable from upstream's own lemmas

The tight count is not merely observable; both steps it needs are already proved:

- `verification_chain_steps` (`RandomOracle.lean` L4313–4317) proves `Σ_i (chainLength − 1 − x_i) = 64` for every `Valid` encoding.
- `compressions_otsLeaf` (`formal/lean_sphincs/FORS/GraphView/Position.lean` L2455–2476) already uses it: after an admissible encoding, recovery costs `H.cost 68 + 64·stepCost + H.cost 1072`, i.e. the tight 64 steps and the real `T_v`.
- `compressions_verifyLayers` (L2486 ff.) bounds each layer by `layerCost lay = otsCost 16 + layerHeight lay·nodeCost` and is exact on accepting paths; `layerHeight_le` (`RandomOracle.lean` L2382) supplies the per-layer heights.

What is missing is only the `IsQueryBoundP` wrapper: `otsLeaf_calls` would need the produced word and its `Valid` proof threaded through (both are available: `encode_valid`, `Position.lean` L2436–2449), and `verifyLayers_calls` would use `layerHeight lay` instead of `maxLayerHeight`. With those, `h26_layered_adversary` instantiates at `264193 + 491 = 264684` instead of `264193 + 879 = 265072`, a 388-call (0.15%) reduction.

This note does not claim a machine-checked tight bound. It states the exact restatement and cites the upstream lemmas that supply its two inputs; the proof change itself has not been compiled.

## What the change does and does not buy

- The final statement is unchanged. `securitySlack = 2^19 = 524288` (`formal/Statement/LeanSphincs.lean` L782) already dominates both constants, with 259604 to spare over the tight one. The reduction is visible only in the intermediate random-oracle theorem and in the §security sentence that quotes `c`.
- For protocol accounting it matters which number is used. EIP-8504 charges per leanSPHINCS dependency; the deployed verifier costs 515 Keccak-f[1600] permutations (491 hash calls), while 879 is a reduction budget. A gas or witness model built on 879 calls would overstate the verifier's hash calls by 79% (879 against 491).
- It also fixes a reading of the document: `271361` and `264193` are not two estimates of key generation but its permutation and call counts.

## Reproduction

The script recomputes every number above from the parameter tuple alone and asserts each. It uses integer arithmetic.

```python
N,W,V,T,D = 16,2,64,128,3
H_L = (8,8,10); K,A = 24,10; RATE = 136
def perms(n): return n // RATE + 1
CH = V*(2**W-1) - T                                  # 64 chain steps per layer
calls = 2 + (K*(1+A)+1) + sum(1+CH+1+h for h in H_L)
perms_v = (2*perms(3*N+32+4) + K*(perms(3*N+N) + A*perms(3*N+2*N))
           + perms(3*N+K*N) + D*perms(3*N+N+4)
           + D*(CH*perms(3*N+N) + perms(3*N+V*N))
           + sum(H_L)*perms(3*N+2*N))
model = 2 + K*(A+1) + 1 + D*(V*(2**W-1) + 2 + H_L[-1])
L = 2**H_L[-1]
kg_calls = L*(V + V*(2**W-1) + 1) + (L-1) + 2
kg_perms = L*(V + V*(2**W-1) + perms(3*N+V*N)) + (L-1) + 2
assert (calls, perms_v, model) == (491, 515, 879)
assert (kg_calls, kg_perms) == (264193, 271361)
assert model - calls == 388 == D*(V*(2**W-1)-CH) + (D*H_L[-1]-sum(H_L))
print(calls, perms_v, model, kg_calls, kg_perms, kg_calls+model,
      kg_calls+calls, 2**19-(kg_calls+calls))
# 491 515 879 264193 271361 265072 264684 259604
```

## Limits

This is a written audit of pinned sources, not a machine-checked result. It reads the three schedules and recomputes their arithmetic; it does not rebuild leanVM or EthLib. The 491 figure for leanVM's verifier is argued from the schedule and from upstream's `verification_chain_steps` and `compressions_*`, not reproved as a query bound; the improved constant `264684` is therefore a proposed restatement of `h26_layered_adversary`, not a theorem. The note covers the verifier and key-generation costs only; signing's expected cost, the security proof's other constants, and the quantum statement are untouched. It does not claim the 879 bound is wrong, only that it is not tight and not the deployed cost.
