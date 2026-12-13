# Repair one EIP-8479 cell without decoding the blob

A rollup that needs an entire missing 2,048-byte cell need not evaluate 128 independent openings or recover the whole systematic payload. For the [fixed-size draft at 6884a13](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md), any 64 authenticated cells of a valid codeword suffice. The schedule below takes **37,057 online symbol-by-base-field multiplications, zero online inversions** for one missing cell, including the transforms of all inputs. The output is in the original byte order. The mask and grid tables depend on no payload bytes; tables can cover all target indices before the request arrives.

### Interpolate in the column coordinate *before* evaluating the symbols

Let `F` be the draft's 128-bit symbol field, `K` its binary base field, `H_j` the span of the first `j` binary basis vectors and `s_j` its monic subspace polynomial. Column `c` consists of `a_c + H_7`, where `a_c = K(128c)`. The polynomial `s_7` is additive and has kernel `H_7`, so `b_c = s_7(a_c)` labels each of the 128 columns distinctly. Let `M` be the 64 received column indices. For each, interpolate its 128 symbols as a polynomial `R_c` of degree less than 128 in the **same global variable X**, not in 64 differently shifted coordinate systems.

Write `L_c` for the Lagrange cardinal polynomial on `{b_d : d ∈ M}` associated with `b_c`. Then

`P(X) = Σ R_c(X) L_c(s_7(X))`.

The right side agrees on every received symbol and has degree at most `127 + 63·128 = 8191`; uniqueness proves it is the source polynomial. On target column `e`, **every** `L_c(s_7(X))` is the constant `L_c(b_e)`. Thus one linear combination of **coefficient vectors** suffices for all 128 symbols. Compute `R = R_p + Σ_{c≠p} L_c(b_e)(R_c + R_p)` using any pivot `p ∈ M`: the weights sum to one and the characteristic is two. Evaluate only `R` on the target coset. If the target was received, simply return it.

### Getting compatible coefficient vectors

Use the novel polynomial basis `N_i(X) = ∏ V_j(X)` over the set bits `j` of `i`, where `V_j = s_j / s_j(t^j)` as in the draft. `deg N_i = i`. At a node `a+H_(j+1)` the normalized selector is `V_j(X)+u` with `u=V_j(a)`; it is 0 on the left child, 1 on the right. Given the two child coefficient vectors `A,B` in the global low basis, the parent's low half is `A+u(A+B)` and its high half is `A+B`. This follows by expanding `A(X)+(V_j(X)+u)(A(X)+B(X))`. Conversely, split parent low/high halves `C,D` into left `C+uD` and right `C+uD+D`. Each pair in either direction uses one multiplication. The changing offsets `u` are essential: naively combining vectors in local translated bases does not implement the formula.

### Put the target at the origin

Before performing the transforms, use the **one common coordinate** `Z = X − a_e` for every cell. Authentication still uses the original indices and branches. In characteristic two, column `c` has translated offset `a_c + a_e`, corresponding to `c XOR e`. Within-cell indices and byte order do not change. Translating all labels by `s_7(a_e)` preserves the Lagrange weights, since they are ratios of label differences. Equivalently, keep the original labels and change only the FFT offsets. For each fitted input polynomial the shifted fit evaluated at `z` equals the old fit at `a_e + z`. The same identity holds for their weighted sum.

The output transform now starts at zero. On the leftmost child at every level `V_j(0)=0`, so its whole low half is already the required vector and no scalar multiplication is needed. Run the ordinary butterfly in each right subtree. This removes `64+32+16+8+4+2+1=127` products from the former 448-product output transform without changing its 128 evaluations. All input transforms still use the ordinary counted schedule. Serialize each recovered symbol as the low 64-bit limb followed by the high limb, both little-endian. Packing those 128 words gives the original cell bytes.

| Online stage | Operations |
|---|---:|
| Invert seven butterfly levels on 64 cells | 64 × 7 × 64 = 28,672 |
| Combine vectors on the target label | 63 × 128 = 8,064 |
| Forward seven levels at the target origin | 448 − 127 = 321 |
| Total | **37,057** |

