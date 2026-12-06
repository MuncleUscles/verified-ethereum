# The 62-bit QROM figure at the pin: reconciliation, and the two bounds that block it

Verified Ethereum track, Note Direction #1. Upstream references are to
leanEthereum/leanVM at the track pin `d3228718029c792de015f75f469624ba2ac8f080`
unless stated otherwise. Date: 2026-12-06. This note reconciles the two
upstream documents line by line, evaluates the Fiat-Shamir route with the
additive term placed as its source states it, and proves that the sponge
indifferentiability route cannot reach the claimed figure on any
Keccak-f[1600] sponge. It does not redo the credited audit
`leanvm-qrom-bound-audit` (Section 6).

## 1. The two documents, at line level

The root [README.md, "security" section](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/README.md#L42-L47)
advertises, as a design property of the system:

> * 125-bit ROM (62-bit QROM) soundness
> * no proximity gap conjecture
> * end-to-end formal verification
> * a traditional hash function (Keccak-256)

The development's own [formal/LIMITATIONS.md](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/LIMITATIONS.md#L3-L12)
says the opposite about the quantum half:

- L3: it lists "What the end statements (`Statement/Theorems.lean`) do not prove."
- L7 (key assumption 1): "Keccak-f[1600] behaves like a random permutation.
  The security bounds are proved with an ideal random permutation in its
  place. For leanVM this is the Fiat-Shamir heuristic."
- L12, under "The rest": "Classical adversaries only, no quantum security."

Reconciliation, claim by claim:

| README phrase | What the pinned development contains |
| --- | --- |
| "125-bit ROM soundness" | A classical theorem: the credited audit quotes its exact form `B(Q) = (Q+2^14)2^-125 + 5(Q+2^14)^2 2^-256` (Statement/LeanVm.lean L83-L135). The 125 is a per-query exponent, in the classical random-permutation model only. |
| "62-bit QROM soundness" | No theorem. The `formal/` tree at the pin contains no quantum project (checked against the pinned tree listing); the only quantum development is draft PR #760, unmerged, "not for merge" (Section 4). LIMITATIONS L12 disclaims it explicitly. |
| "end-to-end formal verification" | Scoped by LIMITATIONS itself: the Rust verifier and prover "are tested against the Lean, not proved equal to it", and recursion composition is an assumption (L8), not a theorem. |

Two further observations. First, 62 = floor(125/2): the pair (125, 62) is
exactly what the square-root (Grover) heuristic predicts when a classical
figure is halved. No derivation of the 62 figure from any QROM theorem
appears at the pin. Second, the two documents are not in tension about the
classical half; the contradiction is exactly the parenthetical "(62-bit
QROM)". Sections 2-4 check whether any published bound could supply it
after the fact, at the deployed query budget Q = 2^62.

## 2. Route A: multi-round Fiat-Shamir in the QROM

