# Fewer multiplications for EIP-8479 rollup openings

For any 64 authenticated columns in the fixed EIP-8479 profile, sharing products across the first two levels of the column interpolation tree lowers the bound from 8,393 to **8,365 online field multiplications**. Masks invariant under column translations can also be grouped into larger cells. For an affine hyperplane of the 7-bit column index space, this gives **8,215 multiplications**. Both evaluators use zero online inversions and accept query points in the full symbol field, including points in received or omitted cells. The cost model matches PR #61. Mask preprocessing precedes both the query and the payload. Squarings count as multiplications and additions are uncharged. [Pinned EIP-8479 draft](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md) · [Baseline PR #61](https://github.com/MuncleUscles/verified-ethereum/pull/61)

## Any 64 columns

Let `K` map the 14 bits of a grid index to the corresponding coefficients in the draft's field basis. Let `S₇` be the monic subspace polynomial on the 128 in-cell offsets, and let `b_c = S₇(K(128c))` be the label of column `c`. In the baseline column interpolation tree, a first-level node for columns `a,b` has denominator `(s+b_a)(s+b_b)`, where `s = S₇(z)` and `z` is the query. The tree ultimately returns its numerator. Denominators, including those that evaluate to zero, are consumed only as products, with no division.

The 64-column mask has 2,016 distinct unordered pairs and 127 possible nonzero XOR differences, so some difference `δ` occurs at least 16 times. These pairs are disjoint because the partner of `a` at distance `δ` is uniquely `a XOR δ`. Put their leaves next to each other in the product tree. Pair the remaining leaves arbitrarily. Because both `K` and `S₇` are additive, the field difference for every chosen pair is the same `D = S₇(K(128δ))`. In characteristic two, the first-level denominator for each of the chosen pairs is

```text
(s+b_a)(s+b_a+D) = s(s+D) + b_a(b_a+D).
```