The translated input transforms are target-specific. The earlier **untranslated** schedule on this PR costs 37,184 for one target and permits reuse across targets; do not multiply the new saving by the number of targets while assuming the input transforms are shared. [PR 55](https://github.com/MuncleUscles/verified-ethereum/pull/55) instead recovers a full systematic payload. These are schedule comparisons, not optimality bounds. A full set of target weights needs only `64 × 63` base-field elements (32,256 bytes); one may instead construct one row per requested target. This excludes twiddle tables, additions, table construction, memory traffic and authentication from the operation count. Each counted scalar multiplication is two base-field multiplications for a generic two-limb symbol.

### Scope and prior work

[Lin, Chung and Han](https://arxiv.org/abs/1404.3458) supply the additive FFT; [PR 51](https://github.com/MuncleUscles/verified-ethereum/pull/51) uses its butterflies for systematic encoding. [PR 61](https://github.com/MuncleUscles/verified-ethereum/pull/61) supplies the coset-label interpolation identity for one point. [PR 73](https://github.com/MuncleUscles/verified-ethereum/pull/73) reduces that point-opening bound from 8,393 to 8,365 online field multiplications for any half-mask (8,215 for affine hyperplanes). Those bounds cover one arbitrary symbol-field query; 37,057 here counts symbol-by-base-field products for all 128 symbols of a fixed-grid cell, not an improvement for one point. [PR 35](https://github.com/MuncleUscles/verified-ethereum/pull/35) establishes the concrete field. The contribution here is the arbitrary-mask, cell-valued schedule: move the outer interpolation inside the global low-basis transform, share it across the 128 requested symbols, and account for the reusable work. This is a local reconstruction primitive, **not** permission to skip full-codeword reconstruction and root validation for a pathless wire response, a new security theorem, or an EVM gas benchmark.

The [companion Lean bundle](https://github.com/kimpers/verified-ethereum/blob/23798d4943d622d3417181bcaf9f18685d26379f/research/artifacts/peerdas-one-cell-repair.json) selects `ShiftRepair.correctBytes` (SHA-256 `993c01884a8f866d246517015151c59cf81520a6d67b8740f83e4de7b91e4109`). Local Lean 4.36 checked that either two distinct hash inputs on the supplied and original authentication traces have digests with the same final 31 bytes (the part retained by the versioned commitment), or the same metered pass returns the entire original cell and counts 37,057 products. The [hosted check of the earlier 37,184-product version](https://github.com/MuncleUscles/verified-ethereum/actions/runs/47556103164) timed out; this submission is a research note, not a claim of hosted formal certification. [Merged PR 74](https://github.com/MuncleUscles/verified-ethereum/pull/74) used this PR's earlier interpolation identity for its batch algorithm; the batch result is theirs.

### Reproduction (Python 3, standard library)

This counts online scalar products at zero and one except for the explicitly omitted zero-origin branch. On a small grid the check exhausts all half masks, every missing cell, and the monomial basis (sufficient by linearity). A separate fixed-profile check compares all 128 output symbols with direct sparse monomial evaluation up to degree 8191 on a noncontiguous mask. The reference never uses the FFT or mask interpolation. Integers pack the two little-endian limbs in the draft's order.

```python
from itertools import combinations
from functools import cache

MASK = (1 << 64) - 1

def mul(x, y):  # Multiply in K, modulo t^64 + t^4 + t^3 + t + 1.
    r = 0
    while y:
        if y & 1: r ^= x
        x = ((x << 1) & MASK) ^ (0x1b if x >> 63 else 0)
        y >>= 1
    return r

def power(x, n):
    r = 1
    while n:
        if n & 1: r = mul(r, x)
        x = mul(x, x)
        n >>= 1
    return r

def inv(x):
    assert x
    return power(x, (1 << 64) - 2)

def scale(x, s):
    return mul(x & MASK, s) | (mul(x >> 64, s) << 64)

@cache
def sub(j, a):
    if not j: return a
    b = sub(j-1, a)
    return mul(b, b ^ sub(j-1, 1 << (j-1)))

@cache
def twist(j, a):
    return mul(sub(j, a), inv(sub(j, 1 << j)))

def repair(rows, h, e):
    cols = tuple(rows)
    w = 1 << h
    assert rows and all(len(row) == w for row in rows.values())
    if e in rows: return rows[e], 0
    bs = [sub(h, c*w) for c in cols]
    t = sub(h, e*w)
    def weight(i):
        n = d = 1
        for j, b in enumerate(bs):
            if j != i: n, d = mul(n, t ^ b), mul(d, bs[i] ^ b)
        return mul(n, inv(d))
    weights = [weight(i) for i in range(1,len(cols))]  # mask/grid only
    steps = 0
    def times(x, s):
        nonlocal steps
        steps += 1
        return scale(x, s)
    def trans(v, a, j, inverse):
        if not j: return v
        m = 1 << (j-1)
        u = twist(j-1, a)  # grid only, can be tabulated before repair
        l, r = v[:m], v[m:]
        if inverse:
            l, r = trans(l,a,j-1,True), trans(r,a+m,j-1,True)
            r = [x^y for x,y in zip(l,r)]
        if inverse or a != 0: l = [x^times(y,u) for x,y in zip(l,r)]
        if inverse: return l+r
        return trans(l,a,j-1,False)+trans([x^y for x,y in zip(l,r)],a+m,j-1,False)
    pivot = trans(rows[cols[0]],(cols[0]^e)*w,h,True)
    z = pivot.copy()
    for c, wt in zip(cols[1:],weights):
        for i,x in enumerate(trans(rows[c],(c^e)*w,h,True)):
            z[i] ^= times(pivot[i]^x, wt)
    out = trans(z,0,h,False)
    return out,steps

def check(cols, h, e, poly, cost):
    w = 1 << h
    def cell(c): return [poly(c*w+i) for i in range(w)]
    rows = {c:cell(c) for c in cols}
    got,n = repair(rows,h,e)
    assert got == cell(e) and n == cost

for cs in combinations(range(4),2):
    for e in set(range(4))-set(cs):
        for n in range(8):
            check(cs,2,e,lambda x:scale((9<<64)|11,power(x,n)),13)

def sparse(x):
    return scale((0x72<<64)|0xa5,power(x,8191)) ^ scale((0xda<<64)|7,power(x,4096)) ^ x ^ 123

cs = tuple((37*i+7)%128 for i in range(64))
check(cs,7,next(c for c in range(128) if c not in cs),sparse,37057)
print('96 small basis/mask/target cases; 128 full-profile symbols; 37057 online multiplications')
```
