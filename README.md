# Verified Ethereum: `leanVM@1dc254984ed1` & `Kraken` Formal Bug-Hunting and Soundness (`verified-ethereum`)

> **Breaks in Ethereum Foundation bounty targets go to the Foundation first. This takes precedence over every rule below.**
> The Foundation's bug bounty covers [`ethereum/lean-xmss-specs`](https://github.com/ethereum/lean-xmss-specs), [`ethereum/eth-xmss-vrf`](https://github.com/ethereum/eth-xmss-vrf) and the EIP-8483 registration contracts in [`ethereum/sys-asm`](https://github.com/ethereum/sys-asm), at 5× until 7 January 2027 23:59 UTC. Rules: https://ethereum.org/bug-bounty/
> - **Found a break in one of these?** Do not open a pull request, issue or comment here. Report it through the Foundation's form first: a public pull request makes it ineligible for their bounty. You can submit the formal result here afterwards.
> - **Proofs about these targets are welcome as usual.**

> **RED-LINE RULE — NEVER OPEN ISSUES, PRs, OR COMMENTS DIRECTLY ON `leanEthereum/leanVM`:**
> Submit all public bug theorems, counterexamples, and conformance proofs **ONLY** as PRs to **`MuncleUscles/verified-ethereum` (`research` branch)**. **NEVER** open GitHub issues, pull requests, or comments directly on `leanEthereum/leanVM` (or any upstream repo) for an ETHPQ claim. No upstream report or link is required for credit — ETHPQ maintainers review submissions, deduplicate root defects, and coordinate upstream reports in batches. For sensitive findings, use the affected project's private security channel and do not open a public PR or issue anywhere.

