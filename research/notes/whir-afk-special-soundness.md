# AFK special-soundness of the pinned leanVM WHIR opening: exact round profile and the structural obstruction

## 1. The gap this note closes

The pinned leanVM verifier claims "125-bit ROM (62-bit QROM) soundness"
([README](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/README.md#L42-L54)
at `d3228718`), while its `LIMITATIONS.md` scopes the proved result to
classical adversaries. Credited
[pr-26](https://github.com/MuncleUscles/verified-ethereum/pull/26) audited
the classical bound and tested the Don–Fehr–Majenz (DFM) bound only at
the hypothetical round count n=1. Credited
[pr-29](https://github.com/MuncleUscles/verified-ethereum/pull/29) counted
the deployed rounds (n >= 94 challenges, 20 grinds, WHIR PCS part), showed
the DFM bound vacuous by ~2^11716 and the Attema–Fehr–Klooss (AFK) Q^mu
loss vacuous by ~2^5703, and named the one route that could rescue the
bound: for (k1,...,kmu)-special-sound protocols the knowledge error
degrades linearly in Q instead of as Q^mu — while stating that no such
analysis "exists for the composed duplex". This note computes exactly
that analysis: the per-round challenge geometry of the deployed WHIR
opening, and the AFK quantities under the most favorable finite profile.
It does not repeat pr-26's sponge-factor evaluation or conditional grind
law, nor pr-29's round count — it reconciles with and extends them.

## 2. Round inventory in the AFK frame: 51 rounds, 94 E-elements

In the AFK frame a round is one verifier message. Counting messages (not
field elements) in the WHIR PCS part of the smallest admissible proof
(mu=16, rate exponent 1; ladder [(6,1),(4,4),(4,7)], queries [230,60,42],
`LeanVmVerifier.lean`):

| part | rounds | challenge space per round |
|---|---|---|
| batch lambda | 1 | E (2^128) |
| stack OOD (`readOod`) | 1 | E^16 (2^2048) |
| level 0: 6 fold, 1 OOD, 21 query, 1 lambda | 29 | E^2 (2^256); E^10 (2^1280); E; E |
| level 1: 4 fold, 1 OOD, 5 query, 1 lambda | 11 | E^2; E^6 (2^768); E; E |
| level 2: 4 fold, 3 query, 2 sumcheck | 9 | E^2; E; E |
| **total** | **51** | |

Cross-checks against credited pr-29: 51 rounds draw 94 E-elements
(fold rounds draw alpha AND beta; OOD points are vectors) and the
phases carry 20 grinds (14 fold + 3 OOD + 3 query) — all three numbers
are asserted by the reproduction block. An OOD point is ONE round with
challenge space E^mu, not mu rounds; a fold round is ONE round with
challenge space E^2, not two. The AFK and DFM bounds count rounds, so
51 — not 94 — is the round count they take.

## 3. Fold rounds: the effective challenge is one-dimensional

`foldLanes` (`Whir.lean`): a lane pair folds as `g + (alpha + beta*X)*f`.
The pair (alpha,beta) reaches the lanes only through the single
combination c = alpha + beta*x at the query point x. Hence:

**Lemma 1 (fiber).** For fixed x, the fiber of the map
(alpha,beta) -> alpha + beta*x over any c has size |E| = 2^128: a full
line in E^2. Two transcripts with distinct pairs on the same line give
identical folded values at x, so no lane information is extracted from
that pair at x.

**Lemma 2 (partial extraction).** Two branches with distinct pairs
recover the lane pair (f,g) at every shared queried position except at
most one: the blind position x* = -(a2-a1)/(b2-b1) (when b1 != b2; if
b1 = b2 then a1 != a2 and recovery succeeds everywhere). Note x* is an
element of E while queried positions are domain points D subset E
(x = K.ofBits query), so recovery is at all 230 queried positions
unless x* lies in D and is queried, in which case 229. The tree is
adversarial, so the 229 case is attainable: a pair of branches never
recovers the lanes at every queried position in the worst case.

The fold round therefore admits exact partial extraction, not the full
extraction strict AFK special-soundness requires. The round is
2-special-sound only under the reframing "challenge := c", which the
protocol does not support: the claim equation
`u0 + alpha*(u0+claim) + alpha^2*w + beta*c0 + alpha*beta*(c0+c1)` and
the alpha list (used in the terminal point and `inducedWeight`) depend
on alpha and beta separately, not only through c.

## 4. OOD rounds: coordinate degeneracy

An OOD point z lies in E^mu; the claim is the multilinear extension at
z. The mu-variate multilinear polynomial has 2^mu coefficients, so
generic extraction needs 2^mu evaluations in general position — granted
ki = 2^mu (65536 / 1024 / 64 for mu = 16 / 10 / 6). But arbitrary
distinct points need not be in general position:

**Lemma 3.** If all OOD points share one coordinate, the evaluation
map has rank <= 2^(mu-1): the evaluations see only the restricted
polynomial in mu-1 variables. So for any finite ki there is a tree
whose ki OOD points are all degenerate, and strict special-soundness
fails for the OOD rounds too.

## 5. Query rounds: bit-slice collision

`sampleQueriesAux` draws one 128-bit sample per round and takes
n = min(128/depth, remaining) positions of depth bits each, so a query
round's positions depend only on the low n*depth bits of its challenge.

**Lemma 4.** Two distinct 128-bit challenges agreeing on those bits
give identical position sets. Hence no finite ki guarantees distinct
position sets across ki branches, and strict special-soundness fails
for the query rounds as well.

## 6. Lambda and sumcheck rounds: exact finite ki

- **Level lambda** (`glueLevel`): the glued claim is
  claim + lam*ood + lam^2*batched — 2 unknowns (ood, batched) given the
  known running claim. Two distinct NONZERO lam suffice (Vandermonde
  determinant lam1*lam2*(lam2-lam1)); ki = 3 guarantees two nonzero
  distinct lam (at most one of three distinct values is 0).
- **Batch lambda**: batched claim sum_i lam^i * claim_i over n stacked
  claims (degree n-1) gives ki = n+1, with 2 <= n <= 512
  (`maxStackedClaims`); the evaluation below covers both ends.
- **Final sumcheck** (`sumcheck`, count=3): each round polynomial has
  3 coefficients (degree <= 2), so ki = 3 per round.

## 7. The AFK evaluation under the most favorable profile

Grant the fold rounds ki=2 (reframed effective challenge), the OOD
rounds ki=2^mu, the query rounds ki=2, lambda ki=3 / n+1, sumcheck
ki=3. AFK Theorem 2 (TCC 2022): for a (k1,...,kmu)-special-sound proof
with knowledge error kappa = 1 - prod_i (1 - (ki-1)/Ni), the
Fiat-Shamir transform has knowledge error kappa_fs(Q) = (Q+1)*kappa,
and the extractor makes an expected K + Q*(K-1) queries with
K = prod ki. Exact rational arithmetic (Q = 2^62):

| stacked claims n | kappa | kappa_fs(2^62) | K | extractor queries |
|---|---|---|---|---|
| 2 | 2^-122.71 | 2^-60.71 | 2^82.93 | 2^144.92 |
| 512 (cap) | 2^-118.90 | 2^-56.90 | 2^90.34 | 2^152.34 |

kappa is (n+37)/2^128 to within 0.01% (the fold and OOD terms are
negligible; the batch-lambda term n/2^128 dominates). The linear form
kappa_fs = (Q+1)*kappa is used as the most favorable case: any
quantum quadratic loss would only worsen the numbers. Two conclusions:

(a) **Quantitative:** even granting the most favorable finite profile,
the AFK route yields at best ~61 bits (n=2) down to ~57 bits (n=512) —
below the claimed 62 — and the extractor tree has K ~ 2^83–2^90
leaves with ~2^145–2^152 expected queries, far beyond efficient
extraction. The knowledge-error bound is small only because the
challenge spaces are huge; the extractor runtime is what explodes.

(b) **Structural:** the granted profile is itself unproven — Lemmas
1–4 show the fold, OOD and query rounds admit extraction-equivalent
distinct challenges, so in the strict AFK sense (extractor must succeed
from ANY accepting tree) no finite (k1,...,kmu) profile exists at all.

The DFM bound, re-evaluated at the correct round count n=51 with the
smallest challenge space |C| = 2^128 (the 1/|C| term is maximized by
the smallest space): (2q+52)^102 * (2^-125/51! + 2^-128) ≈ 2^6298 —
still vacuous, sharper than pr-29's n=94 evaluation (~2^11716, which
this block reproduces as a cross-check).

## 8. Conclusion

The AFK special-soundness route cannot rescue the pinned verifier's
62-bit QROM figure — structurally, because three of the five round
types admit extraction-equivalent distinct challenges, and
quantitatively, because even the most favorable granted profile yields
at most ~61 bits with an infeasible extractor. What would close the
gap is a proximity-based extraction argument, a
compressed-permutation-oracle recording for the duplex, multi-round
online extraction, or a direct QRPM proof — pr-29's items (b)–(e),
all still open.

## 9. Limitations

- Scope is the WHIR PCS part of the smallest admissible proof, the
  same scope as pr-29; the full verifier adds further rounds, so K and
  kappa here are lower bounds and the conclusion only strengthens.
- The AFK evaluation grants a finite profile the note does not prove;
  §7(a) is conditional on that grant, §7(b) is the unconditional
  structural statement.
- The DFM re-evaluation uses the smallest challenge space for the
  1/|C| term; with mixed spaces this is the standard reading, stated
  explicitly rather than hidden.
- Grind gates (7/15/17-bit) are not modeled in the AFK frame; pr-29
  flags them as breaking composition, and this note does not rely on
  them.
- No Lean proofs were attempted (no Docker on this machine). All
  claims are exact arithmetic or elementary algebra over the pinned
  code, checked by the block below.

## 10. Reproduction

```python
from fractions import Fraction as F
from math import factorial as fac
# rounds: (label, count, N, granted ki); batch-lambda ki = n+1
R = [("lam",1,2**128,None),("ood",1,2**2048,2**16),
 ("f0",6,2**256,2),("o0",1,2**1280,2**10),("q0",21,2**128,2),
 ("l0",1,2**128,3),("f1",4,2**256,2),("o1",1,2**768,2**6),
 ("q1",5,2**128,2),("l1",1,2**128,3),("f2",4,2**256,2),
 ("q2",3,2**128,2),("s2",2,2**128,3)]
E = {"lam":1,"ood":16,"f0":2,"o0":10,"q0":1,"l0":1,"f1":2,"o1":6,
 "q1":1,"l1":1,"f2":2,"q2":1,"s2":1}
assert sum(c for _,c,_,_ in R) == 51
assert sum(c*E[l] for l,c,_,_ in R) == 94   # pr-29: 94 E-challenges
assert (6+4+4) + 3 + 3 == 20                # pr-29: 20 grinds
# Lemma 1+2 over GF(7): fiber size 7; pair off the line recovers (f,g)
p, x, f, g = 7, 3, 5, 4
fib = [(a,b) for a in range(p) for b in range(p) if (a+b*x)%p == 2]
assert len(fib) == p and all((g+(a+b*x)*f)%p == (g+2*f)%p for a,b in fib)
v1, v2 = (g+2*f)%p, (g+3*f)%p  # pairs (2,0) c=2 and (0,1) c=3
fr = (v2-v1)*pow(3-2,-1,p)%p; gr = (v1-2*fr)%p
assert (fr,gr) == (f,g)
# Lemma 3 over GF(7): points sharing z1=0 see rank 2 of 4
def rk(m):
 r=0
 for c in range(len(m[0])):
  piv=next((i for i in range(r,len(m)) if m[i][c]%p),None)
  if piv is None: continue
  m[r],m[piv]=m[piv],m[r]; iv=pow(m[r][c],-1,p)
  m[r]=[(v*iv)%p for v in m[r]]
  for i in range(len(m)):
   if i!=r and m[i][c]%p:
    m[i]=[(m[i][j]-m[i][c]*m[r][j])%p for j in range(len(m[0]))]
  r+=1
 return r
assert rk([[1,0,z,0] for z in range(4)]) == 2
# Lemma 4: depth 11, 11 positions use 121 bits
pos = lambda b: [(b>>(c*11))%(2**11) for c in range(11)]
assert pos(0) == pos(2**121) and pos(0) != pos(2**120)
# AFK evaluation, Q = 2^62, exact rationals
Q = 2**62
def ev(n):
 t=[]
 for l,c,N,k in R: t += [((n+1) if k is None else k, N)]*c
 kap=F(1,1); K=1
 for k,N in t: kap *= F(N-(k-1),N); K *= k
 kap=1-kap
 return kap,(Q+1)*kap,K,K+Q*(K-1)
for n,(lo,hi) in ((2,(-123,-122)),(512,(-119,-118))):
 kap,kfs,K,ext = ev(n)
 import math
 assert lo < math.log2(kap) < hi and -62 < math.log2(kfs) < -56
 assert K in (9180280442698590295425024,1569827955701458940517679104)
# DFM: (2q+n+1)^2n * (2^-125/n! + 2^-128); n=94 reproduces pr-29
def dfm(n):
 v=F((2*Q+n+1)**(2*n),1)*(F(1,2**125*fac(n))+F(1,2**128))
 return v.numerator.bit_length()-v.denominator.bit_length()
assert 6297 <= dfm(51) <= 6299 and 11715 <= dfm(94) <= 11717
print("all assertions pass")
```
