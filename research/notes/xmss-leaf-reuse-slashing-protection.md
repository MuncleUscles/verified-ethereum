# XMSS leaf reuse vs slashing protection: the caller obligation is not discharged

Audit of `ethereum/EthLib` at `212d502f4cdecf59985e427a7c31e5a623be5416`, the pin named by this track. Question: if a validator signer migrated from BLS to leanXMSS while keeping EthLib's slashing-protection record as its only persistent signing state, would that record prevent signing two different messages at one XMSS leaf? Answer: no. The protection module is a faithful EIP-3076 model, but it carries no leaf state, checks the two duties separately, and explicitly permits repeat signings; the one-time-leaf obligation that `Xmss/Sign.lean` assigns to the caller is nowhere discharged. This is a conformance/composition gap, not a claimed vulnerability in either module alone: neither module claims the composition.

## The obligation

- `EthLib/Cryptography/Xmss/Types.lean:56-62`: a `LeafIndex` is a `UInt32` below `2^32`; "Each leaf index may sign only one message, ever."
- `EthLib/Cryptography/Xmss/Sign.lean:9-11`: signing is deterministic and "The key tracks no spent leaf index, so preventing reuse is the caller's job."
- `EthLib/Cryptography/Xmss/Sign.lean:94-102`: "Never sign two different messages at one leaf index with one secret key. Their two codewords would reveal every chain at the smaller of their two positions." The top key signing one bottom-tree root is the only sanctioned repetition.
- `EthLib/Cryptography/Xmss/Sign.lean:69-84`: `signWithTrials` takes `idx` from the caller; the returned key differs only in its bottom-tree cache (`fetchTreeWith`, lines 54-64), never in a spent-leaf record.

So some caller-side state must allocate each leaf at most once per distinct message, across restarts and client migration. The natural candidate in the same library is the slashing-protection record. It cannot do it, for four independent reasons.

## What the protection record holds

`EthLib/Consensus/SlashingProtection.lean` implements EIP-3076 (header, lines 11-50):

- Records are keyed by `pubkey : BLSPubkey` (lines 81-89), read as 48 bytes (lines 222-224). There is no XMSS public-key type and no leaf-index field anywhere in `SignedBlockRecord` (slot, optional signing root; lines 63-69), `SignedAttestationRecord` (source/target epochs, optional signing root; lines 71-79), or `InterchangeEntry` (lines 81-89).
- Block signing is checked only against block records: `checkBlockSigning` (lines 413-421) applies condition 1 (`conflictsWith`, lines 370-380: same slot, different root) and condition 2 (`checkBlockSlot`, lines 402-411: slot after the least recorded slot, or an exact repeat). Attestation records are not consulted.
- Vote signing is checked only against vote records: `checkAttestationSigning` (lines 444-457) applies condition 3 (`isSlashableWith`, lines 382-400: double vote or surround vote), condition 4 (source epoch at least the least recorded, lines 423-430) and condition 5 (target after the least recorded, or an exact repeat, lines 432-442). Block records are not consulted.
- Exact repeats are permitted by design: `isRepeatBlock` (lines 345-354) and `isRepeatAttestation` (lines 356-368) exempt a signing whose slot/epochs and root match a record, and the header states the root exists "so that the same message can be signed again" (line 30). For deterministic leanXMSS, re-signing the identical message at the same leaf reproduces the identical signature, so this exemption alone is safe; it becomes unsafe only combined with a leaf allocator that cannot distinguish duties (below).
- Recording appends one entry per signing (`recordBlock`/`recordAttestation`, lines 314-324) with no leaf component. Minimal import (`toMinimal`, lines 508-521; `importFile`, lines 533-541) collapses each key to its greatest slot and greatest source/target epochs with roots discarded, so repeats of imported messages are refused but the next slot/target is allowed (lines 510-516, 535-538).

Message identity in this audit is the signing root. That is the right granularity: `EthLib/Consensus/Signing.lean:33-49` domain-separates roots by message kind, fork version and chain, so a block root and an attestation root are different XMSS messages even before their contents differ.

