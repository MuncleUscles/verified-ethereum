# Three costs of one leanXMSS verifier: 172 calls, 186 permutations, and the 3,072-permutation budget of the SUF-CMA bound

Pins: `leanEthereum/leanVM@d3228718` (`formal/common/Common/XmssCost.lean`, `formal/Statement/LeanXmss.lean`) and `ethereum/EthLib@212d502f` (`EthLib/Cryptography/Proofs/Xmss/Cost.lean`, `Constants.lean`, `Verify.lean`). Line numbers are these pins.

## Summary

The pinned artifacts give three numbers for the cost of verifying one leanXMSS signature: 172, 186 and 3,072. They are not three estimates of one quantity. 172 counts hash-oracle calls; 186 and 3,072 count Keccak-f[1600] permutations. 172 and 186 are the exact cost of the deployed verifier; 3,072 is the verifier's budget inside leanVM's SUF-CMA reduction. The budget is sound, but it is loose by exactly 2,886 permutations (2,648 + 14 + 0 + 224). Both steps needed to remove the slack are already available upstream — the codeword's digit sum and the length-sensitive permutation charge — so the intermediate constant `verifyCost` can be restated from 3,072 to 186; the end statement's `securitySlack = 2^10` at 127 bits is unaffected. EthLib's exact key-generation figures (13,434,881 calls, 13,893,633 permutations) and leanVM's crude 107,479,041-permutation `keygenCost` are likewise consistent once the unit is named.

## The three numbers

| quantity | definition | value | unit |
|---|---|---|---|
| EthLib verifier cost | 2 layers × (1 digest + 68 chain + 1 leaf + 16 path) | 172 | hash calls |
| EthLib verifier cost | the same schedule with `permutations(len) = len/136 + 1` per call | 186 | Keccak-f[1600] permutations |
| leanVM `verifyCost` | `2 * layerRootCost` | 3,072 | permutation calls |

- EthLib proves verification takes at most 172 calls and at most 186 blocks (`Cost.lean` header, L26/L36), and charges verification at most 186, "that is `2 * (1 + 68 + 8 + 16)` blocks" (`isChargeBound_verifyWith_hashBlocks`, L611–617). The per-layer schedule — 1 digest, 68 chain steps, 1 leaf, 16 path nodes — is the credited note PR #69's §2, which also gives the 960-byte leaf input. The chain count is forced: `V * (CHAIN_LENGTH - 1) - TARGET_SUM = 58 * 3 - 106 = 68` (`Constants.lean`, `chain_hashes_eq`, L72).
- leanVM defines `thCost := 8` (`XmssCost.lean` L47), `otsLeafCost := thCost + chainCount * (3 * thCost) + thCost` (L171) = 1,408, `layerRootCost := otsLeafCost + layerHeight * thCost` (L214) = 1,536, and `verifyCost := 2 * layerRootCost` (L244) = 3,072, and proves `verify_cost` at that budget (L247–251). It feeds the statement's verifier unchanged (`sufCmaScheme_verify_cost`, L571–577).
- The scheme parameters agree on both sides: 58 chains, 4 positions, target sum 106, 2 layers of height 16 (`LeanXmss.lean` L84–96; `Constants.lean` L24–44).

## Reconciling 172 and 186

Both count the same calls. `permutations(len) = len/136 + 1` exceeds one only for the leaf hash: its input is `4 + 2 * 58 = 120` lanes, 960 bytes, so 8 blocks (`Cost.lean` L544–553). Every other input has at most 12 lanes, so one block. Hence

`186 = 172 + 2 * (8 - 1) = 172 + 14`.

Component by component, per layer (identical on both):

| component | calls | permutations | input bytes |
|---|---|---|---|
| message digest: `P ‖ A ‖ M ‖ rho` | 1 | 1 | 80 |
| chains: `3v - T = 68` steps | 68 | 68 | 64 each |
| leaf hash: one call of 960 bytes | 1 | 8 | 960 |
| path fold: 16 nodes | 16 | 16 | 64 each |
| **per layer** | **86** | **93** | |
| **full verification (×2)** | **172** | **186** | |

