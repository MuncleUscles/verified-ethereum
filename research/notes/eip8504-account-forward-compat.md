# EIP-8504 accounts under the EIP-8288 drafts: where forward compatibility holds and where it breaks

Track: `verified-ethereum`, open Target 1 (EIP-8141 + EIP-8504 to EIP-8288 forward compatibility). This note is non-formal. It compares the account-visible interface of the dependency `(LEANSPHINCS_SCHEME, data_hash, pk)` across the pinned texts listed below, and shows by a concrete account and transaction which designs an unmodified EIP-8504 account survives.

Pinned texts (`ethereum/EIPs`, fetched 2026-12-04):

- **M8141**: `EIPS/eip-8141.md` at master `2531ce09`.
- **M8288**: `EIPS/eip-8288.md` at master `2531ce09`.
- **P12672**: `EIPS/eip-8504.md` at PR #12672 head `96da3c17`.
- **P12657**: `EIPS/eip-8288.md` at PR #12657 head `c881544a`.
- **P12710**: `EIPS/eip-8288.md` at PR #12710 head `81146412`.
- **P12787**: `EIPS/eip-8288.md` at PR #12787 head `87000095`.

## 1. Interface matrix

| Item | P12672 (EIP-8504) | M8288 and P12657 | P12710 | P12787 |
|---|---|---|---|---|
| Carrier | frame, `PROOF_FRAME_MODE = 4` (L45) | frame, `DEP_VERIFY_FRAME_MODE = 4` (M L37; P12657 L37) | entry in the EIP-8141 `signatures` list, scheme `0x10` (L51-53); no frame mode | EIP-8141 `PROOF` frame with target `LEANSPHINCS_VERIFIER` (L28, L57-67) |
| Bytes an account reads | 96-byte triples `0^31 ‖ 0x10 ‖ data_hash ‖ pk` (L67-69) | same layout (M L60-64) | fields via `SIGPARAM` 0x01 / 0x00 / 0x02 (L114-116) | claim `key ‖ msg`, 64 bytes, then the proof (L51-55, L72) |
| Read instruction | `FRAMEPARAM(0x02, i)`, `FRAMEDATACOPY` (L156-158) | same (M L124-132) | `SIGPARAM`; `SIGDATACOPY` halts (L118) | `PROOFPARAM` (L229, L241) |
| Own-signature placeholder | 32 zero bytes, kept in the data and substituted only in `dependencies(tx)` (L144) | same (M L120) | empty `msg`, read back as zero (L59, L116) | zero `msg`, resolved later (L73-74, L91) |
| `dependencies(tx)` | L120-125 | identical up to naming (M L96-100) | L81-84, over the signature entries | L80-86, over the aggregatable frames |
| Position | any frame; validation may read later frames (L162) | any frame | outside the frames | "proof frames precede all other frames" (L241) |

M8141 defines only modes 0, 1 and 2 (L109-115) and has no `PROOF` mode, `PROOFPARAM`, `LEANSPHINCS_VERIFIER` or `resolve_claim`: `grep -c` returns 0 for each. P12787 therefore builds on EIP-8141 text that is not at master. I did not find which revision of EIP-8141 defines those terms.

## 2. A concrete unmodified account

Account `A` follows the approval rule that P12672 gives as typical (L160). In its `VERIFY` frame it approves if and only if some frame `i` has `FRAMEPARAM(0x02, i) == 4` and that frame's data contains the 96-byte chunk `0^31 ‖ 0x10 ‖ 0^32 ‖ pk_A`.

The transaction `T`, built under each design for the same signature over `compute_sig_hash(T)`, is:

- **P12672 / M8288 / P12657:** frame 0 has mode 4, target `None`, and data equal to that chunk; frame 1 is `A`'s `VERIFY` frame. `A` finds the chunk and approves. The three texts define the same frame bytes and the same `dependencies(tx)`, so the motivation's promise that aggregation changes neither the declaration nor how accounts read it (P12672 L22, L28) holds for this pair. One caveat: P12672 and M8288 both claim mode value 4 independently. If both activate, their constraints must be merged into one definition.
- **P12710:** `T` carries the entry `[0x10, pk_A, (empty), (empty)]` in `signatures`. P12710 adds no frame mode (no `DEP_VERIFY` text remains), and M8141 rejects any mode outside its set (L115, static check L173). Therefore no frame of `T` has mode 4, `A` never finds its chunk, and `A` cannot approve any transaction. Conversely, an account written for P12710 (L120) finds no `0x10` signature entry under P12672 and cannot approve either.
- **P12787:** the declaration is a `PROOF` frame whose data starts with `pk_A ‖ 0^32`, followed by the proof bytes, and accounts are told to use `PROOFPARAM`. The 96-byte layout that `A` scans for does not occur. Even if `PROOF` were assigned the value 4, offsets 0-31 hold the key rather than the scheme word. `A` cannot approve.

In all three failing cases the effect is lost liveness, not unsafe approval. `A` approves nothing, so it authorizes no transaction it should not. An account whose only key is leanSPHINCS, and which has no upgrade path, is frozen unless the final design keeps P12672's frame layout or the account can be redeployed. This is the "edge case distinguishing #12672 from #12710" that Target 1 asks for. It sits at the read interface, before any question about the proof system.

## 3. Explicit messages are replayable by design

All four designs treat a nonzero message as signed as encoded and shared across transactions: P12672 L146, M8288 L96-98, P12710 L82, P12787 L73-75. A dependency is satisfied by any valid signature on `(msg, pk)`: P12672 `satisfies` at L198-202, and a block witness or aggregate in the others. Suppose an account approves on `(0x10, m, pk)` for some `m != 0`. Then every transaction that copies that triple is approved, and a single published signature on `m` satisfies all of them. Only the zero or empty placeholder binds the dependency to the transaction, because it resolves to `compute_sig_hash(T)`, which covers the frame data (M8141 L253-258 elides only signature entries).

None of the texts states this as a requirement. P12672 says accounts "typically" approve on the zero triple (L160), and P12710 gives it "for example" (L120). A sentence such as "an account that authorizes a transaction from a dependency MUST require a zero (or empty) `data_hash`" would close the gap. The same rule is the natural precondition for any formal forward-compatibility theorem: soundness can only be stated for accounts that check the placeholder.

## 4. What a formal closure should state

1. **Equivalence (provable).** Between P12672 and M8288, `dependencies(tx)` and the byte view seen through `FRAMEDATACOPY` coincide for every transaction. Hence any account predicate over frame bytes approves the same transactions, and the transaction's dependency set is the same object that the block witness (P12672) or the aggregate (M8288) must cover. Only the block-level proof object changes.
2. **Non-equivalence (counterexample).** Against P12710 and P12787, account `A` and transaction `T` above witness that no translation preserving `A`'s code exists, because the account-visible bytes differ.
3. **Precondition.** Restrict to accounts that require the zero or empty placeholder (section 3). Otherwise "identical authorization soundness" is false in every design.

## 5. Limitations

This note reads drafts, which are moving. Its line numbers hold only at the pinned heads. It does not model gas, mempool admission or `APPROVE_PAYMENT` sponsors, and it proves no theorem. Values such as 3,000 gas per dependency (P12672 L48) and 13,300 per proof call (P12787 L44) are draft and provisional. It does not cover the leanVM public-input encoding (open PR #23) or the frame-byte to leanVM claim binding (open PR #13).
