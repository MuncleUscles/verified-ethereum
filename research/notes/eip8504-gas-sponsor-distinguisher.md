# What a gas sponsor pays per leanSPHINCS dependency under EIP-8504 #12672 vs EIP-8288 #12710/#12787

Track: `verified-ethereum`, open Target 1. Non-formal. This note
compares what one leanSPHINCS dependency costs the transaction's payer —
and what a sponsor must reserve in the public mempool — across the three
competing designs: a second, independent distinguishing edge case
between EIP-8504 draft #12672 and EIP-8288 draft #12710, in the
dimension credited note pr-28 left unmodelled (gas, mempool admission,
`APPROVE_PAYMENT` sponsors). Marginal `max_gas` per dependency: 501,504
/ 35,048 / 499,456 (~14.3x); ordering flips past 17 repeats; on-chain
caps 33 / 478 / 33 vs mempool 16; under #12787 alone, proof verification
counts against `MAX_VERIFY_GAS`, so 8+ proof frames are publicly
inadmissible.

Pinned texts (`ethereum/EIPs`, 2026-12-05): **M8141** `eip-8141.md`
master `2531ce09`; **R8141** same file at PR #12714 head `75fa26cc`
(adds `PROOF` frames, `LEANSPHINCS_VERIFIER`, `HASCLAIM`); **P12672**
`eip-8504.md` at #12672 head `96da3c17`; **P12710** `eip-8288.md` at
#12710 head `81146412`; **P12787** `eip-8288.md` at #12787 head
`87000095`. Reproduce with `python3 gas-computation.py`.

## 1. The three gas models

**P12672** declares a mode-4 proof frame holding 96-byte triples
(L67–69): 3,000 per declaration (L48, L96) and 495,360 per distinct
dependency, added to *both* intrinsic gas and the calldata floor (L453)
— 7,740 × 4 × 16, every witness byte at the floor rate (L460).
**P12710** declares signature-list entries (L51–53) at `signature_gas` =
33,000 per entry, intrinsic gas (L360), with no per-distinct charge —
the recursive STARK is verified off-chain (L360–369). **P12787** uses
`PROOF` frames (64-byte claim + 7,740-byte proof, L48, L64–66) at
≥13,300 `limits.execution` each (L37, L66), the proof bytes charged as
calldata (L229). Duplicates are legal under all three (P12672 L148,
L446; P12710 L371; P12787 L229), each charging repeats: 3,000 per extra
triple under #12672, a full 33,000 entry under #12710, a full frame
under #12787. Only #12787 counts the dependency against `MAX_VERIFY_GAS`
(100,000): #12672 and #12710 exempt it (L318; L283), while R8141 states
proof frames "always belong to the validation prefix, and their
verification counts against `MAX_VERIFY_GAS`" (L942, L1026).

## 2. Canonical sponsored transaction

Account `A`, key `pk_A = 0x11…11` (32 bytes, all nonzero), one
dependency on `(0x10, 0^32, pk_A)`, the zero placeholder for
`compute_sig_hash(T)`. `T` is sponsored with the canonical-paymaster
prefix `[dependency, only_verify, pay, user_op]` under #12672/#12787 and
`[only_verify, pay, user_op]` with one dependency entry in `signatures`
under #12710; the sponsor is the `pay` frame's target, calling
`APPROVE(APPROVE_PAYMENT)` (M8141 L757, L1024). Marginal `max_gas` of
the dependency alone (shared frame costs excluded). Calldata:
`tokens_in` = zero + 4 × nonzero bytes; `calldata_cost` = 4 ×
`tokens_in`; floor = 16 tokens/byte; `max_gas = max(standard, floor + Σ
state)` (M8141 L490–562, L54–55).

| | standard | calldata floor | `max_gas` |
|---|---|---|---|
| **#12672**, 1 distinct dep, declared once | 499,140 | 501,504 | **501,504** |
| **#12710**, 1 entry | 33,512 | 35,048 | **35,048** |
| **#12787**, 1 proof frame | 137,780 | 499,456 | **499,456** |

