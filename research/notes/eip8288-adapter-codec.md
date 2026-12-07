# EIP-8288 ↔ leanVM adapter specification: fixed message semantics, an exact codec, and the digest-agreement condition

**Track:** verified-ethereum, Target 6 (README §6: `LeanVmGuest.lean` ↔ EIP-8288 `dependencies(block)`). **Date:** 2026-12-07.
**Pins.** EIP-8288 at `ethereum/EIPs` master: last commit touching `EIPS/eip-8288.md` is `7188434ff8a8` (2026-12-05); file unchanged at master HEAD `b7d5b746` (2026-12-06), verified by diff. leanVM at `leanEthereum/leanVM@d3228718` (track pin). EIP-8288 PRs #12657, #12710, #12787 all still open. `DEP_VERIFY_FRAME_MODE = 5` at this pin.

## What this note establishes

It supplies the item the PR #23 verdict explicitly invited — a corrected, revision-pinned adapter specification with explicit message semantics and a substantive new representation relation — by fixing the two parameters PR #237 left open and deriving the consequences by execution:

- **R1 — Adapter specification with fixed message semantics.** The adapter adopts reading (a) `M(m) = keccak256(m)` as canonical, with reading (d) `M(m) = m` (identity on hash-valued messages) as the specified variant; `H = Keccak-256` throughout. Domain `D`, inputs, and failure set are stated exactly (§1).
- **R2 — An exact codec, with a proved asymmetry.** `decode` (claims → deps) is total on `D`; `encode` (deps → claims) exists only under reading (d). Under reading (a) the adapter is necessarily claim-list-input (§2). Round-trip verified by execution on 200 random vectors.
- **R3 — The exact digest-agreement condition, executed.** For reading (d), agreement holds iff the sort order equals the involution defining the messages, with constructed agreeing 2-claim and 3-claim vectors and exact digests (V3, V5). For reading (a), 2-claim agreement holds iff some 32-byte `v` satisfies `keccak256(v) = v` (V6). Disagreeing vectors with exact digests (V4). No universal (in)equality claim is made: every digest statement carries the fixed-`H` collision qualification.

## Prior art (what is built on, what is new)

- **PR #237 (credited 300)** — msghash is undefined; candidate readings by computability class; W2 counterexample; W3 zero-substitution; restricted-domain contract L1–L6. This note *uses* its readings and contract and *closes* its open items "fixing M" and the adapter itself. W1/W2 are reused only as validation anchors.
- **PR #233 (credited 400, formal)** — Lean model of the block dependency proof; scheme-byte soundness. The scheme byte is out of scope here (fixed `0x10`); nothing about it is re-derived.
- **PR #66 (credited)** — EIP-8288/PR #12787 → leanVM soundness bridge, sorting, discards, stripping. Sorting/dedup facts are cited from it and PR #46.
- **PR #46 (credited)** — `deduplicate_and_sort` invariants and zero-hash substitution, cited in one line.
- **PR #117 (credited)** — `claim_list_digest` hashes each claim as pubkey then message; **PR #132 (credited)** — who enforces documented sorting, duplicates and order. Both cited as the leanVM-side definitions used.
- **PR #70 (rejected 0)** — the adapter note this corrects (via PR #237). Its universal digest-inequality claim is disproved (PR #237 W2) and absent here; its collision-completeness framing is abandoned.
- **PR #23 (rejected 0)** — the field-by-field encoding matrix. Its categorical claims are the errors this note is built to avoid; none of them appears below. Its pins and line citations are reused, re-verified at the current pin.

## 1. The adapter specification (revision-pinned)

**Definitions (pinned).** A leanVM claim is `(pk, m)` with `pk` 32 bytes (`PK.seed (16) ‖ PK.root (16)`, little-endian halves) and `m` 32 bytes. `claimBytes = pk ‖ m`; `claimListPreimage(S) = concat` in list order; `claimListDigest(S) = keccak256(preimage)`. An EIP-8288 dependency is `(scheme, data_hash, verification_key_hash)`; `dependencies(tx)` substitutes `compute_sig_hash(tx)` for any zero `data_hash`, then `deduplicate_and_sort` (lexicographic sort, adjacent dedup); `get_deps_hash(deps) = DEPS_HASH(concat([dh ‖ vk]))`, defined only for `LEANSPHINCS_SCHEME` lists. `DEPS_HASH` is `TBD` (EIP L83–85); Security Considerations (L1076–1077) states BLAKE2s in current tooling, BLAKE3 the leading replacement. Reference implementation: TBD (L1059–1062).