## Exhaustive small-state search

I transcribed the five conditions, recording, and minimal import into a standalone Python model (no EthLib or pnp code executed) and ran breadth-first search over sign-block, sign-attestation, restart (record persists) and minimal-import actions. Domains: block slots 0-2 with two roots each, attestation source/target epochs in 0-2 with two roots each, depth at most 6, states canonicalised as record sets. Six transcription sanity checks pass (double block and double/surround vote refused; exact repeats allowed; minimal-import maxima as specified). Three leaf-allocator policies were tested, since the library specifies none:

| Allocator | Result |
|---|---|
| Counter reset on restart/import (leaf state not in the interchange record) | Counterexample at depth 3: sign block slot 0 root B0 at leaf 0, restart, sign block slot 1 root B1 at leaf 0. Every check passes: slot 1 exceeds the least recorded slot and conflicts with nothing. |
| Leaf derived from duty coordinates (leaf = slot for blocks, leaf = target epoch for votes) | Counterexample at depth 2, no restart: sign block slot 0 at leaf 0, then vote source 0 target 0 at leaf 0. The duties never check each other, and the domain-separated roots are different messages. |
| Persistent monotonic counter surviving restart/import | No reuse in 587,051 explored states to depth 6. This is also a proof, not just a search result: the counter increments on every signing and never resets, so distinct signings receive distinct leaves by construction. |

Two further named traces verify directly against the transcribed checks: minimal import discards roots, so repeating the imported block/vote is refused while the next slot (1) and next target (1) are allowed — with a reset counter both take leaf 0 again for a new message; and the cross-duty trace needs no restart at all, only an allocator whose leaf space is shared between duties without a cross-duty record.

The search bounds are small, but the counterexamples are depth 2-3 and use only the first slot/epoch, so they do not depend on the bounds: enlarging slots, epochs or depth cannot remove a trace that already exists. What the search does not show is that any deployed signer allocates leaves this way; it shows the protection record, as the sole persistent state, does not entail the leaf invariant.

## Conformance matrix

| Requirement (source) | Discharged by slashing protection? |
|---|---|
| One message per leaf, ever (`Xmss/Types.lean:61`) | No: no leaf field in any record type. |
| Caller prevents reuse (`Xmss/Sign.lean:11`) | No caller-side allocator exists in the module; key type is `BLSPubkey`. |
| No two different messages at one leaf (`Xmss/Sign.lean:96-98`) | Not entailed: depth-2/3 traces above pass all five conditions. |
| Same message may be re-signed (EIP-3076, line 30) | Yes, and safe for deterministic leanXMSS at the same leaf. |
| Double-block / double-vote / surround refusal (conditions 1, 3) | Yes, within each duty separately. |
| Migration keeps protection (minimal import) | For slashability yes; for leaves no: roots and any leaf history are discarded. |

## What a conforming composition needs

Any one of: (a) a persistent monotonic leaf counter stored with the same durability and migration path as the interchange record, incremented before signing; (b) a leaf field in each record plus a cross-duty check refusing a leaf already bound to a different root; or (c) a domain-separated leaf partition per duty with per-duty persistent counters. Option (a) is the smallest change and is exactly the policy the search proves safe. Until one exists, an EthLib-based PQ signer must not treat EIP-3076 slashing protection as discharging the leanXMSS caller obligation.

## Limitations

Static audit of the pinned sources plus a transcribed-model search; no Lean proof, no execution of EthLib, leanVM or pnp code, and no claim about any deployed client's allocator. The pinned slashing-protection proofs (`EthLib/Consensus/Proofs/SlashingProtection.lean`) characterise the five conditions and recording, and are consistent with this transcription; they do not state a leaf invariant. Adjacent track records (`leanxmss-conformance-audit`, `leanvm-xmss-index-dispatch`) cover scheme conformance and index dispatch, not signer-state composition.