The 68 is not an average: a codeword's digits sum to exactly `T = 106`, so the walk total is the same for every valid signature; a non-codeword digest stops verification after that layer's single digest call (PR #69 §2; `Verify.lean`, `layerRoot_run_none`, L137–149).

## Reconciling 3,072 with 186

The leanVM model's verifier (`LeanXmss.lean`, `otsLeaf` L437–451, `layerRoot` L468–478, `verify` L488–502) performs the same steps in the same order as EthLib's `verifyWith` (`Verify.lean`, `verifyWith_run`, L180–190), so 186 is its exact accepting-path cost as well. `XmssCost.lean` proves a coarser syntactic bound instead: `recoverChain_cost` charges every chain its full 3 steps (`3 * thCost`, L136–142), and every `th` call is charged `thCost = 8` permutations whatever its input length (`th_cost`, L83–93). At the deployed parameters both exceed the truth:

- A decoded encoding is a codeword, `Σ_i x_i = T = 106`. The verifier walks `3 - x_i` steps on chain `i`, so each layer walks exactly `3v - T = 68` steps, not `58 * 3 = 174`. Slack: `2 * (58 * 3 * 8 - 68) = 2,648`.
- The path nodes are charged 8 permutations each instead of 1. Slack: `2 * (16 * 8 - 16) = 224`.
- The message digest is charged 8 instead of 1. Slack: `2 * (8 - 1) = 14`.
- The leaf hash is charged 8, which is exactly right — the only input that actually costs 8. Slack: `0`.

Hence `3,072 - 186 = 2,886 = 2,648 + 14 + 0 + 224`. The per-layer figures are 1,536 in the model against 93 in truth.

The 3,072 is not an error. `verify_cost` is a valid bound on every path, rejections included, and the reduction is entitled to use it; and `otsLeaf` returns `none` before any chain step when the digest is not a codeword (`LeanXmss.lean` L443), so no path exceeds 186 either. The point is that 3,072 is a budget, not the verifier's cost, and the statement's `verifyCost` should not be read as a measurement of the deployed verifier.

## Key generation: 13,434,881 calls against 13,893,633 permutations, and the crude 107,479,041

The same unit split explains the two key-generation numbers.

- EthLib proves key generation makes exactly `1 + 205 * 2^16 = 13,434,881` calls (`length_queriesWith_keyGenWith`, `Cost.lean` L720–722) and charges it at most `1 + 212 * 2^16 = 13,893,633` blocks (L572–575). The gap is `7 * 2^16 = 458,752`: each of the 2^16 leaves hashes one 960-byte leaf input, one call but eight permutations.
- leanVM's crude `keygenCost` is 107,479,041: `(chainCount / 2) * thCost = 232` secrets, `oneTimePublicKeyCost = 232 + 58 * 24 = 1,624`, `treeNodeCost = 2^16 * (1,624 + 8) + (2^16 - 1) * 8 = 107,479,032`, `keygenCost = 1 + (8 + 107,479,032)`. The crude count charges every chain walk at 3 steps and every hash at 8 permutations, where the exact count uses the codeword-forced 68 and the real input lengths.
- The crude `signCost` is 72,266,288,057 (randomizer grinding at the 2^32 cap dominates). The end bound `total_le : keygenCost + lifetime * signCost + verifyCost ≤ 2^128` (`XmssCost.lean` L536) holds with room to spare either way: the total is 310,381,343,808,237,865,985 with `verifyCost` and 310,381,343,808,237,863,099 restated at 186, against a 2^128 bound of about 3.4 × 10^38.

## The slack is removable from upstream's own lemmas

The tight count is not merely observable; both steps it needs are already available:

- The codeword condition is a definition, not a lemma to prove: `Codeword.Valid` requires `digitSum = targetSum` (`LeanXmss.lean` L349–357), so `Σ_i (3 - x_i) = 3 * 58 - 106 = 68` holds for every admissible encoding by arithmetic.
- The length-sensitive charge already exists: `keccakHash_cost_le` takes the block count `k` as a parameter, and `schemeSeedOf_cost` already instantiates it at `k := 0` for a 1-permutation input (`XmssCost.lean` L107–111); `th_cost` merely fixes `k := 7` for every input (L83–93).

What is missing is only the threading: `otsLeaf_cost` would need the produced word and its `Valid` proof threaded through (both are available: `otsLeaf` already decodes the word before walking, `LeanXmss.lean` L443–447), and `leafHash_cost`/`treeFold_cost` would charge each input at its real `len/136 + 1` instead of `thCost`. With those, `sufCmaScheme_verify_cost` instantiates at 186 instead of 3,072, a 2,886-permutation (94%) reduction of the intermediate constant.

This note does not claim a machine-checked tight bound. It states the exact restatement and cites the upstream definitions that supply its two inputs; the proof change itself has not been compiled.

## What the change does and does not buy

- The final statement is unchanged. `securitySlack = 2^10` (`LeanXmss.lean` L779) already dominates both constants, and `total_le` is dominated by `lifetime * signCost` (about 3.1 × 10^20 against a 2^128 bound); the reduction is visible only in the intermediate cost theorem and in the statement sentence that quotes `verifyCost`.
- For protocol accounting it matters which number is used. Verification under EIP-8288 (leanXMSS) costs the deployed 186 permutations (172 hash calls), while 3,072 is a reduction budget. A gas or witness model built on 3,072 would overstate the verifier's permutations by a factor of 16.5 (3,072 against 186).
- It also fixes a reading of the two artifacts: 172/186 and 3,072 are not two estimates of one cost but the exact cost and its loose budget, in different units of the same schedule.

## Reproduction

The script recomputes every number above from the parameter tuple alone and asserts each. It uses integer arithmetic.

```python
V, CHAIN_LEN, T, LAYERS, H = 58, 4, 106, 2, 16
RATE, THCOST = 136, 8

def perms(n):
    return n // RATE + 1

ots_leaf = THCOST + V * (3 * THCOST) + THCOST
layer_root = ots_leaf + H * THCOST
verify_cost = LAYERS * layer_root

chain_steps = V * (CHAIN_LEN - 1) - T
calls_layer = 1 + chain_steps + 1 + H
calls = LAYERS * calls_layer
perms_layer = perms(80) + chain_steps * perms(64) + perms(960) + H * perms(64)
perms_total = LAYERS * perms_layer

slack = verify_cost - perms_total
d_chain = LAYERS * (V * 3 * THCOST - chain_steps)
d_digest = LAYERS * (THCOST - perms(80))
d_leaf = LAYERS * (THCOST - perms(960))
d_path = LAYERS * (H * THCOST - H * perms(64))

ots_secrets = (V // 2) * THCOST
otp_key = ots_secrets + V * (3 * THCOST)
tree_node = 2**H * (otp_key + THCOST) + (2**H - 1) * THCOST
keygen_cost = 1 + (THCOST + tree_node)
open_cost = ots_secrets + V * (3 * THCOST)
ots_sign = THCOST + (2**32 * THCOST + open_cost)
tree_path = H * tree_node
sign_layer = ots_sign + tree_path
sign_cost = 1 + (sign_layer + (tree_node + sign_layer))

kg_calls = 1 + 205 * 2**H
kg_perms = 1 + 212 * 2**H

total = keygen_cost + 2**32 * sign_cost + verify_cost
total_restated = keygen_cost + 2**32 * sign_cost + perms_total

assert (ots_leaf, layer_root, verify_cost) == (1408, 1536, 3072)
assert (chain_steps, calls, perms_total) == (68, 172, 186)
assert perms_layer == 93 and 2 * (1 + 68 + 8 + 16) == 186
assert slack == 2886 == d_chain + d_digest + d_leaf + d_path
assert (d_chain, d_digest, d_leaf, d_path) == (2648, 14, 0, 224)
assert (keygen_cost, sign_cost) == (107479041, 72266288057)
assert (kg_calls, kg_perms) == (13434881, 13893633)
assert total < 2**128 and total_restated < 2**128
print(calls, perms_total, verify_cost, slack, keygen_cost, sign_cost,
      kg_calls, kg_perms, total, total_restated)
# 172 186 3072 2886 107479041 72266288057 13434881 13893633 310381343808237865985 310381343808237863099
```

## Limits

This is a written audit of pinned sources, not a machine-checked result. It reads the two schedules and recomputes their arithmetic; it does not rebuild leanVM or EthLib. The 186 figure for leanVM's verifier is argued from the schedule and from upstream's `Codeword.Valid` and `keccakHash_cost_le`, not reproved as a query bound; the improved constant 186 is therefore a proposed restatement of `verifyCost`, not a theorem. The exact 172/186 holds for accepting signatures; a non-codeword digest stops verification after that layer's single digest call, and the crude 3,072 remains a valid bound on every path including rejections. The note covers the verifier and key-generation costs only; signing's expected cost, the security proof's other constants, and the quantum statement are untouched. It does not claim the 3,072 bound is wrong, only that it is not tight and not the deployed cost.
