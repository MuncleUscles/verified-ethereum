# EIP-8504 to EIP-8288 at the gas layer: a 15.1x per-dependency charge gap and incomparable valid-transaction sets

Track `verified-ethereum`, Target 1 (README on main `d3671c3f`, L21-24). This is a non-formal note. It follows up `pr-28`, which compared how accounts *read* a dependency across the drafts and left gas, `APPROVE_PAYMENT` payers and fee budgets out of scope (`pr-28` section 5). Here every draft's dependency charge is plugged into EIP-8141's exact intrinsic, calldata-floor and cap formulas, and a single script recomputes every number.

## Pins (`ethereum/EIPs`)

- **E8141**: `EIPS/eip-8141.md` at master `2531ce09`. L37-55 constants, L150 frame count, L196-201 cap, L499-562 intrinsic and floor, L573-581 fee budget.
- **P12672**: `EIPS/eip-8504.md` at PR #12672 head `96da3c17`.
- **M8288**: `EIPS/eip-8288.md` at master `2531ce09`. Its last gas change is `5e9a0a9a` (2026-11-26).
- **P12657**: PR #12657 head `c881544a`.
- **P12710**: PR #12710 head `81146412`.
- EIP-7825 and EIP-7934 at master `2531ce09`.

P12787 is excluded. Its proof-frame charges depend on EIP-8141 `PROOF` text that is not at master (`pr-28` section 1).

## 1. What each draft charges the payer

E8141 makes the payer (the account that called `APPROVE(APPROVE_PAYMENT)`) pay `max_cost`, derived from `max_gas` (L573-581). `max_gas` is the larger of two quantities: `intrinsic + sum(limits.execution)` and the calldata floor (L562). A transaction is valid only if both quantities are at most `TX_MAX_GAS_LIMIT = 2^24` (L196-201).

| Draft | Per declaration | Per distinct dependency | Floor includes the term? |
|---|---|---|---|
| P12672 | 3,000 frame execution (L96, L446) | `LEANSPHINCS_WITNESS_GAS` 495,360 (L450-456) | yes (L450) |
| M8288 | 3,000 frame (L81) + 30,000 `dependency_proof_gas` (L433-436) | none | yes (L436) |
| P12657 | 3,000 frame (L82) + 30,000 `recursive_stark_gas` (L386-389) | none | **no** (intrinsic only, L389) |
| P12710 | `signature_gas` 3,000 + 30,000 (L357-367) | none | yes (via `signature_verification_cost`, E8141 L559) |

Each declaration also pays for its bytes. A 96-byte triple with a zero `data_hash` and a nonzero key costs 780 gas standard or 6,144 gas at the floor. A P12710 entry carries a 32-byte `signer`, which costs 512 standard or 2,048 at the floor.

## 2. Result A: the per-dependency charge differs 15.1x

The reference transaction has dependency frames and one `self_verify` frame with `limits.execution = 30,000`. The marginal `max_gas` of each kind of declaration is:

| Marginal `max_gas` | P12672 | M8288 | P12657 | P12710 |
|---|---|---|---|---|
| one more distinct dependency | 499,140 | 33,780 | 33,780 | 33,512 |
| one more repeat of an existing one | 3,780 | 33,780 | 33,780 | 33,512 |

The dependency terms alone are 498,360 per distinct dependency under P12672 and 33,000 under M8288, a ratio of 15.1. At the public-mempool cap of 16 distinct dependencies (P12672 L51, L300; M8288 L46), a payer underwrites 7,973,760 gas of dependency charges under P12672 but 528,000 under M8288.

P12672's motivation states that aggregation can replace witnesses "without changing transactions or accounts" (L16). That holds for encoding and for the account read path (`pr-28`). It does not hold for what the payer is charged.

## 3. Result B: the valid-transaction sets are incomparable

Under the cap, the largest valid transactions are:

| Largest valid transaction | P12672 | M8288 | P12657 | P12710 |
|---|---|---|---|---|
| distinct dependencies, each declared once | **33** | 463 | 495 | 478 |
| declarations of one dependency | 2,647 | **463** | 495 | 478 |

