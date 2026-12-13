# What a QROM soundness claim for the pinned leanVM duplex still needs: round count, quantum grinding, and extraction

This note continues the credited audit in [pr-26](https://github.com/MuncleUscles/verified-ethereum/pull/26). pr-26 evaluated the pinned classical bound, derived the exact one-call conditional law for the lane-2 grind, and tested the generic multi-round Fiat-Shamir bound only at the hypothetical round count $n = 1$, leaving open the quantum query interface and proof extraction. This note counts the deployed rounds, evaluates both generic bounds and quantum grinding at the deployed parameters, specifies the quantum query interface, and reports what the upstream quantum draft has since found. It does not repeat pr-26's sponge-factor evaluation or its conditional grind law.

## 1. The pinned claim

The [leanVM README at d3228718](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/README.md#L42-L54) cites "125-bit ROM (62-bit QROM) soundness", while [LIMITATIONS.md](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/LIMITATIONS.md#L3-L17) states "Classical adversaries only, no quantum security". The pinned classical theorem ([LeanVm.lean, lines 83-135](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/LeanVm.lean#L83-L135)) logs classical queries to an ideal permutation and its inverse, and its straight-line extractor reads that log and the accepted proof to recover a valid execution. For $Q$ queries, $B(Q) = (Q+2^{14})2^{-125} + 5(Q+2^{14})^2 2^{-256}$, which at $Q = 2^{62}$ is $2^{-63}(1+2^{-48}) + 5\cdot 2^{-132}(1+2^{-48})^2$ (pr-26).

## 2. The deployed round count: $n \ge 94$ verifier challenges

The smallest admissible proof uses $\mu = 16$ and rate exponent $1$. Its WHIR ladder is $[(6,1),(4,4),(4,7)]$ with query counts $[230, 60, 42]$ ([LeanVmVerifier.lean](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/LeanVmVerifier.lean#L89-L135)). Counting `sampleChallenge` draws in [Whir.lean](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Whir.lean) (each is one $E$ element, so $|C| = 2^{128}$); grinds are prover-chosen nonces, counted separately. Verifier challenges and PoW grinds in the WHIR PCS part:

- Level 0 (fold 6, rate 1, 230 queries): 44 challenges (12 fold + 10 OOD + 21 query + 1 $\lambda$), 8 grinds.
- Level 1 (fold 4, rate 4, 60 queries): 20 challenges (8 + 6 + 5 + 1), 6 grinds.
- Level 2, final (fold 4, rate 7, 42 queries): 13 challenges (8 + 3 + 2 sumcheck), 5 grinds.
- `readOod` (stack): 16 challenges, 1 grind. Batch $\lambda$: 1 challenge, 0 grinds.
- **Total: 94 challenges, 20 grinds.**

In `sampleQueries` one challenge yields up to $128 / \mathrm{depth}$ positions: level 0 needs $\lceil 230 / 11 \rceil = 21$ at depth $11$, level 1 needs $\lceil 60 / 12 \rceil = 5$ at depth $10$, the final level needs $\lceil 42 / 14 \rceil = 3$ at depth $9$. The final sumcheck draws $\mu = 2$ challenges ([Bus.lean](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Bus.lean#L48-L57)); its round grinds are $0$-bit. Deployed grind bits: query $17$, fold $7$, OOD $15$, batch $13$. This is a lower bound: the full verifier adds further challenges (guest sumcheck, bus GKR, Keccak GKR, ring switch, LeanDA).

## 3. The Don-Fehr-Majenz bound is vacuous at $n \ge 94$, and at every $n \ge 1$

[Don, Fehr and Majenz, Corollary 13](https://arxiv.org/pdf/2003.05207#page=12) gives, for a public-coin protocol with $n$ verifier challenges, challenge space $C$, and interactive error $\epsilon_{\mathrm{IP}}$ (verified against the paper):

$$ \epsilon_{\mathrm{FS}} \le (2q+n+1)^{2n}\left(\frac{\epsilon_{\mathrm{IP}}}{n!}+\frac{1}{|C|}\right). $$

At $q = 2^{62}$, $|C| = 2^{128}$, $\epsilon_{\mathrm{IP}} = 2^{-125}$: $n = 1$ gives about $2.25$ (pr-26); $n = 2$ gives about $2^{124}$; $n = 94$ gives about $2^{11716}$ (since $(2q+n+1)^{2n} \approx 2^{11844}$; the $\epsilon_{\mathrm{IP}}/n!$ term is about $2^{11234}$). The $1/|C|$ term alone exceeds $1$ for every $n \ge 2$, and at $n = 1$ the $\epsilon_{\mathrm{IP}}$ term already exceeds $1$. So the bound is vacuous for every $n \ge 1$ at the claimed budget. The tightness claim does not rescue it: the loss is tight only up to a factor depending on the round count, constant for constant-round protocols, and a $94$-round duplex is not one (Section 4).

## 4. A second route, same verdict

[Attema, Fehr and Klooß (TCC 2022)](https://iacr.org/archive/tcc2022/137470021/137470021.pdf) show the Fiat-Shamir loss for a $(2\mu+1)$-move protocol is in general approximately $Q^{\mu} \cdot \epsilon$. With $\mu \approx 94$ and $Q = 2^{62}$, that is $2^{5828} \cdot 2^{-125} = 2^{5703}$: vacuous by the same order of magnitude, through an independent argument. Their positive result is the concrete open question this note leaves: for $(k_1, \dots, k_\mu)$-special-sound protocols, the knowledge error degrades linearly in $Q$ instead of as $Q^\mu$. The verifier's components have special-soundness-like structure individually, but none exists for the composed duplex with its state-dependent challenges and grind gates. If it held, the loss could be linear in $Q$; without it, both generic routes fail.

## 5. Quantum grinding is not the bottleneck

A $b$-bit grind gate is unstructured search: Grover's algorithm passes it in $\Theta(2^{b/2})$ queries (optimal, BBBV 1997). The largest deployed grind is $17$ bits, so one gate costs at most about $2^{8.5} \approx 362$ queries (classically $2^b$). Passing all $20$ WHIR grinds costs at most about $20 \cdot 2^{8.5} \approx 2^{13}$ queries, negligible against $Q = 2^{62}$. The gates are passable essentially for free. Scaling estimate (not a theorem): inflating each round's $2^{-125}$ error by the full Grover factor $2^{b/2}$ degrades the classical leading term $2^{-63}$ only to about $2^{-54.5}$ (cf. the $52$-$59$ bit signature bounds, Section 7). Grinding costs at most $8.5$ bits per message; the Fiat-Shamir factor costs about $11{,}716$ bits.

## 6. The quantum query interface, specified

A QROM knowledge-soundness theorem must define all of the following; the classical extractor reads a query log, and none has a quantum counterpart here.

1. **The oracle.** The quantum random-permutation model: $\varphi$ and $\varphi^{-1}$ callable on superpositions, $\varphi$ uniform (formalized in [PR #760](https://github.com/leanEthereum/leanVM/pull/760), `Quantum.Model`). The pinned oracle is Keccak-f[1600], a permutation, not a random function.
2. **Recording.** Zhandry's compressed oracle (Crypto 2019) records queries to a random function; for random permutations, the compressed permutation oracle's soundness remains a conjecture (Unruh, Asiacrypt 2023). No proven recording technique exists for the pinned oracle.
3. **The shared output.** Each grind-and-sample step produces one permutation output whose lane $2$ is the proof-of-work check and whose lanes $0$-$1$ are the challenge ([Transcript.lean](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L38-L95)), so one query entangles the challenge with its own gate.
4. **The seeded overwrite initialization.** The IV and public input sit in lanes $0$-$7$ with the rest zeroed before the first permutation ([Transcript.lean, lines 58-67](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L58-L67)), not a separately seeded capacity as in Chiesa-Orrù (ePrint 2025/536, Sections 1.3 and 3.3, where superposition-query security is open).
5. **Multi-round extraction.** [Don, Fehr, Majenz and Schaffner (Eurocrypt 2022)](https://arxiv.org/abs/2103.03085) prove online extractability for commit-and-open $\Sigma$-protocols (one challenge) and the Fujisaki-Okamoto transform. No analogue exists for a $94$-plus-round duplex; superposition queries cannot be read as a classical log.
6. **Query accounting.** The classical bound charges per query. A quantum bound must charge per superposition query and account for the recorded database (conjectural, item 2) and the verifier's own calls.

## 7. Update since pr-26: what the draft formalization found

PR #760 (draft, branch `kw/qrpm`) has moved since pr-26. Its `formal/quantum/README.md` reports the quantum sponge collision and preimage bounds now formalized in Lean with explicit constants (`qrpm_sponge_collision_le`, `qrpm_sponge_preimage_le`, following ACMT ePrint 2025/731, Sections 5-6). But the indifferentiability route is paused on a broken lemma: Lemma 7.6 is false as stated (the commutator approaches $\sqrt{2}$ on good states) and Theorem 7.10's proof does not hold, although its statement is not refuted. Lemma 3.12 also charges the challenger's own Keccak calls (up to $2^{65}$) to the distinguisher. A candidate repair map $W$ is not an isometry, and its $h$-port bound fails. The dependency pr-26 flagged as "unresolved" is now known to rest on a false lemma.

The signature schemes the VM aggregates are proved in the QRPM: leanXMSS about $q^2/2^{118.4}$ (about $59$ quantum bits) and leanSPHINCS about $q^2/2^{103.7}$ (about $52$ quantum bits) at large $q$; in the QROM about $q^2/2^{123.7}$ and $q^2/2^{122.9}$. The sequential QROM bound exceeds $1$ from $q = 2^{62}$ for leanXMSS. These are SUF-CMA forgery bounds, not VM knowledge-soundness bounds, but the components sit below $62$ bits quantumly, a concrete tension with the VM's claimed figure.

## 8. Bottleneck ranking and what would close the gap

| Gap | Scale at deployed parameters | Status |
| --- | --- | --- |
| Multi-round Fiat-Shamir factor (DFM19) | Vacuous by about $2^{11716}$ at $n = 94$ | Binding |
| Sponge indifferentiability (ACMT Thm 7.22) | Second factor vacuous ($2^{115}$ at $d = 576$, pr-26); key lemma false (PR #760) | Binding |
| Quantum extraction | No theorem for the multi-round duplex; recording foundation conjectural | Binding, fundamental |
| Quantum grinding | Bounded loss, at most $2^{8.5}$ per message | Not binding |

No current theorem supports "62-bit QROM" for the pinned verifier: the classical bound is exact, and every published quantum transfer is vacuous or missing at the deployed parameters. What would close the gap: (a) special-soundness analysis of the deployed verifier; (b) compressed-permutation-oracle recording for the duplex; (c) multi-round online extraction beyond $\Sigma$-protocols; (d) repair of the indifferentiability route, or a direct QRPM proof; (e) quantum query accounting for the initialization and shared output.

## 9. Scope and provenance

**Original:** the $n \ge 94$ round count and the $20$-grind count; the Don-Fehr-Majenz evaluation at $n = 94$ and the proof that it is vacuous for every $n \ge 1$; the Attema-Fehr-Klooß check and the special-soundness question; the quantum grinding evaluation; the six-part interface specification; the bottleneck ranking; the PR #760 update. **Background:** pr-26 and the published theorems cited in Sections 3-7; the pinned leanVM verifier code; the draft PR #760 formalization.

**Not verified here:** the Don-Fehr-Majenz bound was re-verified against the paper itself (arXiv:2003.05207, Corollary 13). No Lean proofs were attempted (no Docker on this machine). The round count is a lower bound covering the WHIR PCS part only. The grinding figures are scaling estimates, not theorems. The PR #760 findings are as reported by that draft's authors, not independently re-checked. The prior-art search covered the track's research PRs and credited ledger, the pinned leanVM verifier, the upstream quantum draft, and the cited papers.
