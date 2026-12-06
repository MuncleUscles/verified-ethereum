# EIP-8504 vs EIP-8288 #12710: an unmodified gas sponsor cannot see dependencies — and #12710's read path is undefined in EIP-8141

Track `verified-ethereum`, Target 1 (README on main, Goal 1). Non-formal note.
It fills the gap `pr-28` left open in its Limitations ("does not model gas,
mempool admission or `APPROVE_PAYMENT` sponsors"): this note models the
**sponsor** (`APPROVE_PAYMENT` payer). Gas formulas follow `pr-64`, which
priced the same drafts but for one payer with no sponsor policy.

## Pins (`ethereum/EIPs`, fetched 2026-12-07)

- **M8141**: `EIPS/eip-8141.md` at master `2531ce09`.
- **P12672**: `EIPS/eip-8504.md` at PR #12672 head `96da3c17`.
- **M8288**: `EIPS/eip-8288.md` at master `2531ce09`.
- **P12710**: `EIPS/eip-8288.md` at PR #12710 head `81146412`.

## 1. Finding 1: the sponsor's inference breaks — fail-open, not fail-closed

A sponsor `S` is the payer: its `VERIFY` pay frame calls
`APPROVE(APPROVE_PAYMENT)` (M8141 L751-803). M8141 L1661 states the rule
this finding turns on: "`FRAMEPARAM`, `FRAMEDATALOAD`, and `FRAMEDATACOPY`
allow validation code to inspect other frames, including later `SENDER`
frames and their `value`s. Paymasters and other `VERIFY` frames can observe
user operation parameters before approval and may condition their behavior
on that information." A sponsor's approval is therefore a decision procedure
over what its code can **see**.

Consider a sponsor whose policy is stated over the dependency set — the two
minimal forms are **P-none** ("sponsor only dependency-free transactions")
and **P-allow** ("every dependency key must be in my allowlist"). Written
for P12672, `S` enforces the policy by scanning frames: `FRAMEPARAM(0x02,i)`
gives the mode of frame `i`, `FRAMEPARAM(0x04,i)` its data length, and
`FRAMEDATACOPY` its bytes (P12672 L156-158). P12672 L162 adds that
"validation code can read a proof frame's data even when that frame appears
later in the transaction", so the scan is complete whatever the layout.

**Witness `W`** (same logical transaction in both designs; sender `A` is a
registered leanSPHINCS user, `pk_A` allowlisted; `pk_X` is the sender's
second key, NOT allowlisted; dependency `(0x10, bytes(32), pk_X)`):

- P12672: frames `[F0 PROOF (triple (0x10, 0^32, pk_X)), F1 VERIFY sender,
  F2 VERIFY pay (S), F3 SENDER ERC-20 send to S]`, following M8141 Example 3
  (L1487-1494). `S` scans the frames, finds `pk_X`, refuses under both
  policies. `S` pays nothing.
- P12710: frames `[F1 VERIFY, F2 pay, F3 send]`; the dependency is the
  signature-list entry `[0x10, pk_X, (empty), (empty)]` (P12710 L51-53).
  The same sponsor code scans the frames, finds **no** mode-4 frame, and
  approves under both policies. The dependency is then proven by the block's
  recursive STARK and `S` pays.

The core is one inference. Under P12672, `dependencies(tx)` is derived
**only** from proof frames (P12672 L120-125), so "no mode-4 frames" soundly
implies "no dependencies". Under P12710, `dependencies(tx)` is derived from
signature entries (P12710 L81-84), so the same observation implies nothing.
`pr-28` showed the analogous break for a *sender* account, where the effect
is lost liveness (the account approves nothing). For the *payer* the effect
is fail-open: the sponsor pays for a transaction its policy forbids.

**Quantified.** With `pr-64`'s formulas (EIP-8141 L37-55, L499-562) applied
to `W`'s shape (VERIFY 30,000 + pay 30,000 + send 100,000 execution), the
witness costs `max_gas` 173,997 without the dependency and 207,509 with it
under P12710 — a marginal **33,512** gas per unapproved dependency (30,000
`signature_gas` + entry bytes; intrinsic binds). That marginal equals
`pr-64`'s reference marginal exactly. At `MAX_SIGS_PER_TX = 16`, one
sponsored transaction can carry up to **536,192** gas of dependency charges
the sponsor's policy excludes. (The sponsor's total exposure stays bounded
by the signed `max_fee`; the finding is that its *policy* is unenforceable,
not that its balance is unbounded.)

## 2. Finding 2: #12710's read path does not exist in EIP-8141 master