The canonical published bound is Don-Fehr-Majenz, *The Measure-and-
Reprogram Technique 2.0*, [Corollary 13](https://arxiv.org/pdf/2003.05207#page=12):
for FS[Pi] of a (2n+1)-round public-coin protocol with challenge space C,
an adversary making q hash queries, and interactive soundness error e_IP,

```
e_FS <= (2q + n + 1)^(2n) * e_IP / n!  +  n! / |C|.
```

Placement of the additive term matters and is a correction to the credited
audit's sensitivity treatment, which put `1/|C|` inside the
`(2q+n+1)^(2n)` factor. Theorem 7 of the same paper states the summed
additive error is `n!/|Y|` "when summed over all x" (with Remark 8: it is
the probability that extraction order fails because a hash in the chain
was guessed), so after summing Corollary 13 over all partial transcripts
the term stands outside the amplification, as written above.

The pinned verifier's challenge is one field element: `challengeOf` builds
an `E` from lanes 0 and 1 of the permutation output
([Transcript.lean L62-L63](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L62-L63)),
and `E = GF(2^128)` (track brief, Section 2), so `|C| = 2^128` per round.
At q = 2^62, certifying `e_FS <= 2^-62` through this bound requires:

| rounds n | required e_IP | e_FS if e_IP = 2^-125 |
| --- | --- | --- |
| 1 | <= 2^-188 | >= 2 |
| 2 | <= 2^-313 | >= 2^126 |
| 3 | <= 2^-437 | >= 2^250 |

The middle column is the requirement; the right column inserts the most
generous proxy available at the pin, e_IP = 2^-125, the pinned theorem's
own per-query exponent (no soundness bound for the interactive protocol
itself is proved at the pin, so this proxy is a gift to the claim). Even
at n = 1 the required interactive soundness is 63 bits stronger than that
proxy, and each added round widens the requirement by about 126 bits. The
additive term is not the obstruction: `n!/|C| <= 2^-125` for n <= 3. The
bottleneck on this route is the `(2q)^(2n)` measure-and-reprogram
amplification of the interactive error. (Corollary 13 also assumes the
hash chain's inputs encode distinct round numbers; that hypothesis is
separate and does not affect the arithmetic.) Liu-Zhandry (CRYPTO 2019,
[ePrint 2019/262](https://eprint.iacr.org/2019/262)) prove QROM
Fiat-Shamir security for Sigma protocols under extra hypotheses
(2-extractability, collapsing), with asymptotic rather than concrete
bounds, so they supply no evaluable constant at Q = 2^62 either, and
their single-challenge setting does not match this verifier.

## 3. Route B: sponge indifferentiability

Replacing the permutation by a random oracle via indifferentiability
would need Alagic-Carolan-Majenz-Tokat, *The Sponge is Quantum
Indifferentiable* ([arXiv:2504.16887](https://arxiv.org/abs/2504.16887),
ePrint 2025/731), Theorem 7.22, whose two factors the credited audit
already evaluated at the deployed parameters: at d = min(r, c) = 576
(pinned verifier: rate 1024 bits, capacity 576 bits) the factors are
`l^2 * 2^-9` and `l^3 * 2^115`, the second dominating. What has not been
observed is that the second factor is infeasible at Q = 2^62 for *every*
Keccak-f[1600] sponge, not just at deployed parameters. Its exponent is
`(13 log2 q - d)/2`; requiring the factor to be at most `2^-62` at
q = 2^62 gives

```
(13 * 62 - d)/2 <= -62   <=>   d >= 930.
```

But `d = min(r, c)` with `r + c = 1600`, so `d <= 800` for any sponge on
this permutation, with equality only at r = c = 800. Hence the second
factor is at least `2^3 * l^3 >= 8` at Q = 2^62 for every Keccak-f[1600]
sponge, before the theorem's hidden constants and for every block length
l >= 1. (The first factor would need only d >= 682, but it never binds:
the second factor exceeds it by `2^(124 + log2 l)`.) No choice of rate
and capacity on Keccak-f[1600] lets Theorem 7.22 certify 62-bit security
at Q = 2^62; the obstruction is the `13 log2 q` query term against a
1600-bit state, i.e. a property of the primitive's width, not of the
protocol or of proof technique tuning.

Independently, this route currently has no valid proof to evaluate:
upstream's own draft (Section 4) reports from a numerical simulation of
the paper's definitions that its Lemma 7.6 is false and Theorem 7.10's
proof does not hold, with the candidate repair's general reachable-state
lemma unproved.

## 4. Route C: what draft PR #760 actually proves

[PR #760](https://github.com/leanEthereum/leanVM/pull/760) ("Quantum
random-permutation model in Lean... (draft, not for merge)", head
`0042b0f7`) is the only quantum development, and it is precise about its
scope. It proves, in the quantum random-permutation model: sponge
collision and preimage bounds with explicit constants (at Keccak-256
sizes, e.g. collision `<= 2^-777 + 2^-64 + ...` for `6q + 6l <= 2^63`),
and SUF-CMA bounds for the two signature schemes, leanXMSS and
leanSPHINCS, in both the QRPM and QROM routes. It does not state or prove
any knowledge-soundness result for the VM verifier; per the PR,
`Statement/` is untouched. Even its signature closed forms do not reach
the deployed budget: the leanXMSS QRPM bound is about `q^2 * 2^-118.4`
for large q, which exceeds 1 at q = 2^62. And on indifferentiability,
the draft's own README is explicit
([formal/quantum/README.md](https://github.com/kevaundray/leanVM/blob/0042b0f7f71e14572104760ad9d580fe27589972/formal/quantum/README.md#L129-L131)):

> "The indifferentiability route gives nothing yet. ... A numerical
> simulation of the paper's definitions shows Lemma 7.6 is false (the
> commutator approaches √2 on good states), so Theorem 7.10's proof
> fails, although its statement is not refuted. ... the route is paused
> there."

So Route B fails twice over at present: the published bound is
structurally vacuous at Q = 2^62 (Section 3), and its proof is reported
broken upstream with the repair unproved.

## 5. Bottleneck isolation

At Q = 2^62, the routes to a 62-bit QROM figure fail for distinct
reasons:

| Route | Status at Q = 2^62 | Obstruction |
| --- | --- | --- |
| Pinned theorem | Classical only; LIMITATIONS L12 | Wrong model: no superposition queries |
| A. DFM multi-round FS | Needs e_IP <= 2^-188 already at n = 1 | `(2q)^(2n)` amplification of interactive error |
| B. ACMT sponge indifferentiability | Second factor >= 2^3 for every (r, c); 2^115 * l^3 deployed | `13 log2 q` vs 1600-bit width; proof also reported broken |
| C. PR #760 | Proves signature games only; indifferentiability "gives nothing yet" | Wrong statement type; draft, unmerged |

The concrete bottleneck bound is Route B's second factor,
`l^3 * 2^((13 log2 q - d)/2)`. Route A's obstruction is a property of a
reduction and could in principle shrink with a better reduction or a
stronger interactive theorem; Route B's is a property of the deployed
primitive itself: at Q = 2^62 it cannot fall below 2^3 for any sponge on
Keccak-f[1600], regardless of proof technique, and sits at `2^115 * l^3`
at the deployed parameters. Until a direct QROM proof for the duplex
verifier exists (a route whose superposition-query security is itself
flagged as open in the closest published duplex analysis, cited in the
credited audit), the accurate public statement is the one in
LIMITATIONS.md, and the README bullet should be corrected to match it.

## 6. Relation to prior art and scope

The credited note
[`leanvm-qrom-bound-audit`](https://github.com/MuncleUscles/verified-ethereum/blob/research/research/notes/leanvm-qrom-bound-audit.md)
derives the pinned grind challenge's conditional distribution law,
evaluates the classical bound B(Q) at 2^62, and evaluates both Theorem
7.22 factors at the deployed parameters; those numbers are cited here,
not recomputed. This note is disjoint from it: (i) the line-by-line
reconciliation of README vs LIMITATIONS (Section 1); (ii) the corrected
placement of the DFM additive term and the required-e_IP frontier
(Section 2); (iii) the d >= 930 infeasibility of Theorem 7.22's second
factor on any Keccak-f[1600] sponge (Section 3); (iv) the documentation
of PR #760's scope and of its indifferentiability status from its own
README (Section 4). Scope: the pinned Lean verifier specification, the
named published bounds as stated by their authors, and arithmetic in
powers of two. Hidden constants in Theorem 7.22's big-O are not estimated;
every infeasibility statement above is made before those constants, which
can only worsen the bounds. No claim is made about the concrete security
of Keccak-f[1600] itself, only about what the cited bounds certify.