**Fixed parameters (this specification's choice, not an EIP claim).** `M` is fixed to reading (a) `M(m) = keccak256(m)` as canonical: the only claim-only reading mapping arbitrary 32-byte messages to 32-byte `data_hash` values, matching the name "message hash" and the tooling's Keccak-256 everywhere. Reading (d) `M(m) = m` is the variant, valid only on hash-valued messages (PR #237's restriction, kept). `H` is fixed to Keccak-256. `DEPS_HASH` is *not* fixed here — if it lands as BLAKE2s, every `get_deps_hash` value below changes accordingly (PR #237's B2S column shows the sensitivity); the codec and the agreement *conditions* do not depend on `H`, only the digest *values* do.

**Restricted domain `D`.** LEANSPHINCS claims only (`scheme = 0x10`); `M(m) ≠ 0` (else the message is routed explicitly through the per-transaction `compute_sig_hash` path, with the W3 per-tx collision acknowledged); `pk` exactly 32 bytes. **Inputs.** Under reading (a) the adapter takes the claim list alone (M is claim-computable); under readings (b)/(c) it would take the claim list *plus* the signature list — those readings are excluded here, not silently adopted. **Failure set.** `decode` is undefined outside `D`; `encode` is undefined under reading (a) altogether (§2). No statement below depends on an unspecified `M` or `H`.

## 2. The codec (the new representation relation)

`decode : Claims → Deps`, `decode((pk, m)) = (0x10, M(m), pk)`, followed by `deduplicate_and_sort`. `encode : Deps → Claims` is defined only under reading (d), `encode((0x10, dh, vk)) = (vk, dh)`, i.e. `m = dh`.

- **Round-trip, reading (d).** On the restricted domain, `decode ∘ encode = id` on deduplicated sorted dependency tables, and `encode ∘ decode = id` on claim lists already deduplicated and sorted by `(m, pk)` — verified by execution on 200 seeded random vectors (all pass) and on a sorted-distinct 4-claim list (exact). In general `encode ∘ decode` loses exactly multiplicity and order, and nothing else (sorting/dedup cited to PR #46; who enforces sorting cited to PR #132).
- **Asymmetry, reading (a).** `encode` does not exist: recovering `m` from `dh = keccak256(m)` requires inverting Keccak-256. Hence the adapter under its canonical reading is necessarily claim-list-input. This is a statement about the map: `decode` is a function `Claims → Deps`; there is no function `Deps → Claims` in the adapter's data. It is the representation-level form of PR #237's computability classes.
- **Injectivity, stated with the hypothesis explicit.** Under reading (d), `decode` is injective exactly (equal triples force equal `pk` and equal `m`; `pkBytes = seed ‖ root` is injective). Under reading (a), `decode` is injective *assuming* Keccak-256 is injective on the 32-byte messages in `D` — i.e. up to a Keccak-256 collision, stated as an explicit hypothesis, not excluded. PR #237 L1 (raw-triple injectivity iff `M` injective) is used, not re-proved.

## 3. Digest agreement, executed

Method: pure-Python Keccak-256 from the Keccak spec, validated against the EIP's empty-string constant `c5d24601…85a470` (L296) and PR #237's anchors W0/W1/W2 (reproduced exactly). All digests below are Keccak-256 unless stated. Toy claims reuse PR #237's: `pk1 = 0x00..0x1f`, `msg1 = 0x42×32`; `pk2 = 0xaa×32`, `msg2 = 0x07×32`. For fixed `H`, digest equality is preimage equality up to an `H`-collision — that qualification applies to every agreement claim in this section.

| Vector | Claims / deps | leanVM digest | EIP digest (`H` = Keccak-256) | Result |
|---|---|---|---|---|
| V1 (anchor, PR #237 W1) | `[c1]` | `6bdefa3f…6660` | `01b1e65c…b8e819` | DISAGREE (reproduced) |
| V2 (anchor, PR #237 W2) | 1 claim, `pk = m = 0x42×32`, M = identity | `fd3f3792…213c9e` | `fd3f3792…213c9e` | AGREE (reproduced) |
| **V3 (new)** | 2 claims, M = identity: `(0x11×32, 0x22×32)`, `(0x22×32, 0x11×32)` | `f379cc59…60263e` | `f379cc59…60263e` | **AGREE** |
| **V5 (new)** | 3 claims, M = identity: `(0x11×32, 0x22×32)`, `(0x22×32, 0x11×32)`, `(0x33×32, 0x33×32)` | `0b9beff2…a9665` | `0b9beff2…a9665` | **AGREE** |
| **V4 (new)** | `[c1, c2]`, M = keccak256 | `d28147b4…7cd8bb` | `d5e85e22…415af2e` | DISAGREE (preimages differ) |

- **V3/V5 — the general construction (new).** Put `m_i = pk_{τ(i)}` for an involution `τ`. The leanVM preimage `concat(pk_i ‖ m_i)` equals the EIP preimage `concat(m_{σ(i)} ‖ pk_{σ(i)})` (`σ` = sort order) iff `σ = τ`, given distinct `pk` values. V3 is `τ = swap(1,2)` with `pk1 < pk2` (sort yields `[2,1]`); V5 is `τ = swap(1,2)` fixing claim 3, with `pk1 < pk2 < pk3` (sort yields `[2,1,3]`). The side condition — the `pk` ordering must make the sort come out as `τ` — is part of the statement, verified for `n = 2, 3`, not assumed for general `n`.
- **V6 — reading (a), 2-claim condition (new).** Both sort orders enumerated. `σ = id` requires `pk1 = keccak256(m1)` and `m1 = pk1`, i.e. `keccak256(pk1) = pk1`. `σ = swap` requires `pk1 = keccak256(m2)` and `m2 = pk1`, i.e. again `keccak256(pk1) = pk1`. So 2-claim agreement under reading (a) holds iff some 32-byte `v` satisfies `keccak256(v) = v` — or the two distinct preimages collide under Keccak-256 (qualified, not excluded). No agreeing 2-claim vector is constructed, because constructing one requires exhibiting such a `v`.
- **V7 — zero-substitution, by reading (new observation).** Under reading (d), `M(0^32) = 0^32`, so a zero message is *not* in `D` and must take the tx-hash path. Under reading (a), `keccak256(0^32) = 290decd9…ef3e563 ≠ 0`, so a zero message *is* in `D`. The zero-exclusion bites only under (d); the choice of reading changes the domain, not just the digest.

## 4. What this note does not claim

- No universal digest (in)equality: V1/V4 are instances, V2/V3/V5 are instances, V6 is a conditional equivalence with the collision qualification. The PR #70/PR #23 error — treating field reversal or different hash functions as proving digests can never agree — does not appear.
- No claim that `DEPS_HASH` is Keccak-256, or that fixing it would repair anything: it is TBD, and the B2S sensitivity is stated in §1.
- No claim that a BitVec-256 message representation establishes an unhashed message: message semantics are fixed by specification choice in §1, following PR #237's computability analysis, not derived from the representation.
- No comparison of dependency union-and-discard semantics with sumcheck batching, and no claim about incompatible aggregation semantics: aggregation internals are out of scope (PR #233 models the block proof; this note is the representation relation only).
- No claim about `statementDigest`, the DA digest, or deferred words: out of reach by construction (PR #237 §6), as is the leanXMSS channel.

## 5. Limitations

- Audit note with executed vectors, not a formal proof: §2–§3 are written arguments plus computation, not machine-checked theorems. A Lean formalization of the codec (round-trip under (d)) is the natural formal follow-up.
- `M` is fixed by this specification's choice, not by the EIP: if EIP-8288 later defines `msghash` as reading (b) or (c), the canonical adapter becomes signature-list-input and §3's reading-(a) results do not apply; the reading-(d) results and the codec asymmetry statement are unaffected.
- `DEPS_HASH` is TBD; all digest *values* assume `H = Keccak-256` as fixed in §1.
- The leanVM side is the pinned Lean formalization at `d3228718`; the Rust guest and the Python guest were not re-audited.
- Line citations hold only at the stated pins; EIP-8288 is a moving Draft (the mode renumbering from 4 to 5 proves it).