Detail. #12672: 96-byte triple, 63 zero + 33 nonzero bytes: `tokens_in`
= 195, `calldata_cost` = 780; + 3,000 execution + 495,360 witness =
499,140; floor 6,144 + 495,360 = 501,504. #12710: 33,000 + signer
calldata (4 × 128) = 33,512; floor 33,000 + 16 × 128 = 35,048. #12787:
7,804-byte frame data costs 4 × (160 + 30,960) = 124,480 standard (only
the proof's length is committed, R8141 L570) + 13,300 execution =
137,780; floor 16 × 4 × 7,804 = 499,456. The floor decides `max_gas` in
all three cases: #12672 and #12787 charge witness *bytes* (7,740 at 64
gas/byte) while #12710 charges a flat per-entry fee off-chain — hence
the frame designs land within 2,048 gas of each other while #12710 sits
14.31x / 14.25x below them.

## 3. What the sponsor must reserve

EIP-8141's paymaster accounting is per-payer and reservation-based: a
node "must reject a paymaster transaction if
`available_paymaster_balance` is less than the transaction's `max_fee`"
and "on admission, the node increments
`reserved_pending_cost(paymaster)` by the transaction's `max_fee`"
(M8141 L1118–1128); a transaction is invalid unless `max_fee ≥ max_gas *
base_fee_per_gas` (M8141 L573–575). The sponsor therefore reserves
`max_gas × base_fee` per pending sponsored transaction; the dependency's
share is the marginal `max_gas` of §2. At `base_fee` = 10 gwei:

| | marginal `max_fee` | pending 1-dep txs per 1 ETH |
|---|---|---|
| #12672 | 0.00501504 ETH | 199 |
| #12710 | 0.00035048 ETH | 2,853 |
| #12787 | 0.00499456 ETH | 200 |

A canonical-paymaster sponsor can therefore carry ~14.3x as many pending
leanSPHINCS-sponsored transactions under #12710 as under either frame
design, for the same balance. For a non-canonical paymaster the count is
capped at 1 pending transaction (M8141 L935) under every design — but
that one's `max_fee` still differs by the same 14.3x.

## 4. Duplicate declarations flip the ordering

Declare the *same* dependency `k` times (legal under all three: P12672
L148, P12710 L371, P12787 L229). Marginal `max_gas`:

| `k` | #12672 | #12710 | #12787 |
|---|---|---|---|
| 17 | 599,808 | 595,816 | 8,490,752 |
| 18 | 605,952 | 630,864 | 8,990,208 |

#12672 costs `495,360 + 6,144·k` (one witness charge plus 6,144 of floor
per declaration) while #12710 costs `35,048·k`, equal at `k* ≈ 17.14`.
With ≤17 declarations #12710 is cheaper; with ≥18 #12672 is cheaper,
because a repeat costs only its 96 bytes of calldata floor (6,144) under
#12672 but a full 35,048 entry under #12710. The crossover is structural
(it exists for any positive witness gas), though its position moves with
the provisional values.

## 5. On-chain validity vs public-mempool admission