The first term is shared by all pairs with the same difference, and the second is a mask-dependent constant. The remaining columns can be paired so that all differences, including `δ`, lie in a common space of dimension four. Let `R` be the even-sized set after taking all the `δ`-pairs. Work in the six-dimensional quotient by the span of `δ`, retaining multiplicity when projecting `R). Write `v` for the XOR of its projected points. For a binary linear form `f` on the quotient, write `v_f = Σ f(x)x` over those points.

If `v=0`, choose any nonzero `f` and an independent `g` that annihilates `v_f`. If `v≠0`, restrict the form `B(f,g)=Σ f(x)g(x)` to the five-dimensional annihilator of `v`. It is alternating there, since `B(f,f)=f(v)=0`. An alternating form has even rank, so choose a nonzero `f` in its radical. This implies `v_f ∈ span(v)`. Any independent `g` annihilating `v` then has `g(v_f)=0`. In both cases the four `(f,g)` fibers have even size, since the sums of `1,f,g,fg` all vanish. The four fiber XORs lie in the span of `v,v_f,v_g,v_{fg}`, a space of dimension at most three in either case. Choose a third independent form `h` annihilating all four fiber XORs. It splits each even fiber into two even fibers. Pair within each fiber. Every pair difference lies in the joint kernel of the three independent forms lifted to the column space, which also contains `δ`.

For the field difference `D'` of any pair, the query-dependent term is `s(s+D') = s(s+D) + s(D'+D)`. By additivity, the actual differences `D'+D` span a field subspace of binary dimension `r≤4`. Compute one product for `s(s+D)` and one for each basis direction times `s`, then form the remaining first-level terms by XOR. This costs at most five multiplications where the baseline used 32.

The first and largest class has at least 16 first-level nodes. Its denominators are `U+e_a`, where `U = s(s+D)` and `e_a=b_a(b_a+D)`. The map `x ↦ x(x+D)` is additive, with kernel exactly `{0,D}`. The original label space has dimension seven, so its image has dimension six. Distinct column pairs of difference `D` have distinct offsets `e_a`. Among the offsets there are at least 120 pairwise differences counted with multiplicity and at most 63 possible nonzero differences. Some second-level difference therefore occurs at least twice. Reorder the first-level nodes so that those pairs are siblings. Applying the same product identity to their denominators saves at least one further multiplication. This reorder carries the numerator and denominator of every node together, so the interpolation identity still holds.

If the first-level basis has rank `r` and the second level shares across `m` pairs, the count is `8,363+r−m`, at most 8,365 from `r≤4` and `m≥2`.

## Masks invariant under translations

The column periods are the binary subspace `H = {d : M XOR d = M}` for the received mask `M`. If its dimension is `r`, the received set splits into `q = 2^(6−r)` cosets of `H`, each comprising `2^(7+r)` symbols in one affine subspace. Lift a basis of `H` to the column directions and append it to the seven in-cell directions. The original evaluation method applies with those cosets as the new cells. The within-group recursions cost `8,192−q` multiplications, the shared target table costs `2(7+r)−1`, and the weighted numerator and denominator tree costs `q+2(q−1)+(q−2)`. When `q≥2` this gives `8,201+2r+3q`. A nonzero period guarantees at most 8,299. For example, a rank-four period subspace gives 8,221.

Suppose the 64 columns are a translate of a 6-dimensional binary subspace. Their 8,192 points are then a translate of the span of the seven in-cell basis directions and six independent lifted column directions. This permits one interpolation tree across the entire received set. There are 254 such masks, since each is the level set of one of the 127 nonzero binary linear forms at either zero or one.

For any ordered independent directions `v₀,…,v₁₂`, let `T_j` be the monic polynomial vanishing on the span of the first `j` directions. With `T₀(X)=X`, the recurrence `T_(j+1)(X)=T_j(X)(T_j(X)+T_j(v_j))` proves by induction that each polynomial is additive and has precisely its designated roots. At a tree node starting at point `A`, its two children are separated by `v_j`. The selector `(T_j(X)+T_j(A))/T_j(v_j)` is zero on the first child and one on the second child. If their interpolants are `L,R`, then the parent interpolant is `L + selector·(R+L)`. It has degree below the size of the node and agrees with every supplied value, so polynomial interpolation uniqueness applies at the root.

At a query point this construction uses one multiplication at each of 8,191 internal nodes. The shared target table uses 12 multiplications to compute `T₁(z),…,T₁₂(z)` and 12 to normalize those values. The `j=0` value has denominator one by choosing `v₀=1`. The evaluator never needs `T₁₃(z)`. The total is 8,215. The standard systematic half and its complementary half are two examples of affine masks. [Additive-subspace interpolation background](https://arxiv.org/abs/1404.3458)

## Reproduction

The following Python block checks the offline pairing and its rank bound on 500 seeded 64-column masks. To reproduce the full field evaluation, use PR #61's evaluator and replace its first two denominator levels by the identities above. Use the same test vectors and field operations, count each use of the online field multiplication primitive, and also exercise an irregular column mask. For masks invariant under column translations, pass the larger cell basis to the in-cell recursion, then run the column tree on the resulting representative labels. The project package includes the complete Python evaluation and test harness in `protocol/peerdas_opening.py`.

```python
from collections import Counter
from functools import reduce
from itertools import combinations
from operator import xor
from random import Random

def most_frequent_pairs(elements):
    shifts = Counter(a ^ b for a, b in combinations(elements, 2))
    delta = max(shifts, key=lambda shift: (shifts[shift], -shift))
    chosen = set(elements)
    pairs = [(a, a ^ delta) for a in elements if a < a ^ delta and a ^ delta in chosen]
    return delta, pairs


def split_fiber(fiber, form):
    return tuple([x for x in fiber if (form & x).bit_count() % 2 == parity]
                 for parity in (0, 1))


def even_fibers(remaining, delta, dimension):
    def annihilators(vectors):
        return (f for f in range(1, 1 << dimension)
                if all((f & x).bit_count() % 2 == 0 for x in vectors))

    total = reduce(xor, remaining, 0)
    first_forms = annihilators((delta, total))
    if dimension == 7 and total not in (0, delta):
        # Find a radical vector of the alternating form in the 5D dual.
        f = next(f for f in first_forms
                 if reduce(xor, split_fiber(remaining, f)[1], 0)
                 in (0, total, delta, total ^ delta))
    else:
        f = next(first_forms)
    halves = split_fiber(remaining, f)
    g = next((g for g in annihilators((delta, *(reduce(xor, cell, 0) for cell in halves)))
              if g != f), None)
    if g is None:
        return halves
    quarters = [cell for half in halves for cell in split_fiber(half, g)]
    if dimension < 7:
        return quarters
    h = next(h for h in annihilators((delta, *(reduce(xor, cell, 0) for cell in quarters)))
             if h not in (f, g, f ^ g))
    return [cell for quarter in quarters for cell in split_fiber(quarter, h)]


rng = Random(8479)
for _ in range(500):
    mask = sorted(rng.sample(range(128), 64))
    delta, pairs = most_frequent_pairs(mask)
    assert len(pairs) >= 16
    used = {column for pair in pairs for column in pair}
    fibers = even_fibers([column for column in mask if column not in used], delta, 7)
    assert len(fibers) == 8 and all(len(fiber) % 2 == 0 for fiber in fibers)
    shifts = [a ^ b ^ delta for fiber in fibers for a, b in zip(fiber[::2], fiber[1::2])]
    span = {0}
    for shift in shifts:
        span |= {x ^ shift for x in span}
    assert len(span) <= 16
print("500 pairing and rank checks passed")
```
