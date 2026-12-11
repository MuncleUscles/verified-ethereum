# leanPCS's dependency-frame reading procedure has no frame to read under EIP-8288 #12787

**Track:** verified-ethereum. **Kind:** research-note (counterexample / impossibility).
**Date:** 2026-12-09. **Author:** 0xAceBit.

## Pins (all read 2026-12-09)

- **LPCS:** `leanEthereum/leanPCS`, `eip-draft_leanPCS.md`, `main` HEAD
  `38432076ad4b8154f427f4e0eb851e8f799d8dc3` (2026-11-23). File sha256
  `021c9fe99c6777247dc8cd4c8f78f9178e67f363358a398da5ec76a0f8e90e3b`, 19,751 bytes.
- **M8288:** `ethereum/EIPs`, `EIPS/eip-8288.md`, master HEAD
  `7188434ff8a816c192663fb8b150ae344ad52fa3` (2026-12-05).
- **M8141:** `ethereum/EIPs`, `EIPS/eip-8141.md`, master HEAD
  `1f9cc15999082b64570502da504f914532d673de` (2026-12-09).
- **P12787:** `ethereum/EIPs` PR #12787, "Update EIP-8288: aggregate leanSPHINCS
  proof frames", open, head `aa1000b8ae8da85e5824e8b923b1ea8780bfba71`,
  branch `eip8288-claim-dependency-mapping`.
- **EL5734:** `ethereum/EthLib` PR #5734, "proof(execution): prove prefix and
  field rules of EIP-8141 proof frames", merged 2026-12-08. The implementation
  side has moved to proof frames even though M8288 still defines `DEP_VERIFY`.

## Claim

leanPCS's "Reading PCS claims" procedure (LPCS L88-96) is written against the
EIP-8288 master it pins, where a dependency verification frame has mode
`DEP_VERIFY_FRAME_MODE = 5` (M8288 L37). Under EIP-8288 #12787, the direction
the track README says the EIP is moving, that procedure cannot succeed on any
transaction: #12787 deletes `DEP_VERIFY` frames entirely (zero occurrences in
its 322 lines), defines `dependencies(tx)` only over EIP-8141 mode-3 `PROOF`
frames, and its `get_deps_hash` asserts every dependency is leanSPHINCS. A
PCS dependency has no carrier under #12787 at all — not a different frame, no
frame. A second, independent break holds even at master: the `PCS_SIG_SCHEME`
variant's check 3 invokes `SIGDATACOPY`/`SIGPARAM`, which occur zero times in
all three pinned texts.

## Prior art: why this is not covered

- **PR #70 / `eip8288-msghash-undefined.md`** — the EIP-8288 vs leanVM encoding
  audit. It covers `msghash`, candidate readings, and the `DEP_VERIFY` mode
  renumbering 4 to 5 (§6(5)). It never mentions leanPCS, `PCS_SCHEME`
  (`0x12`), or `PCS_SIG_SCHEME` (`0x13`).
- **`eip8504-account-forward-compat.md`** — EIP-8504 accounts under the
  EIP-8288 drafts. It covers leanSPHINCS accounts and the P12672/P12710/P12787
  carrier divergence. It does not touch leanPCS or its replacement dependency
  format.
- **`eip8141-leansphincs-carriers.md`** — native mode-3 `PROOF` vs mode-4
  carriers for leanSPHINCS. No leanPCS content.
- **PR #59 / PR #64** — gas-sponsor and gas-layer forward compatibility.
  Not the reading procedure.
- **PR #13, #379, #391, #403, #436** — formal leanPCS/leanVM results
  (dependency-frame binding, elision bridge, multilinear OOD consistency,
  MULFIELD Karatsuba). No research note about the leanPCS draft's format.
- Keyword searches over all verified-ethereum PRs return nothing for
  `PCS_SCHEME` (0 results) and nothing note-shaped for `DEP_VERIFY` or
  `SIGDATACOPY` (0 results). No file in `research/notes` mentions leanPCS.

## 1. The two procedures