Distinct dependencies per transaction, gas only (`TX_MAX_GAS_LIMIT` =
16,777,216, M8141 L197–201). On-chain caps: **#12672: 33** (floor 33,
standard 33 — the EIP states the same number, L462); **#12710: 478**
(floor 478, standard 500; no on-chain count cap, L277–281); **#12787:
33** (floor 33, standard 121; `MAX_FRAMES` = 64 does not bind). Mempool
admission is 16 under all three (`MAX_SIGS_PER_TX`; #12672 L51, L307;
#12710 L44; #12787 L42, L219), cut to 7 under #12787 by §6. A sponsored
transaction with 17–33 distinct dependencies is valid on-chain but
publicly inadmissible under #12672 and #12787, while under #12710 the
gap runs 17–478: the signature-list design leaves a ~30x wider band of
transactions that can only reach a builder privately.

## 6. `MAX_VERIFY_GAS`: the cap #12787 alone trips over

Under #12787, proof frames precede all other frames (L241) and therefore
always belong to the validation prefix. R8141 defines `MAX_VERIFY_GAS`
as the gas "a node should expend simulating the validation prefix,
including its proof frames" (L932), and states "their verification
counts against `MAX_VERIFY_GAS` like the execution of any other frame in
it" (L942); rule 6 sums `limits.execution` across the prefix, "including
its `proof` frames", against 100,000 (L1026), and direct evaluation
"MUST apply the same limits as simulation" (L1046). Each aggregatable
proof frame requires `limits.execution ≥ 13,300` (P12787 L66). Hence,
with `V` the rest of the prefix's declared execution, a #12787
transaction with `k` proof frames is publicly admissible only if
`13,300·k + V ≤ 100,000`, i.e. `k ≤ ⌊(100,000 − V) / 13,300⌋`:

| `k` | proof-frame gas | remaining |
|---|---|---|
| 7 | 93,100 | 6,900 |
| 8 | 106,400 | −6,400 — **excluded unconditionally** |

Eight or more proof frames exceed `MAX_VERIFY_GAS` on proof-frame gas
alone. Seven leaves 6,900 gas for the entire rest of the prefix, so the
practical cap for a sponsored transaction is 6, and with the canonical
illustration of §3 (`V` = 50,000) it is 3 — far below #12787's own
`MAX_SIGS_PER_TX` = 16 (L219). The two caps are inconsistent for 8–16
dependencies. Neither competing design has this problem: #12672 and
#12710 both exempt the dependency (L318; L283). A sponsored transaction
with 8–16 leanSPHINCS dependencies is publicly admissible under #12672
and #12710 and publicly inadmissible under #12787 — a second, admission-level distinguishing edge case.

## 7. Reproduction

All numbers in §§2–6 come from `gas-computation.py` (pinned constants;
canonical inputs `pk_A = 0x11…11`, zero placeholder, 7,740-byte proof).
Expected output: one distinct dependency, marginal `max_gas` #12672
501,504; #12710 35,048; #12787 499,456. Crossover `k* ≈ 17.14`. On-chain
caps 33 / 478 / 33. No client or implementation was run: the gas rules
live only in the draft texts, and the pinned EthLib (`212d502f`) /
leanVM (`d3228718`) checkouts cover the cryptography, not frame
execution. Every figure is a reading of the specifications, not a
measurement.

## 8. Relation to Goal 1, and what is original

Target 1 asks for a proof of unmodified-account forward compatibility
between EIP-8504 #12672 and EIP-8288, *or* a concrete edge case
distinguishing #12672 from #12710. The credited note pr-28 exhibited the
edge case at the **read interface** (lost liveness, not unsafe
approval); open PR #46 machine-checks that closure in Lean. Both carve
out this note's territory: pr-28 "does not model gas, mempool admission
or `APPROVE_PAYMENT` sponsors", and #46 "does not link … gas accounting,
or `APPROVE_PAYMENT` sponsor rules". This note fills exactly that
carved-out territory, and nothing else. **New here:** the three-way gas
model (§1); the canonical sponsored transaction (§§2–3); the duplicate-declaration crossover at `k* ≈ 17.14` (§4); the on-chain vs mempool gap
widths 33 / 478 / 33 vs 16 (§5); the `MAX_VERIFY_GAS` inconsistency
inside #12787 (§6). **Not new here:** the read-interface matrix, the
zero-placeholder analysis, the explicit-message replay finding, and the
formal-closure statement — all pr-28's (and #46's in Lean).

## 9. Limitations

- All gas values are provisional in their drafts (P12672: "Values marked provisional are placeholders", L53; P12710 leaves `AGGREGATED_VK` and `DEPS_HASH` as `TBD`, L41–42). The numbers will move when the values are set; the structural claims (per-byte vs flat charging; the crossover's existence; the `MAX_VERIFY_GAS` asymmetry, which needs only a positive verifier cost) will not.
- `MAX_VERIFY_GAS` is a public-mempool rule, not a consensus rule: a #12787 transaction with 8+ proof frames is valid on-chain (up to the 33-frame gas cap) and inadmissible to the *public* mempool, though it can still reach a builder privately; same for the 17–33 / 17–478 bands in §5.
- Drafts are moving: line numbers hold only at the pinned heads. R8141 (#12714) is an open PR, not merged EIP-8141; if it changes, the #12787 conclusion must be re-checked.
- This note proves no theorem, runs no client, and models no STARK prover cost: P12710's 30,000 "share of the recursive STARK" is an expected cost the draft does not derive from any prover benchmark, and this note takes it at face value.

## Sources

- M8141: `EIPS/eip-8141.md` at master `2531ce09`.
- R8141: `EIPS/eip-8141.md` at PR #12714 head `75fa26cc`.
- P12672: `EIPS/eip-8504.md` at PR #12672 head `96da3c17`.
- P12710: `EIPS/eip-8288.md` at PR #12710 head `81146412`.
- P12787: `EIPS/eip-8288.md` at PR #12787 head `87000095`.
- verified-ethereum ledger: pr-28 (credited 300); open PR #46 (formal Lean Target 1); open PRs #47, #23 (EIP-8288 vs leanVM encoding audits), #13 (EIP-8288–leanVM bridge).
- Reproduction: `gas-computation.py` (run with `python3 gas-computation.py`). 