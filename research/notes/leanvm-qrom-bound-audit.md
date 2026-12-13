# What the pinned leanVM soundness bound establishes at 2^62 queries

This note evaluates the 125-bit ROM and 62-bit QROM soundness figures in the [leanVM README at d3228718](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/README.md#L42-L54). It records the theorem's exact query budget, gives a finite-population estimate for the verifier's proof-of-work challenge, and checks the applicability and numerical scale of two published quantum reductions. Each calculation retains the assumptions of its source model.

## The pinned classical theorem

[Statement/LeanVm.lean, lines 83–135](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/LeanVm.lean#L83-L135) logs classical queries to an ideal permutation and its inverse. The straight-line extractor reads this log and the accepted proof, and must recover a valid execution on the public input. For Q adversary queries the stated upper bound is

$$ B(Q) = (Q+2^{14})2^{-125} + 5(Q+2^{14})^2 2^{-256}. $$

With Q = 2^62 and x = Q + 2^14 = 2^62(1 + 2^-48), this is exactly

$$ 2^{-63}(1+2^{-48}) + 5\cdot2^{-132}(1+2^{-48})^2. $$

The first term dominates the classical estimate. The 125 in the exponent is a per-call factor, and the exact bound includes the verifier's allowance and the quadratic term. [The limitations at the same pin](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/LIMITATIONS.md#L3-L17) scope the stated result to classical adversaries and identify the remaining Rust conformance work. An unmodified classical transcript extractor has no corresponding log interface for superposition queries.

## A one-call estimate for the actual grind rule

[Pinned Transcript.lean, lines 38–95](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L38-L95) uses four tagged two-limb scalars. It overwrites the 16 rate lanes (1024 bits), preserves the nine capacity lanes (576 bits), and turns lanes 0 and 1 of the output into the extension-field challenge. The nonce uses tag 4 and supplies lane 2 to [powOk](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L175-L181). The [grind branch of run](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L255-L277) rejects if the low b bits of that lane are nonzero and saves the same output's challenge for the next sample.

Fix a classical partial bijection for the ideal 1600-bit permutation, including any inverse calls, and fix a next input outside its known domain. Conditional on that history, the output is uniform over the unused outputs. For 1 ≤ b ≤ 64 let G be the full set of outputs that satisfy powOk. Its size is N = 2^(1600−b). Let m_G be the number of already used outputs in G and assume m_G < N. For any raw two-lane challenge c, let m_c be the number of used outputs in G whose first two lanes encode c. Given that the fresh output passes the gate,

$$ \Pr[\text{raw challenge}=c\mid G,\ \text{history}] = \frac{N/2^{128}-m_c}{N-m_G}. $$

Each raw c has N/2^128 preimages in G because the checked bits are in a different lane. Passing the gate gives a uniform draw from G with m_G points deleted. The total variation distance from uniform on all of G is m_G/N: on the removed points the missing mass is m_G/N, and the remaining points have the same amount of excess mass. Mapping to the raw challenge, and then to the field challenge, cannot increase total variation. For any fixed acceptable-challenge set at that history, the conditional probability therefore differs from the uniform-reference probability by at most m_G/N.

If at most x = 2^62 + 2^14 output edges are known, this bound is at most x / 2^1536 = (1+2^-48)2^-1474, using b ≤ 64. This local estimate separates classical finite-population effects of the PoW gate from the quantum reduction gap. Its premise is a fresh permutation input relative to a fixed classical history. It covers one output draw and leaves the protocol's knowledge extraction, query accounting across the full verifier, and all superposition-query reasoning to separate results.

## Comparing the published quantum bounds

**Generic multi-round Fiat–Shamir.** [Don, Fehr and Majenz, Corollary 13 and Remark 12](https://arxiv.org/pdf/2003.05207#page=12) analyze a public-coin protocol with n verifier challenges, a uniform challenge space C and an ideal hash chain whose inputs encode distinct round numbers. Summing the stated simulator inequality and rearranging gives

$$ \epsilon_{\mathrm{FS}} \le (2q+n+1)^{2n}\left(\frac{\epsilon_{\mathrm{IP}}}{n!}+\frac1{|C|}\right). $$

For sensitivity only, suppose n = 1 and the interactive error were 2^-125. At q = 2^62 even the first term is (2^63 + 2)^2 · 2^-125 > 2 before the challenge-space term. Those hypothetical inputs illustrate the effect of the coefficient and round count. Applying the result to leanVM would require a bound for the corresponding interactive protocol and a reduction from its tagged permutation calls to the theorem's ideal hash chain.

**Quantum sponge indifferentiability.** [Alagic, Carolan, Majenz and Tokat, Theorem 7.22](https://arxiv.org/abs/2504.16887) give two big-O factors for their full sponge, indexed by query count q and maximum block length l. Writing d = min(r,c), the factors are l² · 2^((9 log₂ q − d)/2) and l³ · 2^((13 log₂ q − d)/2). At q = 2^62 the factors, before hidden constants, are

| Sizes put into the formula | First factor | Second factor |
| --- | ---: | ---: |
| Standard Keccak-256, d = 512 | l² · 2^23 | l³ · 2^147 |
| Sensitivity calculation, d = 576 | l² · 2^-9 | l³ · 2^115 |

The second factor dominates for every l ≥ 1 in both rows. The second row changes a number only. The theorem analyzes a full sponge interface, while the pinned verifier uses a seeded overwrite duplex with a shared permutation output for the challenge and PoW check. Applying such a bound would require a reduction for that interface and explicit constants and resource accounting. The [leanVM quantum draft, PR #760](https://github.com/leanEthereum/leanVM/pull/760) also records an unresolved proof dependency in its indifferentiability route. Its established sponge collision and preimage results and its leanXMSS and leanSPHINCS signature games give different guarantees from VM proof knowledge soundness. The draft says that Statement/ is untouched.

**Closest duplex construction.** [Chiesa and Orrù, Sections 1.3 and 3.3](https://opencryptology.org/2025/536/versions/20250718T113942Z.pdf) analyze an overwrite-mode duplex and list security against superposition queries to the permutation as open in that version. Their initialization uses a separate random oracle for the capacity. Pinned leanVM [places the IV and public input in lanes 0–7 and zeros the rest before the first permutation](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L58-L67). A direct transfer consequently needs to justify initialization and the grind/challenge interface in addition to the quantum query model. Huang et al. establish adaptive zero knowledge for a related duplex construction in the quantum random-permutation model. Their result concerns privacy of the proof. [Feistel Tools](https://eprint.iacr.org/2026/146)

## Scope and provenance

The new work here is the conditional one-call bound for the pinned grind rule, its concrete evaluation, and the numerical comparison of both indifferentiability factors with the exact classical bound and generic Fiat–Shamir sensitivity. The analysis identifies a specific missing proof interface for a QROM soundness claim about the pinned verifier. Its scope is the pinned Lean verifier specification and the stated probability models. The Verified Ethereum track's brief already proposes a QROM audit. Its credited duplex results [PR #7](https://github.com/MuncleUscles/verified-ethereum/pull/7), [PR #9](https://github.com/MuncleUscles/verified-ethereum/pull/9) and [PR #20](https://github.com/MuncleUscles/verified-ethereum/pull/20) establish transcript properties, which are separate from these probability calculations. The prior-art check covered the track's current research PRs, its credited ledger and the linked upstream sources.
