# Re-audit: EIP-8504 account forward compatibility at EIP-8141 master (2026-12-13)

Track: `verified-ethereum`. Diagnostic research note (tightness/counterexample).
Date: 2026-12-13. Proves no theorem, claims no new bound: it re-runs
one credited verdict at current heads and shows it has expired.

Pins (fetched 2026-12-13): **M8141** at ethereum/EIPs master `3af21509`
(file `2a8d5a46`, 2026-12-11) — modes L118-123, static check L160, PROOF
frames L199-221, `frame_data` halt L808-815, verifiers L252-281, sig-hash
L304-312, tx-hash L322-328, `HASCLAIM` L898-900, claim key L1248.
**M8288** at master and at `2531ce09` (merged note's pin). **P12672**
`96da3c17`, **P12710** `81146412`, **P12787** `a5743469`. **lean-sphincs**
README (main); spec at `e03316df` (M8141 L281). **Policy v7** hash
`70093dfc…` (LeanVM `b813e679`, EthLib `7e6e4b91`); EthLib `Sphincs/`
unchanged `212d502f` → `7e6e4b91`, leanVM `formal/` unchanged `d3228718`
→ `b813e679`.

## The claim

The merged note `eip8504-account-forward-compat` (PR #28) concluded, at
pin `2531ce09`, that an unmodified EIP-8504 account survives the move to
EIP-8288: its §2 "holds" case has frame 0 in mode 4 carrying the 96-byte
triple `0^31 ‖ 0x10 ‖ 0^32 ‖ pk_A`, frame 1 the account's `VERIFY` frame,
and "the three texts define the same frame bytes" for P12672, M8288 and
P12657. At current heads that verdict has expired in three independent,
checkable ways:

1. **The two designs no longer agree on the mode value.** P12672 still
   says `PROOF_FRAME_MODE = 4` (L45); EIP-8288 master now says
   `DEP_VERIFY_FRAME_MODE = 5` (L37) — it was 4 at `2531ce09`. Master
   accepts only modes 0–3 (L118-123: "These are the only valid `mode`
   values"; static check L160). So 4 and 5 are both outside the set,
   and 4 ≠ 5: the P12672 ≡ M8288 frame-byte equivalence is false, and
   the two extensions cannot both activate as written.
2. **The dependency read interface moved.** A frame-scanning account
   cannot read a PROOF frame's data at all: `frame_data` halts when the
   current frame or the target frame is a PROOF frame (L808-815), and
   "No frame can read the `data` of a proof frame: only its verifier
   receives the proof" (L221). An unmodified account must migrate to
   `HASCLAIM(0x81a3, keccak256(pk), msg)` — 36-byte `pk`, 32-byte `msg`
   extended by four zero bytes, zero `msg` resolving to
   `compute_sig_hash(tx)`.
3. **The 0x81a3 verifier follows a different scheme.** M8141 L252 and
   L271-281 fix the proof as `pk (36 bytes) || signature (5646 bytes)`
   and cite `ethereum/lean-sphincs` (FORS `k=16,a=10`, hypertree
   `18+5+5`, WOTS+C `v=36,w=16,T=340`, 143-bit SUF-CMA) — not the EthLib
   leanSPHINCS the track's results assume (FORS `k=24`, hypertree
   `8+8+10`, signature 7,740 bytes, pk/msg 32 bytes, 515 permutations).
   The carriers note's native length 7,804 is now 5,746; P12787 is
   stale in four places (§4); the milestone
   `ve-eip8141-leansphincs-execute-proof-frame`'s "515-Permutation
   Exactness" figure belongs to the old scheme.

## 1. Entry point and scope

The witness is the merged note's own account `A` and transaction `T`,
re-run at current heads — minimal valid input (one account, one
transaction, two frames, one dependency), evaluated at two top-level
protocol entries: the EIP-8141 frame-transaction static validation
(L160) and the account's `VERIFY`-frame approval predicate (P12672
L160, "typical" rule). That is the Dec 12 policy's "supported
top-level protocol entry" anchoring for a counterexample.

Diagnostic finding, the contribution type Policy v7 accepts for notes,
in territory (2): "EIP-8288 / EIP-8504 proof-frame aggregation and
signature-hash witness-elision bridges connecting aggregate STARK proofs
to transaction dependency lists". Not an `APPROVE`-opcode or
frame-validity-rules audit, not a standalone protocol-verifier
(0x81a1–0x81a3) execution audit — §4 uses the verifier table only as it
bears on the dependency interface — not EIP-8298 (out of scope), and
not QROM / Theorem 7.22 (closed).

## 2. Finding 1: the renumber breaks P12672 ≡ M8288

Master modes are exactly `{0, 1, 2, 3}`; the static check rejects
anything else. P12672's frame is mode 4; EIP-8288 master's is mode 5.
The merged note's caveat — "both claim mode value 4 independently. If
both activate, their constraints must be merged into one definition" —
no longer holds: they claim *different* values, so no single merged
definition exists as written. Re-running account `A` (scan for
`FRAMEPARAM(0x02,i) == 4` and the 96-byte triple) at current heads:

- P12672 tx (frame 0 mode 4, frame 1 `VERIFY`): `A` finds the triple
  and approves — the merged note's "holds" case, reproduced.
- EIP-8288-master tx (frame 0 mode 5, frame 1 `VERIFY`): `A` finds no
  mode-4 frame and cannot approve.
- Native tx (frame 0 `PROOF` mode 3, frame 1 `VERIFY`): `A` finds no
  mode-4 frame and cannot approve; and if `A` copies frame data
  without mode-gating first, its `VERIFY` frame halts (`frame_data`
  L808-815) and the transaction is invalid.

The failure is lost liveness in all cases: `A` approves nothing it
should not. An account whose only key is leanSPHINCS, with no upgrade
path, is frozen unless it migrates (§3).

## 3. Finding 2: the read interface moved — the HASCLAIM adapter

The merged note's account reads dependencies through
`FRAMEPARAM(0x02,i)` + `FRAMEDATACOPY`. At current master that path is
closed for proof frames: `frame_data` halts on them, and only the
verifier receives the proof (L221). `FRAMEPARAM` still reads a proof
frame's *length*, never its data. The migration is exact:

| Item | Old (mode 4) | New (native PROOF, master) |
|---|---|---|
| Carrier | frame mode 4, 96-byte triples | frame mode 3, `data = key ‖ msg ‖ proof` |
| Key | `pk` itself (32 bytes, EthLib) | `keccak256(pk)`, `pk` 36 bytes (L1248, L274) |
| Msg | 32 zero bytes = placeholder | 32 bytes; zero = `compute_sig_hash(tx)` (L209); verifier adds four zero bytes (L281) |
| Proof | witness beside the tx | `pk (36) ‖ signature (5646)` = 5,682 bytes; frame data 5,746 bytes total |
| Test | `FRAMEPARAM` + `FRAMEDATACOPY` scan | `HASCLAIM(0x81a3, keccak256(pk), msg)` (L898-900) |

The verifier checks `len(input) == 5746` and `key == keccak256(pk)`
(L271-274), so the adapter is forced: an account storing the 32-byte
pk (as the carriers note's Example-4 predicate does) never matches a
claim. The zero-`msg` substitution survives (L209); the sig-hash still
elides proofs, committing only to claim + proof length (L304-312);
the witness hash binds `keccak256(proof)` per proof frame (L322-328).

## 4. Finding 3: the scheme changed — numbers and stale dependents

Divergence table (lean-sphincs README vs `sphincs-cost-ledger.md`,
EthLib pin `7e6e4b91`):

| Item | `ethereum/lean-sphincs` (0x81a3 now) | EthLib (track's results) |
|---|---|---|
| FORS | `k=16, a=10` | `k=24, a=10` |
| Hypertree | `18+5+5` (= 28) | `8+8+10` (= 26) |
| Signature | 5,646 bytes | 7,740 bytes |
| Public key / message | 36 / 36 bytes | 32 / 32 bytes |
| Security claim | 143-bit SUF-CMA | 515 permutations (491 calls, 879 budget) |

- **Native length recomputed.** Native leanSPHINCS frame data is now
  `32 + 32 + 36 + 5646 = 5746` bytes (not the carriers note's 7,804).
  `5746 mod 96 = 82`, so no native leanSPHINCS frame data is a valid
  mode-4 declaration — the disjointness conclusion survives, with new
  numbers.
- **P12787 is stale in four places** (head `a5743469`, 2026-12-10):
  (a) `LEANSPHINCS_PROOF_BYTES = 7740` (L36) vs master 5,646 — its
  aggregatable-frame condition rejects every current-master proof;
  (b) "key is the 32-byte leanSPHINCS public key, not a hash of it"
  (L91) vs master `key = keccak256(pk)` — its dependency encoding
  carries the wrong key form;
  (c) "EIP-8141 initializes protocol verifiers as warm in each proof
  frame" (L44) vs master pure context ("a contract verifier is thus
  always charged as cold") — its 13,300 gas figure rests on the warm
  premise; master charges 21,200 (L252);
  (d) it "uses EIP-8141's proof frames: `PROOF` mode,
  `PROOF_COMMIT_FLAG`, ..." (L28), but that flag occurs 0 times at
  master — removed by commit `6eb8de50` (2026-12-07).
- **The milestone's 515 is the old scheme's number.** Milestone
  `ve-eip8141-leansphincs-execute-proof-frame` (2,200 pts) is titled
  "…515-Permutation Exactness". The 515 is the EthLib scheme's exact
  count (`VERIFY_PERMUTATIONS = 515 = 491 + 3 + 21`; budget 879).
  The verifier at current master follows a different scheme, so a
  formal execution proof of that milestone must state which scheme it
  proves — or re-derive the count for `ethereum/lean-sphincs`. This
  note questions the figure's referent, not the milestone's validity.

## 5. What this is not (prior art, concrete differences)

- **Merged `eip8504-account-forward-compat` (PR #28).** The verdict
  re-audited; pinned `2531ce09`, before the Dec 9–11 redesign and the
  4→5 renumber. This note re-runs its account `A` + tx `T` at current
  heads; not its §3 (explicit-message replay) or §4.
- **Merged `eip8141-leansphincs-carriers` (Dec 6, pin `7188434f`).**
  PROOF mode 3 vs mode 4 disjoint by length (7,804 vs 96k). This note
  recomputes the length fact (5,746), adds the renumber, the
  key-encoding change + HASCLAIM adapter, P12787's staleness points,
  and the milestone-515 question. No claim overlaps.
- **Open PR #241 (note, sponsor visibility).** A gas sponsor fails
  open under P12710; `SIGPARAM` undefined. Different object (payer
  policy vs account forward-compat); no sponsor or gas modelled here.
- **Open PR #64 (note, gas-layer forward compat).** Gas and payer
  charges. Not account compat, not scheme drift.
- **Open PR #218 (formal, elision invariance).** Lean theorems on
  sig-hash elision, claim prefix, coverage; models `PROOF_COMMIT_FLAG`
  (removed at master Dec 7). Diagnostic note here; elision is only
  background for the adapter (§3).
- **Open PR #266 (formal, signature table).** EIP-8141 signature
  *object* rules; explicitly out of scope: per-scheme verifier costs,
  `compute_sig_hash`, `SIGPARAM`. This note is about the verifier
  table and the scheme change.
- **Open PR #965 (formal, 7740-byte serialization bijection).**
  Proves the canonical 7,740-byte EthLib signature serialization.
  Untouched here.
- **Merged `sphincs-cost-ledger`.** Source of the 491/515/879 figures
  for the EthLib scheme; this note shows that scheme is no longer the
  verifier's.
- **Merged `eip8288-msghash-undefined`.** EIP-8288's `msghash`
  undefined — a different object.

## 6. Scope and limitations

Written audit, not a Lean formalization; predicates modelled in Python
(`verification.py`); the universal claims are the arithmetic above,
not kernel checks. Drafts move: line numbers hold only at the pinned
heads. No gas, mempool, or `APPROVE_PAYMENT` modelling (see #241/#64).

EIP-8298 is out of scope per Policy v7 and not analyzed (its milestone
listing contradicts the objective; noted, not resolved). The Dec 12
policy wording ("supported top-level protocol/verifier/public API
entry") is new and untested for spec-only notes; this note anchors its
witness at the frame-validation static check and the `VERIFY`-frame
account predicate, both top-level protocol entries on minimal input.
If validators read "supported entry point" as Lean-public-API-only, a
spec-only note could be judged out of scope — stated as residual risk.

## 7. Reproducibility

`verification.py` (stdlib only; pure-Python Keccak-256 validated
against the empty and "abc" test vectors): 44 checks, all passing. It
recomputes the mode sets, the renumber, both native lengths and their
mod-96 residues, the `keccak256(pk)` key, the account-`A` predicate on
all three transactions, the `HASCLAIM` adapter, P12787's staleness
points, the scheme table, and the 515 accounting — from the pins above.