Two transactions show that neither draft's valid set contains the other's:

- **`T_A`**: 34 distinct dependencies, each declared once. It is valid under M8288 (`max_gas` 1,241,846). It is invalid under P12672, because 34 x 495,360 = 16,842,240 already exceeds 2^24.
- **`T_B`**: one dependency declared 464 times, in two frames of at most 256 triples. It is valid under P12672 (`max_gas` 3,359,601). Under M8288 its calldata floor is 12,000 + 3 x 475 + 16 x 464 x 384 + 30,000 x 464 = **16,784,241**, which exceeds 2^24 by 7,025, so `T_B` is invalid.

`T_B` has a single distinct dependency, so it also passes P12672's public-mempool rules: one dependency is within `MAX_SIGS_PER_TX` (L300), proof frames are skipped in prefix matching (L317), and their limits are excluded from `MAX_VERIFY_GAS` (L318). A `T_B` admitted to the mempool just before an EIP-8504 to M8288 transition becomes invalid with no change to its bytes. Both witnesses survive any `VERIFY` limit from 0 to 1,000,000.

The fee budget moves too. A transaction stays valid only if `max_fee >= max_gas * base_fee` (E8141 L581). With `u` distinct dependencies and `d` declarations, `max_gas` under M8288 exceeds `max_gas` under P12672 exactly from `d = 17` when `u = 1`, from `d = 34` when `u = 2`, and from `d = 265` when `u = 16`, that is once `d/u >= 16.56..17`. Below that ratio, a `max_fee` signed under P12672 over-covers the transaction under M8288. Above it, a tightly budgeted transaction becomes underfunded.

## 4. Result C: the master floor fix matters in a measurable range

P12657 charged `recursive_stark_gas` in intrinsic gas only. When the floor binds, the 30,000 per declaration is absorbed by the floor and costs nothing extra: a single-dependency transaction with 400 declarations has `max_gas` 13,555,425 under P12657 and 14,471,025 under M8288. The cap therefore admits 495 declarations under P12657 but only 463 under M8288. Master's `5e9a0a9a` ("add recursive_stark_gas to the calldata floor") closes exactly this gap. Any formal model of EIP-8288 gas must pin a revision at or after `5e9a0a9a`.

## 5. EIP-8504's own numbers check out

- `LEANSPHINCS_WITNESS_GAS = 7740 x 4 x 16 = 495,360` (L460).
- "At most 33 distinct dependencies" (L462) is tight: the reference transaction admits exactly 33.
- `8,388,608 // 7,740 = 1,083` (L432), from EIP-7934's 10 MiB limit minus its 2 MiB margin.
- `keccak256(0xc0) = 0x1dcc4de8...` (L354).
- The gas bound on witnesses (L431) gives 121 at a 60M gas limit. The 1,083 size bound becomes the binding one only above 536,474,880 gas.

## Self-check

- I recomputed `T_A` and `T_B` by hand from E8141 L535-559. `T_B` under P12672 has intrinsic 870,705, execution 1,422,000 and floor 3,359,601. `T_A` under M8288 has intrinsic 1,059,470 plus execution 132,000, and floor 1,241,846.
- At `u = 1`, the fee crossover from `d = 16` to `d = 17` was checked by hand. The floor binds in both drafts there: 591,254 < 606,614 at `d = 16`, and 627,398 > 612,758 at `d = 17`.
- Each charge in section 1 was re-read at its pinned line.

## Limitations and strongest counter-argument

- **Counter-argument: `T_B` is pathological.** No sensible account declares the same dependency 464 times, and drafts may harmonize their constants before activation. I agree it is an edge case. It is the minimal witness that the two valid sets differ. The robust findings are the 15.1x per-dependency gap and the `d/u` crossover. The crossover applies to any transaction that repeats a shared or explicit-message dependency.
- All gas constants are provisional, and line numbers hold only at the pins.
- The model fixes one transaction shape: one `VERIFY` frame, no other signatures, value or blobs, and keys with no zero bytes. Other shapes shift the thresholds by their own constant terms.
- No client was run, and no theorem is proved.

## Reproduction