**leanPCS (LPCS L68-83).** leanPCS replaces EIP-8288's dependency format:
a dependency is `scheme (1 byte) || payload`, with `PCS_SCHEME = 0x12`
(payload `keccak256(PCS_claim)`, 32 bytes) and `PCS_SIG_SCHEME = 0x13`
(L37-38, L68-73). A dependency verification frame is valid only with data
`scheme || payload_0 || ...`, or `PCS_SIG_SCHEME || s` (2 bytes), where `s`
indexes an `ARBITRARY` signature entry whose `signature` holds the payloads
(L79). `get_deps_hash(deps)` is `keccak256(concat(deps))`, "in place of
`DEPS_HASH`" (L81). "PCS dependencies travel only in mode 1 wrappers" (L83).

**Reading (LPCS L88-96).** A contract may rely on `PCS_claim` once it checks,
for payload `j` of frame `i`: (1) `FRAMEPARAM(i, 0x02)` (the mode) is
`DEP_VERIFY_FRAME_MODE`; (2) the first byte of `FRAMEDATALOAD(0, i)` is
`PCS_SCHEME`; (3) `FRAMEDATALOAD(1 + 32 * j, i)` is `keccak256(PCS_claim)`.
The `PCS_SIG_SCHEME` variant reads entry `s`'s signature bytes with
`SIGDATACOPY` (L96).

**#12787 (P12787 L28, L48-97).** The EIP "uses EIP-8141's proof frames:
`PROOF` mode, `PROOF_COMMIT_FLAG`, `resolve_claim`, `compute_sig_hash`,
`HASCLAIM` and the `LEANSPHINCS_VERIFIER` protocol verifier." A frame is
aggregatable only if `frame.mode == PROOF`, its target is
`LEANSPHINCS_VERIFIER`, its claim is 64 bytes, and its proof is 7,740 bytes.
`dependencies(tx)` collects exactly the aggregatable frames. "A future
protocol verifier, such as a polynomial commitment scheme (PCS) opening
verifier, can define its own dependency type through the same extension
point" (L95) — PCS dependencies are explicitly future work, not present.

## 2. Witness: a transaction that passes under master and dies under #12787

Let `h = keccak256(PCS_claim)` for a well-formed claim, and let `T` be a
frame transaction built to leanPCS's spec on top of M8288, with frame 0:
mode `DEP_VERIFY_FRAME_MODE` (5), target `None`, data `0x12 || h`
(33 bytes: 1-byte scheme + 32-byte payload).

Under M8288 + leanPCS, all three checks pass: `FRAMEPARAM(0, 0x02) == 5`
(M8288 L37, L130); `FRAMEDATALOAD(0, 0)[0] == 0x12`; `FRAMEDATALOAD(1, 0)
== h`. M8288 adds mode 5 to EIP-8141's accepted set (L58), and
`dependencies(tx)` reads `DEP_VERIFY` frames (L96-101).

Under #12787, `T` is invalid before any check runs. M8141's mode table
lists exactly 0 `DEFAULT`, 1 `VERIFY`, 2 `SENDER`, 3 `PROOF` (L113-120):
"These are the only valid `mode` values" (L120), enforced by `assert
frame.mode in (DEFAULT, VERIFY, SENDER, PROOF)` (L157). #12787 adds no mode
to that set; it only uses `PROOF`. A mode-5 frame therefore fails
validation, and `dependencies(tx)` never sees it.

## 3. Impossibility: no #12787 transaction satisfies the procedure

Check 1 requires a frame with mode 5. #12787 has no mode-5 frames, and its
`dependencies(tx)` (L80-97) reads only `PROOF` frames. So check 1 fails on
every transaction #12787 admits.

Re-expressing the declaration as a `PROOF` frame does not help. A `PROOF`
frame's data is `key || msg || proof`: a 64-byte claim, then the proof
(M8141 L198, L334). Checks 2-3 then demand `key[0] == 0x12` and
`key[1:32] || msg[0] == h`. If a key and message were chosen to satisfy
both, `dependencies(tx)` would still record a leanSPHINCS dependency
`(0x10, msg, key)` (P12787 L75), so the block proves a leanSPHINCS
signature on `(msg, key)` — not the PCS claim. The contract's inference
"`PCS_claim` holds" would be false: it misread a leanSPHINCS claim's bytes
as a PCS claim hash.