P12710 L108-110: "the transaction's dependencies are made available through
the existing EIP-8141 `SIGPARAM` instruction. Contracts can iterate over the
`signatures` list, whose length is `TXPARAM(0x0B)`, and read each dependency
entry with `SIGPARAM`."

Neither half holds at M8141:

- (a) **No `SIGPARAM`.** `grep -c SIGPARAM` over M8141 returns 0, as does
  `SIGDATACOPY`. The only claim instruction is `HASCLAIM` (`0xb4`, M8141
  L904-906), which tests one whole claim `(verifier, key, msg)` and cannot
  enumerate entries. M8288 (master) uses `FRAMEPARAM`/`FRAMEDATACOPY` for
  the same read (M8288 L124-132); only P12710 invokes `SIGPARAM`.
- (b) **`TXPARAM(0x0B)` is taken.** M8141's `TXPARAM` table (L826-839)
  defines `0x0B` as `TXPARAM_STATE_GAS_LEFT` — the state gas left in the
  currently executing frame. A contract following P12710's loop (`for i in
  range(TXPARAM(0x0B))`) iterates an unrelated number: e.g. a pay frame
  with 900,000 state gas left and 1 real entry loops 900,000 times, calling
  an undefined opcode. Slots `0x05`/`0x06` are unassigned and could carry
  the count instead.

So even a sponsor *updated* to follow P12710's instructions cannot scan
dependencies: the enumeration instruction is undefined and the length
operand reads the wrong value. The fix is to define `SIGPARAM` (and
`SIGDATACOPY`) plus a free `TXPARAM` slot in EIP-8141 or EIP-8288 — and to
note that until then, no sponsor can enforce a dependency policy under
P12710 at all, updated or not.

## 3. Observation: the positional hazard cuts the other way

M8141's Example 3 sponsor checks "that the next frame is an ERC-20 send of
the right size to the sponsor" (L1494). P12672 lets a proof frame sit "at
any position" (L320). Put the proof frame between the pay frame and the send
frame and the sponsor's next-frame check fails — the sponsor refuses a
transaction it would otherwise sponsor. Under P12710 there are no proof
frames, so this hazard does not exist. This is a layout constraint on
sponsored transactions under P12672 (fail-closed), not a vulnerability, and
it is a point in P12710's favour. Senders must place proof frames before
the pay frame or after the send frame.

## 4. What should change

1. **Sponsors:** do not infer "no dependencies" from "no proof frames"
   under P12710. Read the signature list (`SIGPARAM`, once defined) and
   refuse when it cannot be read.
2. **Spec:** define `SIGPARAM`/`SIGDATACOPY` and assign the signature-count
   `TXPARAM` to a free slot (`0x05`/`0x06`), not `0x0B`; or state that
   P12710 requires an EIP-8141 revision that defines them.
3. **Spec:** state the inference rule explicitly — "an account that
   authorizes a transaction from a dependency MUST require a zero (or empty)
   `data_hash`" (`pr-28` sec. 3) — and extend it to payers: a sponsor that
   conditions payment on the dependency set MUST read the set from the
   design's actual carrier.

## 5. Reproduction

`python3 sponsor_visibility.py` (Python 3, stdlib only; no network, no
secrets) prints `PASS`. It models `W` under both designs, runs sponsor `S`
under both policies, prices the marginal `max_gas` with `pr-64`'s formulas,
checks `SIGPARAM`/`TXPARAM(0x0B)` against the M8141 tables, and runs the
shifted-layout case of section 3. Expected output: refuse under P12672 and
approve under P12710 for both policies; marginal 33,512; `SIGPARAM`
undefined; `TXPARAM(0x0B)` is state gas left; shifted layout refused.

## 6. Limitations and strongest counter-arguments

- **Policy scope.** The fail-open needs a sponsor whose policy is stated
  over the dependency set. A sponsor whose only policy is a `max_cost` cap
  is unaffected: the cap reads signed fee fields, which are
  carrier-independent, and `compute_sig_hash` covers the declarations in
  both designs (P12672 L468; P12710 L72).
- **Updated sponsors are fine (once Finding 2 is fixed).** A sponsor that
  reads `SIGPARAM` enforces its policy under P12710. The claim is strictly
  about *unmodified* sponsors and the currently undefined read path.
- **Drafts move.** Line numbers hold only at the pins. If P12710 (or a
  newer M8141) defines `SIGPARAM` and a free count slot, Finding 2 lapses
  and Finding 1's fix becomes available; the inference break itself remains
  until sponsors are updated.
- **No client was run, no theorem is proved.** This is a source audit with
  a model checker, like `pr-28`/`pr-64`. Gas constants are provisional.