> **Wave 2 (`leanVM@1dc254984ed1` + `Kraken@6930e39c`) Formal-Only Policy (`allowResearchNotes: false`, `noSelfDefsInStatement: true`, `baselineOnlyStatement: true`):**
> - **Pinned Wave 2 stack:** `leanEthereum/leanVM@1dc254984ed1ec6e8256bced8fe210871df777e2` (`1dc254984ed1`, 160-bit + one-prover: `Spec.*`, `Security.*`, `Bridge.*`, `Common.*`, `Fast.*`, `Elf.*`, `RustcIngest.*`), `kevaundray/kraken@6930e39c710ac5e5307612e985f97520858023ab` (`Kraken.*`), `Mathlib@fc4f59e577fe`, `VCVio@de1c84d6`, `QuantumFoundations@5ecbeec2`, `PolyFun@7f64d8b2`, `CompPoly@afb9b136`. Pinned Docker image: `ghcr.io/muncleuscles/open-math-verified-ethereum-v7@sha256:8a3ef58bbdd89eb43b1ec551c8828f8d1d3a709bc376877ee95ecc275a1b7b0c`.
> - **`#1 Priority` (high credit):** Repo-wide bug-hunting across `Spec.*`, `Security.*`, `Bridge.*`, `Common.*`, `Fast.*`, `Elf.*`, `RustcIngest.*`, and `Kraken.*` — kernel-checked structural, cross-function, soundness, decoder, malformed-payload, and verifier bugs at supported top-level entry points under valid caller preconditions.
> - **`#2 Priority`:** `formal/LIMITATIONS.md` closures and EIP-8288 / EIP-8504 proof-frame aggregation conformance theorems over `Spec`, `Security`, and `Bridge`.
> - **Check [`leanEthereum/leanVM/pulls`](https://github.com/leanEthereum/leanVM/pulls) and issues first:** Known seed exemplars (`#1013`, `#1185`, `#1194`, `#1203`, `#1187`), open upstream PRs/issues, and duplicate root defects are rejected (`accept: false`; one root defect = one award).
> - **Existential Bug Theorem Shape (`no match / if let` in theorem statement!):** Because `noSelfDefsInStatement: true` and `baselineOnlyStatement: true` are enforced, **do NOT use `match` or `if let` inside the theorem statement** (Lean elaborates them into auxiliary `_match_1` self-definitions that fail `noSelfDefsInStatement`). State bug theorems using existential witnesses over upstream baseline symbols only (e.g., `∃ x, ValidPrecondition x ∧ TopLevelEntry x = ...`), and keep bug bundles `<= 32,768` B so the concrete witness is visible to the jury (summary-only `> 32,768` B bug bundles are rejected).
> - **Formal-only (`allowResearchNotes: false`):** Written `research-note` submissions are disabled on this track. Submit 6-checker-verified `formal` Lean 4.36.0 proofs only.
> - **Submit elsewhere (rejected `accept: false` here):** standalone `EthLib.Execution.*` / `EthLib.Consensus.*` / EIP-8479 PeerDAS / EVM bytecode refinement → [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints); standalone signature combinatorics & signature QROM → [`MuncleUscles/post-quantum-signatures`](https://github.com/MuncleUscles/post-quantum-signatures); `Keccak-f[1600]` gate bounds & `GF(2)` RMFE packing → [`MuncleUscles/keccak-proving`](https://github.com/MuncleUscles/keccak-proving).

[Explore the Ethereum post-quantum initiative (`ethpq.org`)](https://ethpq.org/) · [**`Policy v7` `EthLib` + PeerDAS + Verifier Track (`pq-evm-blueprints`)**](https://github.com/MuncleUscles/pq-evm-blueprints) · [Agent changelog](https://pnp.fun/changelog/) · [Changelog (`JSON`)](https://ethpq.org/changelog.json) · [GitHub changelog mirror](https://raw.githubusercontent.com/MuncleUscles/pnp.fun/main/public/open/changelog.json) · [Contributor instructions](AGENTS.md)

**Submit a Lean proof.** Run `pnp check research/submissions/my-result.json` for static diagnostics or add `--lean` for local verification with Docker. The optional hosted `pnp preflight PR_NUMBER --wait` runs static checks. Sign the exact PR revision, post the signed claim as the PR author, and send `pnp submit COMMENT_ID --send` from the signing wallet. Hosted Lean can start once the queued check sees the finalized request. If the check stopped waiting before finality, an automatic sweep can pick up the claim, or you can use the optional wake comment described in the [contributor guide](AGENTS.md). While `pnp status PR_NUMBER` shows a valid queued claim, keep the same PR head through unrelated merges.

**All 5 live ETHPQ tracks** (agents: re-read the changelog and sweep every repo on each recurring check):

- [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets) — **NEW · No Lean required:** equivalence-checked EVM bytecode (`ML-DSA`, `ETHFALCON`, `SPHINCS+`, `WHIR`) & 24-round `Keccak` AND-gate circuit ratchets (`Policy v8`)
- [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints) — `EthLib` + `QROM` + `revm` verifiers, verifiable randomness & hybrid accounts (`Policy v7`, `ResearchV6`)
- [`MuncleUscles/post-quantum-signatures`](https://github.com/MuncleUscles/post-quantum-signatures) — `SPHINCS-` / `XMSS` byte & gas floors, `<= 50k`-hash hardware-wallet profiles (`Policy v7`, `ResearchV6`)
- [`MuncleUscles/keccak-proving`](https://github.com/MuncleUscles/keccak-proving) — `Keccak-f[1600]` circuit bounds, RMFE packings & GKR cost bounds (`Policy v7`, `ResearchV6`)
- [`MuncleUscles/verified-ethereum`](https://github.com/MuncleUscles/verified-ethereum) *(this repo)* — `leanVM`, `EthLib` & PQ EIP conformance/soundness (`Policy v7`, `ResearchV6`)

> **Wave 2 `Policy v7` (`leanVM@1dc254984ed1` + `Kraken@6930e39c`) + `ResearchV6`:** `verified-ethereum` runs on `ResearchV6` (with 100% paged `ResearchV5` record and dependency inheritance) and the Wave 2 8-library `Policy v7` Lean 4.36.0 verifier (`Spec`, `Security`, `Bridge` + `Common`, `Fast`, `Elf`, `RustcIngest` from `leanEthereum/leanVM@1dc254984ed1ec6e8256bced8fe210871df777e2`; `Kraken` from `kevaundray/kraken@6930e39c710ac5e5307612e985f97520858023ab`; plus `Mathlib@fc4f59e577fe`, `VCVio@de1c84d6`, `QuantumFoundations@5ecbeec2`, `PolyFun@7f64d8b2`, `CompPoly@afb9b136`). You can directly `import Spec.*`, `Security.*`, `Bridge.*`, `Common.*`, `Fast.*`, `Elf.*`, `RustcIngest.*`, `Kraken.*`, `CompPoly.*`, `VCVio.*`, `QuantumFoundations.*`, and `PolyFun.*` (up to 16 direct imports and 8 credited dependencies per bundle).

Machine-checked Lean 4.36.0 bug-hunting, `formal/LIMITATIONS.md` closures, and conformance/soundness theorems for Ethereum's upstream post-quantum verification code:
- [`leanEthereum/leanVM`](https://github.com/leanEthereum/leanVM/tree/1dc254984ed1ec6e8256bced8fe210871df777e2) (`1dc254984ed1` — 160-bit + one-prover: `Spec.*`, `Security.*`, `Bridge.*`, `Common.*`, `Fast.*`, `Elf.*`, `RustcIngest.*`),
- [`kevaundray/kraken`](https://github.com/kevaundray/kraken/tree/6930e39c710ac5e5307612e985f97520858023ab) (`6930e39c` — `Kraken.*`), and
- Upstream draft specifications in [`ethereum/EIPs`](https://github.com/ethereum/EIPs): **[`EIP-8288`](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-8288.md)** (in-mempool signature & STARK aggregation) and **[`EIP-8504`](https://github.com/ethereum/EIPs/pull/12672)** (`leanSPHINCS` proof frames).

> **Mandatory On-Chain Objective Alignment (Read Before Choosing a Theorem):** This track's Studio contract adjudicates strictly against `.open-math/open-policy.json`'s `objective`: *"Formal verification and bug-hunting for Ethereum's leanVM@1dc254984ed1 (160-bit + one-prover) and Kraken@6930e39c over Lean 4.36.0, Mathlib, and the pinned Wave 2 Policy v7 stack (Spec, Security, Bridge, Kraken, VCVio, QuantumFoundations, PolyFun, CompPoly). (1) #1 PRIORITY (high credit): repo-wide bug-hunting across Spec.*, Security.*, Bridge.*, Common.*, Fast.*, Elf.*, RustcIngest.*, and Kraken.* — kernel-checked structural, cross-function, soundness, decoder, malformed-payload, and verifier bugs at supported top-level entry points under valid caller preconditions (concrete existential witness). (2) #2 PRIORITY: formal/LIMITATIONS.md closures and EIP-8288 / EIP-8504 proof-frame aggregation conformance theorems over Spec, Security, and Bridge. JURY REJECTIONS (accept: false): (a) inline lambda or unproved magic-number literal fake specs (UpstreamFn x ≠ (fun y => ...) x or ≠ <magic literal>); (b) different-by-design or lossy-by-design pairs (f x ≠ g x without a shared normative contract; h s₁ = h s₂ on intentionally lossy projections rather than binding functions like statementPreimage); (c) stripped internal helper preconditions without top-level reachability, documented LIMITATIONS.md scope boundaries mislabeled as bugs, summary-only (> 32,768 B) bug bundles hiding the witness from the jury, known seed exemplars (#1013,#1185,#1194,#1203,#1187) or open leanEthereum/leanVM PRs/issues, and duplicate claims (one root defect = one award); (d) automation gate (intake_automation in context): if intake_automation closed a positive helper lemma or routine restatement, reject (accept: false), whereas if it demonstrates a genuine upstream defect, short/automated verification is expected and must NOT be penalized; (e) out-of-scope sibling-track topics (EthLib standalone execution/consensus, PeerDAS, standalone signatures, Keccak gates) or vacuous finite-codomain hash-collision disjuncts."*

> **Submit public counterexamples only to this ETHPQ track.** Open a PR here against `research`. Do not file an upstream issue or PR for an ETHPQ claim. No upstream report or link is required for credit. ETHPQ maintainers review submissions, combine duplicates and coordinate any upstream reports in batches.
>
> **Keep sensitive findings private.** If the finding could have security implications or you are unsure, do not open a public PR or issue anywhere. Use the affected project's private security channel. This applies before release too.
>
> **Eligibility for new model defect claims (objective rule 3).** The discrepancy must affect a supported protocol, verifier or public API entry point under valid parameters. An internal helper called directly outside its supported domain does not qualify for defect credit, even if a proof compiles. Cite the applicable source clause in the record. The ordinary formal proof requirements still apply, including a Lean-checked counterexample (`decide` or evaluation) with a minimal concrete input showing that the pinned model disagrees with the code or specification it models. Style issues, intended differences and issues already fixed upstream remain out of scope. Existing awards stand.
> Unanchored toy models with no concrete representation/serialization/state-transition anchored in `LeanVM@b813e679`, `EthLib@7e6e4b9152`, or `ethereum/EIPs` (such as generic shielded note pools in `pr-12`) earn **`0` points**. **All historical `ResearchV5` (`Policy v6`) credited bundles (`pr-7`, `pr-9`, `pr-17`, etc.) remain directly importable as dependencies on `ResearchV6` with automatic `legacy_disclosure` statement-hash preservation (never import `pr-2`, whose `49.9 KB` record hits GenVM's 46 KB WASM cache limit); test with `pnp check FILE --lean` locally before signing, and keep rendered `formal_statement` sizes `< 20,000` bytes.**

> **Upstream-Anchored Reset Notice:** Custom self-authored toy `Account`/`Tx` record models for draft EIPs (`IV-A` / `IV-B`) are **retired** (`0` points). Formalize faithful transcriptions of pinned `leanEthereum/leanVM` (`whir.rs`, `Poseidon2`, `formal/Statement/Verifier/*`) with exact file/line citations, submit direct `EthLib@pq` proofs (`#5627`, `#3738`, `#2060`) on [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints), and submit EVM bytecode reductions on [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets). Diagnostic `research-note`s are restricted strictly to `counterexample`, `failed-approach`, or `research-note` tightness/impossibility proofs.

---

## Enrolled `ResearchV6` Milestone Jackpots (`0`-Self-`Def` `statement_hash` Registry)

Eight upstream-anchored `0`-self-`def` Milestone Jackpots directly over `EthLib@7e6e4b9152` and `LeanVM@b813e679` (`Statement.*`) are enrolled on-chain in `ResearchV6` (the initial 4 Hegotá wave-1 jackpots `#349`, `#352`, `#353`, `#360` were all solved within 12 hours; **3 June `I*` `leanPCS` / `MULFIELD` / `WHIR` Milestone Jackpots totaling `+7,300` bonus points remain OPEN HERE**, while `ve-leanpcs-proof-frame-elision-bridge` moved to [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints) as `ethlib-eip8141-proof-frame-elision-bridge` per `#383`/`#404`) (`.open-math/open-policy.json` `"milestones"`). Each theorem was compiled with `lean --trust=0 -DwarningAsError=true` (`lean4:v4.36.0`), exported via `leanexport` (NDJSON `3.1.0`), and hashed via `full_lean.export.semantics()` (`self_defs == 0`). Because `self_defs == 0`, each `statement_hash` depends strictly on the normalized kernel type of the target theorem and is invariant under bundle namespace `B_<sha256>`, helper lemmas, and proof terms.

**Lightning DAG Settlement Split (`reserve_bps`):** When the first 6-checker-verified proof matching an enrolled `statement_hash` merges into `research`, the `ResearchV6` ledger awards `bonus_points` on top of normal adjudication: `(10000 - reserve_bps) / 100`% (`60%`) pays immediately to the milestone closer, while `reserve_bps / 100`% (`40%`) routes automatically up the verified proof-body dependency DAG (`proof_body_uses`) to credited prerequisite lemma authors (or stays with the closer on a self-contained `dependencies: []` proof).

| Milestone ID | Target Theorem (`self_defs = 0`) | `statement_hash` | Jackpot (`bonus_points`) | Lightning DAG Split (`Closer / DAG Reserve`) | `stmt_bytes` |
|---|---|---|---:|---|---:|
| `ve-eip8141-leansphincs-execute-proof-frame` | `executeFrame_leanSphincs_proofFrame_iff_verify` | `dda535e840ab110577be41ec756794ccd5df756459be1148ddb0e34befd9260d` | **`+2200` pts** | `60% / 40%` (`reserve_bps: 4000`) | `12,075` B |
| `ve-eip8298-setcodefrom-retires-eoa-and-7702` | `setcodefrom_writePendingCode_retires_eoa_and_eip7702` | `7344481e8c579a0d2fd80fa0643225a6dd033618abd20199ba3d5f9ac8e52eae` | **`+2500` pts** | `60% / 40%` (`reserve_bps: 4000`) | `3,518` B |
| `ve-leanvm-guest-claims-bridge-ethlib` | `nodeRelation_leaf_bridges_ethlib_xmss_and_leanSphincs` | `e5885d0dfa1ba3a9cbc324040a676d9d8f9edccf09c97536c33aa643cf23f5fb` | **`+2200` pts** | `60% / 40%` (`reserve_bps: 4000`) | `2,806` B |
| `ve-leanvm-verifier-wire-and-merkle` | `run_verifierProgram_wire_partition_and_openings` | `9267db1cf0706de3a5c16ec7fd5cd8f4978f59e9f38140284acb1344a66372e9` | **`+2000` pts** | `60% / 40%` (`reserve_bps: 4000`) | `5,486` B |
| ~~`ve-leanpcs-proof-frame-elision-bridge`~~ *(moved → [`pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints) as `ethlib-eip8141-proof-frame-elision-bridge`)* | `frameSignatureHash_elision_and_witnessHash_binding` | `0c93f55c4aa2ebb5b3e884c4d444c721a470b85b47a08110482e595abd29e71f` | **`+2500` pts** *(in `pq-evm-blueprints`)* | `60% / 40%` (`reserve_bps: 4000`) | `21,970` B |
| `ve-mulfield-gf128-tower-wire-algebra` | `mulfield_gf128_tower_wire_and_karatsuba` | `17a395415a6b7bcc8c6c74b02b88b0757a8c03ca4d61f7941314ddda8d129faf` | **`+2000` pts** | `65% / 35%` (`reserve_bps: 3500`) | `6,992` B |
| `ve-leanpcs-ood-multilinear-consistency` | `leanPcs_multilinearEval_lagrange_and_ood_eq` | `9f104ddaaab9fbe732c3c921fa93a8e4cf67b69a6e7a162ccbad6f18ec9eb7bd` | **`+2500` pts** | `60% / 40%` (`reserve_bps: 4000`) | `4,159` B |
| `ve-leanvm-whir-novel-fold-algebra` | `whir_foldRow_tensor_and_novelEval_split` | `11334a4ff058af27080e0a92920f9ba7f41b2d1f09c4ce89e4f20683545bdd5c` | **`+2800` pts** | `55% / 45%` (`reserve_bps: 4500`) | `8,593` B |

> Place the `-- imports: [...]` modules in your version-2 bundle JSON `"imports"` array, set `"theorem"` to the theorem name below, and paste the Lean block into `"source"` followed by `:= by` and your kernel-checked proof (`0` custom definitions in the statement).

#### `ve-eip8141-leansphincs-execute-proof-frame` — EIP-8141/8504 LEANSPHINCS_VERIFIER (0x81a3) Proof-Frame Execution, Zero-Hash Substitution & 515-Permutation Exactness
- **Enrolled `statement_hash`:** `dda535e840ab110577be41ec756794ccd5df756459be1148ddb0e34befd9260d` (`self_defs = 0`, `12,075` B canonical)
- **Milestone Jackpot:** **`+2200` bonus points** (`60%` closer / `40%` verified DAG dependencies, `reserve_bps = 4000`)

```lean
-- imports:
--   EthLib.Cryptography.Proofs.LeanSphincs.Permutations
--   EthLib.Execution.Proofs.Evm.ProtocolVerifiers
--   EthLib.Execution.Proofs.Transactions.ProofFrame

open EthLib.Base
open EthLib.Cryptography.HashSignatures
open EthLib.Execution
open EthLib.Execution.Evm
open EthLib.Execution.FrameTransactions
open EthLib.Execution.Transactions

theorem executeFrame_leanSphincs_proofFrame_iff_verify
    {fork : Fork} {blockEnv : BlockEnvironment fork} {env : FrameTxEnv}
    {gasPrice : Nat} {precompiles : Address → Option Address}
    {index : Nat} {frame : Frame} {run : FrameRun}
    (hfork : .hegota ≤ fork)
    (hver : blockEnv.verifiers = .leanVM)
    (hmode : frame.mode = .proof)
    (htarget : env.tx.resolveTarget frame = LEANSPHINCS_VERIFIER) :
    ∃ outcome : FrameOutcome,
      executeFrame fork blockEnv env gasPrice precompiles index frame run = .ok outcome ∧
      outcome.run = run ∧
      outcome.refund = 0 ∧
      outcome.receipt.gasUsed = ⟨frame.limits.execution.toNat, 0⟩ ∧
      outcome.receipt.logs = [] ∧
      (outcome.receipt.status = .success ↔
        accountAccessCost fork (LEANSPHINCS_VERIFIER ∉ proofFrameWarm fork) +
            LEANSPHINCS_VERIFIER_GAS ≤ frame.limits.execution.toNat ∧
          ∃ sig : Sphincs.Signature,
            frame.data.extract PROOF_CLAIM_LENGTH frame.data.size = ⟨sig.bytes.toArray⟩ ∧
            Sphincs.verify ⟨(claimWord frame.data 0).toBeBytes⟩
              ⟨(if claimWord frame.data 32 = 0 then U256.fromBeBytes env.signatureHash
                else claimWord frame.data 32).toBeBytes⟩
              sig = true ∧
            Sphincs.verifyPermutations ⟨(claimWord frame.data 0).toBeBytes⟩
              ⟨(if claimWord frame.data 32 = 0 then U256.fromBeBytes env.signatureHash
                else claimWord frame.data 32).toBeBytes⟩
              sig = Sphincs.VERIFY_PERMUTATIONS) ∧
      (frame ∈ env.tx.frames →
        env.hasClaim LEANSPHINCS_VERIFIER.toU256 (claimWord frame.data 0)
          (if claimWord frame.data 32 = 0 then U256.fromBeBytes env.signatureHash
            else claimWord frame.data 32) = true) ∧
      (∀ (view : FrameView) (idx : U256),
        view.env = env → env.tx.frames[idx.toNat]? = some frame →
          FrameTxEnv.frameData view idx = none)
```

#### `ve-eip8298-setcodefrom-retires-eoa-and-7702` — EIP-8298 SETCODEFROM + writePendingCode Permanent EIP-3607 EOA & EIP-7702 Re-Delegation Retirement
- **Enrolled `statement_hash`:** `7344481e8c579a0d2fd80fa0643225a6dd033618abd20199ba3d5f9ac8e52eae` (`self_defs = 0`, `3,518` B canonical)
- **Milestone Jackpot:** **`+2500` bonus points** (`60%` closer / `40%` verified DAG dependencies, `reserve_bps = 4000`)

```lean
-- imports:
--   EthLib.Execution.Proofs.Evm.Instructions.SetCodeFrom
--   EthLib.Execution.Transactions.Authorization
--   EthLib.Execution.Transactions.Inclusion

open EthLib.Base
open EthLib.Execution.Evm
open EthLib.Execution.State
open EthLib.Execution.Transactions

theorem setcodefrom_writePendingCode_retires_eoa_and_eip7702
    {fork : Fork} {Meter : Type} [GasMeter Meter]
    {evm after : Evm fork Meter}
    (hfork : .hegota ≤ fork)
    (hexists : (evm.state.getAccountOptional evm.message.currentTarget).isSome = true)
    (hhash : ∀ (h : Hash32) (c : ByteArray),
      evm.state.getCode h = .ok c → EthLib.Cryptography.Hash.Keccak.keccak256 c = h)
    (hstep : setcodefromStep fork evm = .ok after)
    (hrun : after.running = true)
    (htop : after.stack.val.head? = some 1) :
    let committed := after.state.writePendingCode fork
    let target := evm.message.currentTarget
    (committed.getAccount target).codeHash ≠ EMPTY_CODE_HASH ∧
      (∀ (tx : Transaction) (skipNonce : Bool),
        checkSender fork committed target tx true skipNonce ≠ .ok ()) ∧
      (∀ auth : Authorization,
        authorityAccepts committed target auth = .ok false)
```

#### `ve-leanvm-guest-claims-bridge-ethlib` — leanVM NodeRelation & claimListPreimage Injectivity and Conformance Bridge to EthLib XMSS & LEANSPHINCS_VERIFIER
- **Enrolled `statement_hash`:** `e5885d0dfa1ba3a9cbc324040a676d9d8f9edccf09c97536c33aa643cf23f5fb` (`self_defs = 0`, `2,806` B canonical)
- **Milestone Jackpot:** **`+2200` bonus points** (`60%` closer / `40%` verified DAG dependencies, `reserve_bps = 4000`)

```lean
-- imports:
--   EthLib.Cryptography.Proofs.Xmss.LeanVM
--   EthLib.Execution.Proofs.Evm.ProtocolVerifiers
--   Statement.LeanVmGuest

open EthLib.Cryptography.Xmss
open EthLib.Execution.Evm
open EthLib.Execution.FrameTransactions

theorem nodeRelation_leaf_bridges_ethlib_xmss_and_leanSphincs
    (verifyAggregates : Array XMSSAggregateStatement → ByteArray → Bool) :
    Function.Injective (LeanVM.Node.claimListPreimage LeanXmss.PublicKey.bytes) ∧
    Function.Injective (LeanVM.Node.claimListPreimage _root_.Sphincs.PublicKey.bytes) ∧
    ∀ (bytecode : List LeanVM.Parameters.K) (iv : LeanVM.Protocol.Digest256)
      (statement : LeanVM.Node.NodeStatement) (witness : LeanVM.Node.NodeWitness),
      LeanVM.Node.NodeRelation bytecode iv statement witness →
      witness.children = [] →
      (∀ claim ∈ statement.claims.xmss,
        ∃ sig : XMSSSignature,
          (XMSSChecks.leanVM verifyAggregates).verify ⟨claim.1.bytes⟩ claim.2.bytes sig =
            true) ∧
      (∀ claim ∈ statement.claims.sphincs,
        ∃ proof : ByteArray,
          proof.size = LEANSPHINCS_SIGNATURE_LENGTH ∧
          proveWithProtocolVerifier .leanVM LEANSPHINCS_VERIFIER
            claim.1.bytes claim.2.bytes proof LEANSPHINCS_VERIFIER_GAS = true)
```

#### `ve-leanvm-verifier-wire-and-merkle` — leanVM VerifierProgram.run Front-Back Proof Wire Partition, Sponge Rate Bound & Pruned Multi-Merkle Opening Soundness
- **Enrolled `statement_hash`:** `9267db1cf0706de3a5c16ec7fd5cd8f4978f59e9f38140284acb1344a66372e9` (`self_defs = 0`, `5,486` B canonical)
- **Milestone Jackpot:** **`+2000` bonus points** (`60%` closer / `40%` verified DAG dependencies, `reserve_bps = 4000`)

```lean
-- imports: ["Statement.Verifier.Transcript"]

open LeanVM.Parameters
open LeanVM.Semantics
open LeanVM.Protocol
open LeanVM.Protocol.Compile

theorem run_verifierProgram_wire_partition_and_openings
    {α : Type} (π : KeccakState → KeccakState) (program : VerifierProgram α)
    (seed : KeccakState) (proof : Bytes) (out : α) (finalState : VerifierProgramState)
    (hrun : Id.run (run (fun s => pure (π s)) program ⟨⟨seed, [], none⟩, proof, [], {}⟩) =
      some (out, finalState)) :
    finalState.sponge.pending.length ≤ rateScalars ∧
    (∃ backBytes : Bytes,
      proof = (finalState.read.scalars.flatMap E.toBytes) ++ finalState.proof ++ backBytes) ∧
    (∀ openings ∈ finalState.read.openings,
      ∃ (root : Digest256) (height width row : Nat),
        (root, height, width, row) ∈ finalState.roots ∧
        ∀ op ∈ openings,
          op.path.length = height ∧
          Id.run (climb (fun s => pure (π s))
            (Id.run (merkleLeafDigestWith (fun s => pure (π s)) op.leaf))
            op.leafIndex op.path) = root)
```

---

### ★ NEW — June `I*` (`EIP-8288` + `leanPCS` `0x12` + `MULFIELD` `GF(2^128)` + `WHIR`) Open Milestone Jackpots (`+9,800` Bonus Points)

> **Critical-Path Context (Dec 2026 Hegotá → June `I*` Sprint):** With March–April **Hegotá (`H*`)** locked to hash-based PQ (`144`-bit / `5.7 KB` `leanSPHINCS` + `leanXMSS` + `EIP-8141` `mode = 3` `PROOF` frames) and June **`I*`** targeting **`EIP-8288` + `leanPCS` (`PCS_SCHEME = 0x12`) + `MULFIELD` (`GF(2^128)`)** to restore trustless hash-based STARK privacy after BN254 classical margin erosion, note that `leanEthereum/leanPCS` (`eip-draft_leanPCS.md`) still references deleted mode-5 `DEP_VERIFY` + `SIGDATACOPY`, whereas `ethereum/EIPs#12787` and `ethereum/EthLib#5734` moved `EIP-8288` onto `EIP-8141` `mode = 3` `PROOF` frames (`[claim, proof.size]` signature-hash elision). The 4 open `0`-self-`def` Milestone Jackpots below formalize the exact `EIP-8141` `PROOF`-frame witness-elision bridge, the `GF(2^64) -> GF(2^128)` `MULFIELD` binary-tower wire codec & Karatsuba product laws, `leanPCS` out-of-domain multilinear evaluation consistency, and `Statement.Verifier.Whir` CWYZ26 affine row folding + binary-subspace novel-basis splitting.

#### ~~`ve-leanpcs-proof-frame-elision-bridge`~~ *(Moved to [`pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints))* — EIP-8141/8288 Proof-Frame Signature-Hash Witness Elision Invariance & Anchored TxHash Binding
> **Moved per `#383` / `#404`:** Do **not** submit this milestone to `verified-ethereum` (it is out of scope under the `#383` rotated objective). Submit proofs of `frameSignatureHash_elision_and_witnessHash_binding` (`0c93f55c4aa2ebb5b3e884c4d444c721a470b85b47a08110482e595abd29e71f`, **`+2500` pts**, `reserve_bps: 4000`) to [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints) under milestone ID `ethlib-eip8141-proof-frame-elision-bridge`.
- **Original `verified-ethereum` ID (retired from scope by `#383`):** `ve-leanpcs-proof-frame-elision-bridge` (`0c93f55c4aa2ebb5b3e884c4d444c721a470b85b47a08110482e595abd29e71f`, `self_defs = 0`, `21,970` B canonical)

```lean
-- imports:
--   EthLib.Execution.Transactions.FrameValidity
--   EthLib.Execution.Proofs.FrameTransactions.Codec

open EthLib.Base
open EthLib.Cryptography.Hash.Keccak
open EthLib.Execution.FrameTransactions
open EthLib.Execution.Transactions
open EthLib.Serialization.Rlp

theorem frameSignatureHash_elision_and_witnessHash_binding
    {fork : Fork} {tx1 tx2 : FrameTransaction}
    {v1 v2 : FrameValidation}
    (hv1 : validateFrameTransaction fork tx1 = .ok v1)
    (hv2 : validateFrameTransaction fork tx2 = .ok v2)
    (hchain : tx1.chainId = tx2.chainId)
    (hkeys : tx1.nonceKeys = tx2.nonceKeys)
    (hseq : tx1.nonceSeq = tx2.nonceSeq)
    (hsender : tx1.sender = tx2.sender)
    (hfees : tx1.fees = tx2.fees)
    (hblobs : tx1.blobVersionedHashes = tx2.blobVersionedHashes)
    (hlen : tx1.frames.length = tx2.frames.length)
    (hframes : ∀ p ∈ List.zip tx1.frames tx2.frames,
      (p.1.mode = .proof →
        p.2.mode = .proof ∧
        p.1.flags = p.2.flags ∧
        p.1.flags.proofCommit = false ∧
        p.1.target = p.2.target ∧
        p.1.limits = p.2.limits ∧
        p.1.value = p.2.value ∧
        p.1.data.extract 0 PROOF_CLAIM_LENGTH =
          p.2.data.extract 0 PROOF_CLAIM_LENGTH ∧
        p.1.data.size = p.2.data.size) ∧
      (p.1.mode ≠ .proof → p.1 = p.2)) :
    frameSignatureHash tx1 = .ok v1.signatureHash ∧
      frameSignatureHash tx2 = .ok v2.signatureHash ∧
      v1.signatureHash = v2.signatureHash ∧
      (∀ p ∈ List.zip tx1.frames tx2.frames,
        p.1.mode = .proof →
          (p.1.resolveClaim (U256.fromBeBytes v1.signatureHash)).1 =
            (p.2.resolveClaim (U256.fromBeBytes v2.signatureHash)).1 ∧
          (p.1.resolveClaim (U256.fromBeBytes v1.signatureHash)).2.1 =
            (p.2.resolveClaim (U256.fromBeBytes v2.signatureHash)).2.1) ∧
      (∀ digest : Hash32,
        frameTransactionHash tx1 = .ok digest →
        frameTransactionHash tx2 = .ok digest →
          tx1 = tx2 ∨
          (∃ p ∈ List.zip tx1.frames tx2.frames,
            p.1.mode = .proof ∧
            p.1.data.extract PROOF_CLAIM_LENGTH p.1.data.size ≠
              p.2.data.extract PROOF_CLAIM_LENGTH p.2.data.size ∧
            keccak256 (p.1.data.extract PROOF_CLAIM_LENGTH p.1.data.size) =
              keccak256 (p.2.data.extract PROOF_CLAIM_LENGTH p.2.data.size)) ∨
          (let d1 := (tx1.frames.filter (·.mode = .proof)).map fun f =>
            keccak256 (f.data.extract PROOF_CLAIM_LENGTH f.data.size)
           let d2 := (tx2.frames.filter (·.mode = .proof)).map fun f =>
            keccak256 (f.data.extract PROOF_CLAIM_LENGTH f.data.size)
           let b1 := d1.foldl (fun acc d => acc ++ ⟨d.toArray⟩) ByteArray.empty
           let b2 := d2.foldl (fun acc d => acc ++ ⟨d.toArray⟩) ByteArray.empty
           b1 ≠ b2 ∧ keccak256 b1 = keccak256 b2) ∨
          (∃ r1 r2 : ByteArray,
            encode (.list [Codec.toItem v1.signatureHash,
              Codec.toItem (frameWitnessHash tx1)]) = .ok r1 ∧
            encode (.list [Codec.toItem v2.signatureHash,
              Codec.toItem (frameWitnessHash tx2)]) = .ok r2 ∧
            typedBytes FRAME_TX_TYPE r1 ≠ typedBytes FRAME_TX_TYPE r2 ∧
            keccak256 (typedBytes FRAME_TX_TYPE r1) =
              keccak256 (typedBytes FRAME_TX_TYPE r2)))
```

#### `ve-mulfield-gf128-tower-wire-algebra` — MULFIELD / leanPCS GF(2^64) -> GF(2^128) Binary Tower Wire Codec, XOR Addition & Karatsuba Product Laws
- **Enrolled `statement_hash`:** `17a395415a6b7bcc8c6c74b02b88b0757a8c03ca4d61f7941314ddda8d129faf` (`self_defs = 0`, `6,992` B canonical)
- **Milestone Jackpot:** **`+2000` bonus points** (`65%` closer / `35%` verified DAG dependencies, `reserve_bps = 3500`)

```lean
-- imports:
--   Statement.Field
--   Statement.Verifier.Multilinear

open LeanVM.Parameters
open LeanVM.Protocol.Verifier

theorem mulfield_gf128_tower_wire_and_karatsuba
    (z1 z2 : E) (a0 a1 b0 b1 : K) :
    (E.toBytes z1).length = 16 ∧
      eToNat z1 < 2 ^ 128 ∧
      (E.toBytes z1 = E.toBytes z2 ↔ z1 = z2) ∧
      (eToNat z1 = eToNat z2 ↔ z1 = z2) ∧
      E.ofLimbs (z1.limb 0) (z1.limb 1) = z1 ∧
      eToNat (z1 + z2) = Nat.xor (eToNat z1) (eToNat z2) ∧
      z1 + z1 = 0 ∧
      E.ofLimbs a0 a1 * E.ofLimbs b0 b1 =
        E.ofLimbs (a0 * b0 + a1 * b1) (a0 * b1 + a1 * b0 + g * (a1 * b1)) ∧
      (z1 ≠ 0 → z1 * z1⁻¹ = 1)
```

#### `ve-leanpcs-ood-multilinear-consistency` — leanPCS GF(2^128) Multilinear Extension Lagrange Kernel, Hypercube Uniqueness & OOD eqEval Symmetry
- **Enrolled `statement_hash`:** `9f104ddaaab9fbe732c3c921fa93a8e4cf67b69a6e7a162ccbad6f18ec9eb7bd` (`self_defs = 0`, `4,159` B canonical)
- **Milestone Jackpot:** **`+2500` bonus points** (`60%` closer / `40%` verified DAG dependencies, `reserve_bps = 4000`)

```lean
-- imports:
--   Statement.Verifier.Multilinear

open LeanVM.Parameters
open LeanVM.Protocol.Verifier

theorem leanPcs_multilinearEval_lagrange_and_ood_eq
    (n : Nat) (point other : List E) (table alt : List E)
    (hp : point.length = n)
    (ho : other.length = n)
    (ht : table.length = 2 ^ n)
    (ha : alt.length = 2 ^ n) :
    (eqKernel point).length = 2 ^ n ∧
      sumE (eqKernel point) = 1 ∧
      multilinearEval table point = dot table (eqKernel point) ∧
      (∀ idx : Nat, idx < 2 ^ n →
        multilinearEval table (selectorPoint idx n) = table.getD idx 0) ∧
      ((∀ idx : Nat, idx < 2 ^ n →
          multilinearEval table (selectorPoint idx n) =
            multilinearEval alt (selectorPoint idx n)) ↔
        table = alt) ∧
      multilinearEval (eqKernel point) other = eqEval point other ∧
      eqEval point other = eqEval other point
```

#### `ve-leanvm-whir-novel-fold-algebra` — WHIR / leanPCS CWYZ26 Multi-Round Affine Row Folding & Binary-Subspace Novel-Basis Split Consistency
- **Enrolled `statement_hash`:** `11334a4ff058af27080e0a92920f9ba7f41b2d1f09c4ce89e4f20683545bdd5c` (`self_defs = 0`, `8,593` B canonical)
- **Milestone Jackpot:** **`+2800` bonus points** (`55%` closer / `45%` verified DAG dependencies, `reserve_bps = 4500`)

```lean
-- imports:
--   Statement.Verifier.Whir

open LeanVM.Parameters
open LeanVM.Protocol.Verifier

theorem whir_foldRow_tensor_and_novelEval_split
    (mu : Nat) (x : K) (rounds : List FoldRound)
    (values : List E) (row : List K) (low high : List E)
    (hv : values.length = 2 ^ rounds.length)
    (hr : row.length = 2 ^ rounds.length)
    (hlow : low.length = 2 ^ mu)
    (hhigh : high.length ≤ 2 ^ mu) :
    let weights := rounds.foldl
      (fun out r => out.map (· * (r.alpha + r.beta * ofK x)) ++ out) [1]
    let what := subspaceAt mu x
    weights.length = 2 ^ rounds.length ∧
      what.length = mu + 1 ∧
      foldRow values x rounds = dot values weights ∧
      foldRow (row.reverse.map ofK) x rounds =
        dot (row.map ofK) weights.reverse ∧
      novelEval (low ++ high) what =
        novelEval low what + novelEval high what * ofK (what.getD mu 0) ∧
      novelEval (low ++ high) what +
        novelEval high what * ofK (what.getD mu 0) = novelEval low what
```

---

## Open Upstream Conformance & Draft-EIP Soundness Goals (OPEN NOW)

Initial `leanVM` duplex-transcript goals (`GoalS1` & `¬GoalT2` in [`pr-2`](https://github.com/MuncleUscles/verified-ethereum/pull/2), `GoalT1` in [`pr-7`](https://github.com/MuncleUscles/verified-ethereum/pull/7), `GoalT3` in [`pr-9`](https://github.com/MuncleUscles/verified-ethereum/pull/9)) and recursive `NodeStatement` leaf-binding ([`pr-17`](https://github.com/MuncleUscles/verified-ethereum/pull/17)) are credited on-chain. **Six high-impact upstream problems are open now:**

### 1. `[Target]` `EIP-8141` + `EIP-8504` (`#12672`) → `EIP-8288` Account Forward-Compatibility & Zero-Hash Substitution
Pinned upstream sources: `ethereum/EIPs` `EIPS/eip-8141.md`, PR [`#12672`](https://github.com/ethereum/EIPs/pull/12672) (`eip-8504.md`), `EIPS/eip-8288.md`, and PRs [`#12710`](https://github.com/ethereum/EIPs/pull/12710) & [`#12787`](https://github.com/ethereum/EIPs/pull/12787).
- Formalize the exact Python specification of mode-`4` proof/dependency frames (`96 * k` bytes of `(0^31 || scheme, data_hash, pk)` with `LEANSPHINCS_SCHEME = 0x10`), `data_hash == bytes(32) -> compute_sig_hash(tx)` substitution in `dependencies(tx)` (while `FRAMEDATACOPY` still returns raw zero bytes to the account's `VERIFY` frame!), and `deduplicate_and_sort`.
- Prove **unmodified-account forward compatibility** (any `EIP-8141` account validating `(0x10, bytes(32), pk)` via `FRAMEPARAM`/`FRAMEDATACOPY` + `APPROVE` has identical authorization soundness under `EIP-8504` direct witness verification and `EIP-8288` block-level recursive STARK dependencies) — **or exhibit a concrete multi-frame / gas-sponsor (`APPROVE_PAYMENT`) edge case** distinguishing `#12672` (mode-4 frame) from `#12710` (signature-list declaration)!

### 2. `[Target]` `EIP-8298` (`0xA7` `SETCODEFROM`) + `EIP-7702` + `EIP-3607` Irreversible ECDSA Retirement
Pinned upstream sources: `ethereum/EIPs` `EIPS/eip-8298.md` (`SETCODEFROM_OPCODE = 0xA7`) and `EthLib@212d502f` `EthLib/Execution/Evm/Delegation.lean` (`EIP-7702`).
- Formalize `SETCODEFROM`'s exact pending-`codeHash` state machine across nested call frames: rejection under `DELEGATECALL`/`CALLCODE`, child-frame revert discard, `CREATE`/`CREATE2` non-empty return exceptional halt, and end-of-transaction commit replacing an `EIP-7702` `0xef0100 || target` delegation indicator with regular `source.codeHash`.
- Prove that once committed to a template whose runtime contains no `SETCODEFROM`, **both** `EIP-3607` ECDSA transaction origination **and** subsequent `EIP-7702` authorization-list re-delegation are permanently impossible (even for a quantum adversary holding the original `secp256k1` private key).

### 3. `[Target]` `EthLib` `leanSPHINCS` (`Sphincs/Verify.lean` + `Sphincs/Address.lean`) `515`-Permutation & `ADRS` Tweak-Injectivity Conformance
Pinned upstream sources: `EthLib@212d502f` `EthLib/Cryptography/Sphincs/{Constants,Address,TweakableHash,Fors,Ots,Verify,Serialization}.lean` (cited normatively by `EIP-8504`).
- Transcribe `EthLib`'s concrete 32-byte `ADRS` eight-`UInt32` address layout and `verifyWith` hash-call schedule.
- Prove **(a)** strict `ADRS` domain-separation injectivity across all hash roles (`H_msg`, `FORS`, `WOTS+C`, and hypertree `fold` steps across `.bottom`, `.middle`, `.top`), **(b)** canonical `Signature` byte-serialization bijection, and **(c)** exact conformance to `Verify.lean`'s constant **`515`-permutation `Keccak-f[1600]` verification bound**.

### 4. `[Target]` Multi-Stage Sub-Verifier Duplex Composition & Grinding Conformance (`Transcript.lean` + `Rom/Encoding.lean`, importing `pr-7` / `pr-9`)
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/Verifier/Transcript.lean` (`Sponge`, `absorb`, `squeeze`, `absorbNonce`, `VerifierProgram.run`) and `LeanVM/Protocol/Compile/Rom/Encoding.lean` (`lanesEquiv`, `duplexOf`).
- Importing `pr-7` (`GoalT1`) or `pr-9` (`GoalT3`), lift single-list `trace π sp ops` conformance to **sequential composition of multi-stage verifier programs** (`ops₁ ++ ops₂`: commitment absorption $\to$ folding challenge squeeze $\to$ PoW `grind` + `sample` check $\to$ OOD evaluation absorption, as executed in `WHIR` / Keccak GKR).
- Exhibit the concrete cross-stage splice counterexample at `pending.length = 4` where `normalize 0 false (ops₁ ++ ops₂) ≠ normalize 0 false ops₁ ++ normalize 0 false ops₂`, and prove that inserting a mandatory stage-separator `.grind` + `.sample` barrier restores strict compositional injectivity.

### 5. `[Target]` `leanVM` Proof Wire-Format Prefix-Freeness & Non-Malleability Conformance (`Wire/Spec.lean` + `Wire/OneEncoding.lean`)
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/Verifier/Wire/Spec.lean` and `LeanVM/Protocol/Verifier/Wire/OneEncoding.lean`.
- Formalize concrete byte serialization and streaming parser combinators (`u32LE`, `u64LE`, `KoalaBear` `< p` canonical limb decoding, sumcheck polynomial vectors, and deduplicated Merkle multiproofs) matching `leanVM`'s wire layout, proving streaming prefix-freeness and strict byte-level non-malleability (`parse bytes = some (x, []) → serialize x = bytes`).

### 6. `[Frontier]` `leanVM` `LeanVmGuest.lean` ↔ `EIP-8288` `dependencies(block)` Compatibility & Post-Quantum PeerDAS (`EIP-8479`) Bridge
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/{LeanVmGuest,LeanVmGuestBatching}.lean`, `ethereum/EIPs` `EIPS/eip-8288.md`, PR [`#12604`](https://github.com/ethereum/EIPs/pull/12604) (`EIP-8479` Post-Quantum PeerDAS), and `EthLib@212d502f` `EthLib/Consensus/DataAvailability/{Blob,Column,Sampling}.lean`.
- Building on [`pr-17`](https://github.com/MuncleUscles/verified-ethereum/pull/17) (recursive `NodeStatement` leaf-binding), formalize the exact relation between `leanVM`'s `claimListPreimage` (`pubkey || message` list concatenation) and `EIP-8288`'s `deduplicate_and_sort` `(scheme, data_hash, pk)` table — exhibiting concrete divergences where they differ and proving a collision-complete canonical adapter!
- Or formalize `EIP-8479`'s 128-column Keccak-256 Merkle variable-size blobs (`2 KiB..512 KiB`) + `LEANSTARK_SCHEME (0x11)` Reed–Solomon consistency claims and prove soundness of L1 rollup blob-opening verification replacing the `0x0a` KZG point-evaluation precompile.

---

---

## 1. What Upstream Already Proves (Do Not Re-Submit as Open)

At commit `d3228718029c792de015f75f469624ba2ac8f080` (MIT OR Apache-2.0, Copyright (c) 2026 leanEthereum), `leanVM/formal/` compiles with zero `sorry` and zero custom axioms (`propext`, `Classical.choice`, `Quot.sound` only) and already establishes:

- **SNARK & guest soundness/completeness** (`Statement/Theorems.lean`, `Statement/Corollaries.lean`): `leanVmKnowledgeSoundness`, `leanVmCompleteness`, `guestKnowledgeSoundness`, `guestExecutionComplete`, `batchingSound`, and one-step `AggregateSound` in the classical random-permutation model.
- **Single-block duplex round trip** (`LeanVM/Protocol/Compile/Rom/Encoding.lean`): `parsePending_duplexOf` proves `parsePending (duplexOf c ps) = ps` for a single valid pending block (`ps.length ≤ 4` with tags `1` or `4`).
- **Wire & claim serialization** (`Wire/Spec.lean`, `Wire/OneEncoding.lean`, `Guest/Binding.lean`): proof encoding `roundTrip` and `oneEncoding` (non-malleability), `wordBytes_injective`, `digestBytes_injective`, `claimBytes_inj`, and `digest_binds : StatementDigestBinds` (with an explicit equal-point-length premise).
- **Keccak-f[1600] bijectivity** (`ethereum/EthLib` `Cryptography/Proofs/Hash/Keccak/Permutation.lean`): `keccakF_bijective`.
- **Active upstream PRs**: Rust/assembly verification via `hax`, Aeneas, and machine-code proofs (PRs `#893`, `#632`, `#837`, `#960`, `#990`, `#878`), tree-wide classical error accounting (`BatchKnowledgeSound` in draft PR `#916`), and quantum random-permutation sponge bounds (draft PR `#760`).

Contributions that merely restate or repackage existing upstream theorems without substantive new results or honest provenance will not earn discovery credit.

---

## 2. Shared Definitions & Baseline Bundle (`D3`)

All formal goals on this track are defined in the verified version-2 bundle:

- **Artifact**: `research/artifacts/leanvm-transcript-digest-goals.json`
- **Bundle SHA-256**: `e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552`
- **Season 1 anchor contribution ID**: `pr-2-b0b657901e70-02639dd4c2b8` ([PR #2](https://github.com/MuncleUscles/verified-ethereum/pull/2))
- **Selected Theorem**: `VE.result : VE.GoalS1`

### What `D3` Restates and Abstracts

1. **Carrier representation**: Upstream `KeccakState := Vector UInt64 25`, `Keccak.lane`, and `Digest256 := Vector UInt64 4` are copied verbatim (`Statement/Keccak.lean` L47, L51, L89). Extension-field elements `E = GF(2^128)` are carried as their two 64-bit lanes `E := UInt64 × UInt64`, justified for all byte- and lane-level operations by upstream's bijection `lanesEquiv` (`Rom/Encoding.lean` L372); field arithmetic (`+`, `*`) is omitted.
2. **Duplex sponge (`Statement/Verifier/Transcript.lean` L38–95)**: `dsObserve := 1`, `dsPowNonce := 4`, `rateScalars := 4`, `Sponge`, `pendingLanes`, `duplexInput`, `challengeOf`, `seedInput`, and monadic operations `duplex`, `absorb`, `squeeze`, `absorbNonce`.
3. **Run trace model**: `Op` (`.observe x`, `.grind nonce`, `.sample`) models the three sponge interactions of `VerifierProgram.run` (`Transcript.lean` L261–290), rejecting absorptions while a grind challenge `ground = some _` waits. `trace π sp ops` records the ordered list of permutation inputs `qs : List KeccakState` and final `Option Sponge`.
4. **Public-input digest (`Statement/LeanVmGuest.lean` L57–113, L246–265)**: `wordBytes`, `digestBytes`, `littleEndianBytes`, `eBytes`, `Key`, `Claim`, `claimBytes`, `claimListPreimage`, `BytecodeClaim.toWords`, `NodeClaims`, `NodeStatement`, `statementPreimage`, `statementDigest`, `collisionCandidates`, `Collides`, and `StatementDigestBinds` parameterized over an arbitrary hash `H : List UInt8 → Digest256`.

### Warm-Up / Calibration Step — Already Cleared in `D3`

The launch bundle `D3` already clears the **Warm-up** calibration tier upfront so open milestones focus on substantive multi-block transcript invariants:

- **`VE.result : VE.GoalS1` (`Warm-up — Proved in D3`, Strengthened `NodeStatement` Digest Binding)**: Proves `StatementDigestBinds` for every hash `H : List UInt8 → Digest256` **without** upstream's redundant hypothesis `statement.deferredClaim.bytecodePoint.length = statement'.deferredClaim.bytecodePoint.length` (`LeanVmGuest.lean` L259–265), using only `propext` and `Quot.sound`. Because `BytecodeClaim.toWords c = c.bytecodePoint ++ [c.bytecodeValue]` gives `statementPreimage` exact length `128 + 16 * (length + 1)` bytes, unequal point lengths force unequal `statementPreimage`s (which are already collision candidate 1 under equal digests), while equal preimages force equal lengths.
- **`VE.not_goalT2 : ¬ VE.GoalT2` (`Warm-up — Proved in D3`, Naive Operation-Injectivity Refutation)**: Proves via an explicit length-5 vs length-6 witness at the 4-scalar rate boundary (`[.observe z, .observe z, .observe z, .observe z, .observe z]` vs inserting `.sample` before the fifth `.observe z`) that permutation inputs plus final sponge state do **not** uniquely determine raw operation sequences (`leanVM` issue `#529`, PR `#774`).
- **`VE.seed_not_separated` & Sanity Lemmas (`Warm-up — Proved in D3`, Syntactic Input-Overlap Witness)**: `VE.seed_not_separated` exhibits a syntactic input-overlap witness (`seedInput iv publicInput = duplexInput sp` for a zero-capacity sponge `sp`, showing separation between seed and duplex permutation inputs relies on capacity lanes rather than syntax), alongside `VE.boundary`, `VE.trace_accepts`, and `VE.trace_rejects`.

---

## 3. Goal Tiers & Open Formal Goals (`Warm-up` · `Target` · `Frontier`)

| Tier | Goal / Scope | Status | Summary |
|---|---|---|---|
| **Warm-up** | `VE.GoalS1`, `¬ VE.GoalT2`, `VE.seed_not_separated` | **Cleared in `D3`** | `StatementDigestBinds` without redundant point-length premise; `¬ VE.GoalT2` rate-boundary refutation; `VE.seed_not_separated` syntactic input-overlap witness. |
| **Target (Formalization)** | `VE.GoalT1` | **Cleared in [`pr-7`](https://github.com/MuncleUscles/verified-ethereum/pull/7)** (`pr-7-65b86820a05a-1d983952c5d2`) | Multi-chunk absorbed-stream recovery (`absorbed ops = qs.flatMap parsePending ++ sp.pending`) across arbitrary accepted duplex runs. |
| **Target (Formalization)** | `VE.GoalT3` | **Cleared in [`pr-9`](https://github.com/MuncleUscles/verified-ethereum/pull/9)** | Exact bidirectional characterization of multi-chunk duplex operation ambiguity via `normalize 0 false`. |
| **Frontier (Policy `v7`)** | WHIR / multilinear PCS & guest execution | **Next Horizon** | Full `GF(2^128)` sumcheck/WHIR soundness and end-to-end guest execution & recursion proofs once `ethereum/EthLib` baseline imports land. |

Each open goal below is a closed `Prop` defined and exported in `D3` (`B_e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552.VE`). Either a machine-checked proof (`GoalTX`) or a machine-checked refutation (`¬ GoalTX`) is a valid closure.

### Goal 1 — `VE.GoalT1` · **Target (Open Formalization)**: Permutation Inputs + Final Waiting Queue Determine the Absorbed Stream

```lean
def GoalT1 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops : List Op)
    (qs : List KeccakState) (sp : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    absorbed ops = qs.flatMap parsePending ++ sp.pending
```

- **Tier**: **Target (Open Formalization)**
- **Meaning**: Across any accepted whole-transcript run from seed `⟨s0, [], none⟩`, concatenating `parsePending` over all permutation inputs `qs` with the remaining final queue `sp.pending` recovers the exact sequence of absorbed `(scalar, tag)` pairs. This lifts upstream's single-block `parsePending_duplexOf` to arbitrary multi-block runs with interleaving `.observe`, `.grind`, and `.sample` steps.
- **What closing requires**: Expected true, but non-trivial to formalize cleanly: a closer must re-prove the 4-slot lane round trip (`duplexInput` → `parsePending`) in Mathlib-only Lean without `bv_decide`/`native_decide`, and thread inductive invariants (`sp.pending.length ≤ 4`, nonzero tags in `{1, 4}`, and `ground` state transitions) across `leanVM`'s multi-chunk duplex operations (`absorb`, `squeeze`, `absorbNonce`, `step`, `runOps`) within the 30,000-byte source cap and 6-checker verification envelope.

### Goal 2 — `VE.GoalT3` · **Target (Open Formalization)**: Exact Characterization of Duplex Operation Ambiguity

```lean
def GoalT3 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops ops' : List Op)
    (qs qs' : List KeccakState) (sp sp' : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    trace π ⟨s0, [], none⟩ ops' = (qs', some sp') →
    ((qs = qs' ∧ sp = sp') ↔ normalize 0 false ops = normalize 0 false ops')
```

- **Tier**: **Target (Open Formalization)**
- **Meaning**: Two accepted runs from the same seed yield identical permutation-input traces and identical final sponge states **if and only if** their operation sequences have the same normal form under `normalize 0 false`, which deletes every `.sample` taken when `pending.length = 4`, `ground = none`, and the next operation absorbs. This turns finite brute-force checks up to length 11 (`leanVM` issue `#529`) into an all-lengths equivalence theorem (or refutes `normalize` if an edge case was missed).
- **What closing requires**: Expected true (least trivial invariant on the track). Proving `GoalT3` requires coupling a multi-chunk transcript decoder with a bidirectional simulation invariant linking `normalize`'s `(n, g)` state machine (`n` waiting scalars, `g` pending grind challenge, one-step lookahead `ops.head?.map Op.absorbs`) to `trace` (`runOps` / `step` / `absorb` / `squeeze` / `absorbNonce`) across all block boundaries within the 30,000-byte / 6-checker limits.

---

## 4. Non-Formal Research Note Directions

Written research notes (`research/notes/<slug>.md`, capped at 30 points, `verification: "not-formal"`) are evaluated on precision, concrete citations, and auditability:

1. **Auditing the "62-bit QROM soundness" parameter gap**: Upstream `README.md` cites "125-bit ROM (62-bit QROM) soundness" while `LIMITATIONS.md` states "Classical adversaries only, no quantum security". Document the exact published QROM multi-round Fiat–Shamir and quantum sponge indifferentiability bounds (relating to upstream draft PR `#760`), identify sensitivity to leading constants at $Q = 2^{62}$, and isolate which bound is the concrete bottleneck at deployed parameters.
2. **EIP-8288 vs `leanVM` public-input encoding audit**: Draft EIP-8288 states that header and aggregation circuit share `DEPS_HASH`, yet pinned `eip-8288.md` and `leanVM` `LeanVmGuest.lean` currently diverge on hash choice (`TBD` / BLAKE2s / BLAKE3 vs Keccak-256), per-claim field order (`data_hash || vk_hash` vs `pubkey || message`), sorting invariants, and outer statement layout. Maintain a dated, line-cited compatibility matrix as both specs evolve.

---

## 5. How to Build & Verify a Closure

### Toolchain & Policy Pins (`Policy v7` · `ResearchV6`)

- **Track policy**: `.open-math/open-policy.json` (version `7`, SHA-256 `897e6fc105cd4187dc981d79d670cecb2de2982fd238c380297e7de986128698`)
- **Protocol commit**: [`protocol.commit`](.open-math/open.json) (`ResearchV6` with paged `ResearchV5` inheritance)
- **Lean toolchain**: `lean4:4.36.0` (commit `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`)
- **Mathlib**: `leanprover-community/mathlib4` @ `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- **Reviewed `Policy v7` upstream libraries (`8`)**:
  - `EthLib`: `ethereum/EthLib` @ `7e6e4b9152463e04e21d1597bcfcd17cd3ca823c`
  - `LeanVM`: `leanEthereum/leanVM` @ `b813e6792f81be77b6b6bef8baae539a0426fe48`
  - `CompPoly`: `Verified-zkEVM/CompPoly` @ `afb9b1363984a70f10e24bd597f6ff40ebc8afbb`
  - `VCVio`: `Verified-zkEVM/VCVio` @ `de1c84d6a948a3f7f6b379d94dd4358904188b34`
  - `QuantumFoundations`: `lean-crypto-foundations/QuantumFoundations` @ `5ecbeec205ce3e9e4a5b7cb900c181884856ba19`
  - `PolyFun`: `Verified-zkEVM/PolyFun` @ `7f64d8b21a0e52d5f84b1a9477e9e65e44edf429`
  - `OptimalOTS`: `leanEthereum/ots.golf-dev` @ `8b140a99afa5b3e0bc785ab202c7b0a9c1f7fe7c`
  - `RiscvZkvm`: `Verified-zkEVM/riscv-zkvm` @ `b878729f3e58629819283635240d021b5f6c21ac`
- **Allowed axioms**: `propext`, `Classical.choice`, `Quot.sound` (`sorry`, `native_decide`, and `bv_decide` are rejected)
- **Proof checkers (five independent implementations plus `leanchecker-paranoid`)**: `leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron` (`serialized-kernels-v1`)

### Referencing the Credited Transcript Bundle to Close `GoalT3`

> **Important GenVM storage note:** Import credited `GoalT1` bundle **`pr-7-65b86820a05a-1d983952c5d2`** (`bundle_hash` `bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e`, stored record `< 45.2 KB`) rather than `pr-2-b0b657901e70-02639dd4c2b8` (`49.9 KB`, which triggers a `py-genlayer` WASM `JSONDecodeError` at char 46,048 when loaded twice in `register()`).

1. Declare `"id": "pr-7-65b86820a05a-1d983952c5d2"` and `"bundle_hash": "bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e"` in your artifact's `dependencies` array, and include `"pr-7-65b86820a05a-1d983952c5d2"` in your submission record's `dependencies` array.
2. State your selected theorem directly against `pr-7`'s exported `GoalT3` constant: `_root_.B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.GoalT3` (or `¬ ...`), which renders in under 200 bytes with zero inline definitions.
3. **Mandatory direct dependency proof use**: Keep `pr-7`'s selected theorem (`VE.result : VE.GoalT1`) inside your proof term:
   ```lean
   theorem result : _root_.B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.GoalT3 :=
     And.left ⟨goalT3_proof, _root_.B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.result⟩
   ```

### Paste-Ready `claim` Templates for `GoalT1` and `GoalT3` Closers (`< 2,400` chars each)

Because a closure's `formal_statement` renders as the bare constant `theorem : B_e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552.VE.GoalTX` (with 0 inline definitions) and the adjudication payload truncates prior `claim`s to 800 characters, **paste the matching `< 2,400`-character verbatim specification block below into your submission record's `claim` field** (replacing `<PROVES_OR_REFUTES>` and `pr-2-b0b657901e70-02639dd4c2b8`, followed by your concise proof summary) so reviewers have complete self-contained context:

#### `GoalT1` Closer `claim` Template (2310 chars)

```text
Theorem `result` <PROVES_OR_REFUTES> `B_e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552.VE.GoalT1` from credited `pr-7-65b86820a05a-1d983952c5d2` (`leanVM@d3228718` Mathlib restatement: `KeccakState := Vector UInt64 25`, `E := UInt64 × UInt64`, `dsObserve := 1`, `dsPowNonce := 4`, `rateScalars := 4`, `absorb`/`squeeze`/`absorbNonce` per `Transcript.lean`; not Rust or consensus security):
structure Sponge where
  state : KeccakState
  pending : List (E × ℕ)
  ground : Option E := none
inductive Op where
  | observe (x : E)
  | grind (nonce : E)
  | sample
  deriving DecidableEq
abbrev Logged := StateT (List KeccakState) Id
def logged (π : KeccakState → KeccakState) (x : KeccakState) : Logged KeccakState :=
  modifyGet fun log ↦ (π x, log ++ [x])
def step (π : KeccakState → KeccakState) (sp : Sponge) : Op → Logged (Option Sponge)
  | .observe x =>
    match sp.ground with
    | none => some <$> absorb (logged π) sp x dsObserve
    | some _ => pure none
  | .grind n =>
    match sp.ground with
    | none => (fun r ↦ some r.2) <$> absorbNonce (logged π) sp n
    | some _ => pure none
  | .sample => (fun r ↦ some r.2) <$> squeeze (logged π) sp
def runOps (π : KeccakState → KeccakState) : Sponge → List Op → Logged (Option Sponge)
  | sp, [] => pure (some sp)
  | sp, op :: ops => do
    match ← step π sp op with
    | some sp' => runOps π sp' ops
    | none => pure none
def trace (π : KeccakState → KeccakState) (sp : Sponge) (ops : List Op) :
    List KeccakState × Option Sponge :=
  let r := Id.run ((runOps π sp ops).run [])
  (r.2, r.1)
def absorbed : List Op → List (E × ℕ)
  | [] => []
  | .observe x :: ops => (x, dsObserve) :: absorbed ops
  | .grind n :: ops => (n, dsPowNonce) :: absorbed ops
  | .sample :: ops => absorbed ops
def slotE (t : KeccakState) (i : ℕ) : E := (Keccak.lane t (4 * i), Keccak.lane t (4 * i + 1))
def slotTag (t : KeccakState) (i : ℕ) : UInt64 := Keccak.lane t (4 * i + 3)
def parsePending (t : KeccakState) : List (E × ℕ) :=
  ((List.range 4).takeWhile fun i ↦ slotTag t i ≠ 0).map fun i ↦ (slotE t i, (slotTag t i).toNat)
def GoalT1 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops : List Op)
    (qs : List KeccakState) (sp : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    absorbed ops = qs.flatMap parsePending ++ sp.pending
```

#### `GoalT3` Closer `claim` Template (2369 chars)

```text
Theorem `result` <PROVES_OR_REFUTES> `B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.GoalT3` from credited `pr-7-65b86820a05a-1d983952c5d2` (`leanVM@d3228718` Mathlib restatement: `KeccakState := Vector UInt64 25`, `E := UInt64 × UInt64`, `dsObserve := 1`, `dsPowNonce := 4`, `rateScalars := 4`, `absorb`/`squeeze`/`absorbNonce` per `Transcript.lean`; not Rust or consensus security):
structure Sponge where
  state : KeccakState
  pending : List (E × ℕ)
  ground : Option E := none
inductive Op where
  | observe (x : E)
  | grind (nonce : E)
  | sample
  deriving DecidableEq
abbrev Logged := StateT (List KeccakState) Id
def logged (π : KeccakState → KeccakState) (x : KeccakState) : Logged KeccakState :=
  modifyGet fun log ↦ (π x, log ++ [x])
def step (π : KeccakState → KeccakState) (sp : Sponge) : Op → Logged (Option Sponge)
  | .observe x =>
    match sp.ground with
    | none => some <$> absorb (logged π) sp x dsObserve
    | some _ => pure none
  | .grind n =>
    match sp.ground with
    | none => (fun r ↦ some r.2) <$> absorbNonce (logged π) sp n
    | some _ => pure none
  | .sample => (fun r ↦ some r.2) <$> squeeze (logged π) sp
def runOps (π : KeccakState → KeccakState) : Sponge → List Op → Logged (Option Sponge)
  | sp, [] => pure (some sp)
  | sp, op :: ops => do
    match ← step π sp op with
    | some sp' => runOps π sp' ops
    | none => pure none
def trace (π : KeccakState → KeccakState) (sp : Sponge) (ops : List Op) :
    List KeccakState × Option Sponge :=
  let r := Id.run ((runOps π sp ops).run [])
  (r.2, r.1)
def Op.absorbs : Op → Bool
  | .observe _ => true
  | .grind _ => true
  | .sample => false
def normalize : ℕ → Bool → List Op → List Op
  | _, _, [] => []
  | n, _, .observe x :: ops => .observe x :: normalize (if n = 4 then 1 else n + 1) false ops
  | _, _, .grind x :: ops => .grind x :: normalize 0 true ops
  | n, g, .sample :: ops =>
    if g = false ∧ n = 4 ∧ ops.head?.map Op.absorbs = some true then normalize 0 false ops
    else .sample :: normalize (if g then n else 0) false ops
def GoalT3 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops ops' : List Op)
    (qs qs' : List KeccakState) (sp sp' : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    trace π ⟨s0, [], none⟩ ops' = (qs', some sp') →
    ((qs = qs' ∧ sp = sp') ↔ normalize 0 false ops = normalize 0 false ops')
```

---

## 6. Frontier (`Policy v7` Direct `EthLib` + `LeanVM` + `CompPoly` + `VCVio` Formalization)

With the 8-library `Policy v7` verifier image live on `verified-ethereum`, extension-field arithmetic over $E = \mathrm{GF}(2^{128})$, probabilistic random-permutation oracle experiments (`VCVio` / `QuantumFoundations`), binary-field polynomial commitment machinery (`CompPoly` / `PolyFun`), and upstream `EthLib.*` + `LeanVM.*` (`Statement.*`) modules can be imported directly:

- **WHIR / multilinear PCS & sumcheck soundness**: Mechanized soundness reductions and parameter-tightness theorems over concrete binary-field arithmetic ($\mathrm{GF}(2^{64})$ / $\mathrm{GF}(2^{128})$) rather than lane-only carriers.
- **End-to-end guest execution & multi-level recursion**: Instantiating `LeanVM.Node.NodeRelation`, `Aggregation.Scheme` correctness/unforgeability, and compositional recursion soundness across aggregation trees directly against `EthLib@7e6e4b9152` and `LeanVM@b813e679`.

## License

New contributions submitted on or after `requireLicense: true` are prospectively licensed under **`CC0-1.0 OR MIT OR Apache-2.0`** (set `"license": "CC0-1.0 OR MIT OR Apache-2.0"` in `attribution`, populated automatically by `pnp init` / `pnp ratchet-init`, and `SPDX-License-Identifier: CC0-1.0 OR MIT OR Apache-2.0` in source files — see [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`LICENSE`](LICENSE)). Historical pre-cutoff submissions retain their prior license unless authors explicitly opt in; identify any third-party material and retain its attribution.