Run `python3 -I ve_gas.py` (Python 3, with `pycryptodome` for Keccak). It prints every table value above and ends with `PASS`.

```python
# Gas of one EIP-8141 frame transaction carrying leanSPHINCS dependencies under four drafts.
from math import ceil
from Crypto.Hash import keccak
CAP, BASE, PERFRAME, FLOOR, STD = 2**24, 12000, 475, 16, 4      # 8141 L37-55, EIP-7825
V = 30000                       # reference VERIFY frame limits.execution
SIG, W = 7740, 7740 * 4 * 16    # P12672 L49-50, L460
def tok(z, nz): return z + 4 * nz
def gas(draft, u, d, V=V):
    """u distinct deps, d >= u declarations (each distinct dep declared once, the rest repeat dep 0)."""
    triple_std = STD * tok(63, 33)                                 # 31+32 zero bytes, 0x10 + 32-byte key
    if draft == 'P12710':                                          # signature-list entries, no dep frames
        nf, std_data, floor_tok = 1, d * STD * tok(0, 32), d * 4 * 32
        sigver, extra_std, extra_floor, exec_ = d * 33000, 0, 0, V
    else:
        nf = ceil(d / 256) + 1                                     # MAX_DEPENDENCIES_PER_FRAME = 256
        assert nf <= 64                                            # MAX_FRAMES (8141 L42)
        std_data, floor_tok, sigver, exec_ = d * triple_std, d * 4 * 96, 0, V + 3000 * d
        if draft == 'P12672': extra_std = extra_floor = W * u      # L450-456
        elif draft == 'M8288': extra_std = extra_floor = 30000 * d # L433-436
        elif draft == 'P12657': extra_std, extra_floor = 30000 * d, 0   # L386-389: intrinsic only
    intrinsic = BASE + nf * PERFRAME + std_data + sigver + extra_std
    floor = BASE + nf * PERFRAME + sigver + FLOOR * floor_tok + extra_floor
    return dict(cap_ok=max(intrinsic + exec_, floor) <= CAP, max_gas=max(intrinsic + exec_, floor))
D = ['P12672', 'M8288', 'P12657', 'P12710']
print('marginal distinct:', {k: gas(k, 2, 2)['max_gas'] - gas(k, 1, 1)['max_gas'] for k in D})
print('marginal repeat:', {k: gas(k, 1, 3)['max_gas'] - gas(k, 1, 2)['max_gas'] for k in D})
umax = {k: max(u for u in range(1, 600) if gas(k, u, u)['cap_ok']) for k in D}
dmax = {k: max(d for d in range(1, 9000) if gas(k, 1, d)['cap_ok']) for k in D}
print('max distinct:', umax, 'max declarations of one dep:', dmax)
TA, TB = (umax['P12672'] + 1,) * 2, (1, dmax['M8288'] + 1)
for v in (0, 100_000, 1_000_000, V):
    assert not gas('P12672', *TA, V=v)['cap_ok'] and gas('M8288', *TA, V=v)['cap_ok']
    assert gas('P12672', *TB, V=v)['cap_ok'] and not gas('M8288', *TB, V=v)['cap_ok']
print('T_A', TA, gas('M8288', *TA)['max_gas'], 'T_B', TB, gas('P12672', *TB)['max_gas'])
for u in (1, 2, 16):
    first = min(d for d in range(u, 5000) if gas('M8288', u, d)['max_gas'] > gas('P12672', u, d)['max_gas'])
    print('u=%d crossover d=%d d/u=%.2f' % (u, first, first / u))
print('ratio', round((W + 3000) / 33000, 2), 'cap-16 terms', 16 * (W + 3000), 16 * 33000)
print('d=400:', gas('P12657', 1, 400)['max_gas'], gas('M8288', 1, 400)['max_gas'])
assert W == 495360 and 8388608 // SIG == 1083 and umax['P12672'] == 33
assert keccak.new(digest_bits=256, data=b'\xc0').hexdigest().startswith('1dcc4de8dec75d7a')
print('60M ->', 60_000_000 // W, 'witnesses; size bound binds above', 1083 * W)
print('PASS')
```