The commitment rejects PCS schemes too. #12787's `get_deps_hash` asserts
`all(scheme == LEANSPHINCS_SCHEME ...)` (L127) and hashes `msg + key`
pairs; leanPCS's `0x12 || payload` dependency is not a triple and fails
the assertion. #12787 states "Only the `LEANSPHINCS_VERIFIER` protocol
verifier maps to `LEANSPHINCS_SCHEME`" (L245).

## 4. The `PCS_SIG_SCHEME` variant is broken even at master

The variant's check 3 reads entry `s`'s signature bytes with `SIGDATACOPY`
(LPCS L96), and leanPCS attributes `SIGPARAM`/`SIGDATACOPY` to EIP-8141
(L44) and adds its own `SIGDATACOPY` rule (L86: it "halts exceptionally
unless the frame being executed is a `VERIFY` frame"). But `SIGDATACOPY`
and `SIGPARAM` occur zero times in M8141 (verified by full-text count), zero
times in M8288, and zero times in #12787. The procedure as written invokes
instructions no pinned text defines. This break does not depend on #12787
merging: it holds at master today. (The frame form's checks 1-3 are at least
mechanically expressible at master: M8141 defines `FRAMEPARAM` and
`FRAMEDATALOAD`.)

## 5. The mandated transport is gone under #12787

leanPCS requires "PCS dependencies travel only in mode 1 wrappers" (L83,
L117). M8288 defines wrapper modes 0 (direct) and 1 (recursive STARK)
(L284-313). #12787 defines no wrapper modes: "mode 0" and "mode 1" occur
nowhere in its text, and its mempool aggregation (L203-213, L259) is a
shared-proof object, not a mode-1 wrapper.

## 6. What a fix must do

leanPCS must either (a) pin M8288 and state explicitly that it does not
track #12787, or (b) define a `PROOF`-frame reading procedure through a PCS
verifier extension point, as #12787 L95 anticipates: a dependency type for
PCS claims, a `get_deps_hash` that admits it, and a replacement for the
`SIGDATACOPY` read, since no pinned text defines that instruction. Until
one of those lands, a contract written to LPCS L88-96 cannot read PCS claims
under the EIP-8288 direction the implementation side has already taken
(EL5734, merged 2026-12-08).

## Limitations

- Draft against draft: #12787 is open, not merged; M8288 still defines
  `DEP_VERIFY`. If #12787 is closed or amended to keep `DEP_VERIFY` frames,
  §§2-3 and §5 lapse (see below).
- Audit note, not a proof: no Lean theorem is claimed. Line numbers hold
  only at the stated pins; EIP-8288 is a moving Draft (the mode renumbering
  4 to 5 proves it).
- This note does not write the replacement reading procedure; it states what
  the replacement must satisfy (§6). It does not cover gas, mempool
  admission, or the `pcs_verify` version-1 verifier, which leanPCS itself
  leaves unspecified.

## What would falsify this note

- P12787 merged with `DEP_VERIFY` frames retained, or amended so
  `dependencies(tx)` reads them: §§2-3 and §5 fail.
- leanPCS updated with a `PROOF`-frame reading procedure and a PCS verifier
  extension point: §6 is answered and the headline lapses.
- `SIGDATACOPY`/`SIGPARAM` defined in EIP-8141 or EIP-8288 master with the
  semantics LPCS L86/L96 assume: §4 fails (the mode-5 break in §§2-3
  stands on its own).

## Reproduce

All counts and line numbers above were verified 2026-12-09 from the pinned
files: `grep -c DEP_VERIFY` is 0 on P12787; `grep -c SIGDATACOPY` and
`grep -c SIGPARAM` are 0 on M8141, M8288, and P12787; `grep -c "mode 0"`
and `grep -c "mode 1"` are 0 on P12787. Pins: LPCS `38432076`
(`gh api repos/leanEthereum/leanPCS/branches/main`), M8288 `7188434f`,
M8141 `1f9cc159` (`gh api repos/ethereum/EIPs/commits?path=...`), P12787
`aa1000b8` (`gh api repos/ethereum/EIPs/pulls/12787`), EL5734 merged
2026-12-08 (`gh api repos/ethereum/EthLib/pulls/5734`).
