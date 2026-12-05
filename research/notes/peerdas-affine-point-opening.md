# A PeerDAS rollup point opening in 8,393 online multiplications

For any 64 of the 128 authenticated columns in the fixed-size EIP-8479 draft, this evaluator returns the blob polynomial at any point of its symbol field. Its straight-line online circuit performs 8,393 field multiplications and zero inversions. PR 42 established the same opening in 24,961 multiplications. The saving is 16,568 multiplications (66.38%) at the same 8,192-symbol input length. Grid and mask preprocessing precede both the query and the payload. Counts include squarings, omit additions, and describe field operations. The draft uses a quadratic extension of a binary field of order 2^64. [Draft at 6884a13](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md) · [PR 42](https://github.com/MuncleUscles/verified-ethereum/pull/42)

## Reconstruct each cell directly at the query point

Write v_j = t^j, where t is the base-field generator. Let H_j be the binary span of v_0 through v_{j−1}. Symbol i denotes the field element with the binary coefficients of i. Cell c consists of the translate K(128c) + H_7, in within-cell bit order. The draft's monic subspace polynomial S_j vanishes exactly on H_j. It is additive, since S_0(X)=X and S_{j+1}(X)=S_j(X)(S_j(X)+c_j) with c_j=S_j(v_j) ≠ 0. Indeed the right side has the required roots on both translates of H_j and the correct monic degree. Squaring and multiplication by a fixed scalar preserve additivity.

At a node covering a+H_{j+1}, let L and R interpolate its two children, both of degree below 2^j. The selector λ(X) = [S_j(X)+S_j(a)]/c_j takes the constant values 0 and 1 on the left and right child respectively. Thus L(X)+λ(X)(R(X)+L(X)) takes every required value and has degree below 2^(j+1). This proves the recursion by uniqueness, starting with constant leaves. At a fixed query z, each internal node takes one multiplication, even when z coincides with a node of the grid. Each of the 64 cells needs 127 blends.

Generate S_j(z) once per level via the draft recurrence. Seven multiplications produce S_7(z). Six more produce the normalized values S_j(z)/c_j for j=1..6. The j=0 denominator equals 1. Add each node's tabulated S_j(a)/c_j as an offset. A memory-constrained implementation can generate these offsets with XOR from 70 base-field elements S_j(v_k)/c_j for 0 ≤ j < 7 and j+1 ≤ k ≤ 13, since the low j+1 bits of every node start are clear. Seven additional elements S_7(v_k) give every column label by XOR.

## Combine any 64 cells

Set b_c = S_7(K(128c)). The labels are pairwise distinct since the domain has disjoint H_7 cosets. Precompute w_c = 1/∏_{d≠c}(b_c+b_d) over the selected columns. Write R_c for the degree-below-128 cell interpolant. Interpolate the 64 values R_c(z) at labels b_c, with target s=S_7(z). Substituting a formal variable X for z, the resulting polynomial is the sum of terms R_c(X) w_c ∏_{d≠c}(S_7(X)+b_d). It has degree at most 127+63·128=8,191 and agrees with all received symbols. Thus it equals the source polynomial whenever the data are authenticated cells of a valid codeword.

Start each leaf with D_c=s+b_c and N_c=w_c R_c(z). Merge siblings by N=N_left D_right+N_right D_left, D=D_left D_right. Induction identifies D with the product over its leaves and N with their omitted-factor sum. Return the root numerator. Skip its unused denominator. The schedule also works with zero D_c when z lies on a selected cell.

| Online work | Multiplications |
| --- | ---: |
| Shared target table | 13 |
| 64 cell reductions | 8,128 |
| Apply 64 mask weights | 64 |
| Two numerator products at each of 63 merges | 126 |
| Denominator products at nonroot merges | 62 |
| Total | **8,393** |

This changes only the field evaluator in the prior rollup-opening analysis. Its Merkle authentication and source low-degree assumptions carry over. It does not measure EVM gas, improve the protocol's security estimate, or claim a minimum. The recursion uses classical additive-subspace interpolation. PR 51 uses additive FFTs for a full systematic encoder, and PR 55 studies whole-blob recovery. The specific change here fuses the within-cell interpolations with the target evaluation, shares the same target table across arbitrary received columns and combines them without division. [PR 51](https://github.com/MuncleUscles/verified-ethereum/pull/51) · [PR 55](https://github.com/MuncleUscles/verified-ethereum/pull/55) · [Lin, Chung and Han](https://arxiv.org/abs/1404.3458)

## Reproduction

Extract the following Python 3.12 block to a file and run it. All six half-column masks in a reduced four-column grid check every monomial basis input plus a dense polynomial. The maximum-size checks use three masks, on-grid and extension-field targets and a degree-8,191 source. Two further checks use arbitrary full-profile cell data against flat barycentric interpolation, independently computing every mask weight from the nodal products on the complete selected grid. Python integers encode the draft's low and high 64-bit limbs. The multiplication counter increments in the online evaluator, including at zero arguments.

```python
"""Direct EIP-8479 field opening; pure Python 3.12. Times and gas are not modeled."""
from random import Random
from itertools import combinations

M = (1 << 64) - 1
# Binary polynomial x^64 + x^4 + x^3 + x + 1, low coefficients little endian.
def base(a,b):
    c = 0
    while b:
        if b & 1: c ^= a
        b >>= 1
        a = (a << 1 & M) ^ (0x1b if a >> 63 else 0)
    return c

def prod(x,y):
    a,b,c,d = x&M, x>>64, y&M, y>>64
    if b == 0 and d == 0: return base(a,c)
    ac,bd = base(a,c),base(b,d)
    cross = base(a^b,c^d)^ac^bd
    return (ac^bd) | ((cross^base(2,bd))<<64)

def power(a,e):
    r = 1
    while e:
        if e&1: r=prod(r,a)
        a=prod(a,a)
        e >>= 1
    return r

def table(mask,h=7):
    width=1<<h
    def subval(x,j):
        for c in constants[:j]: x=prod(x,x^c)
        return x
    constants=[]
    for j in range(h): constants.append(subval(1<<j,j))
    invc=[power(c,(1<<64)-2) for c in constants]
    assert all(prod(c,k)==1 for c,k in zip(constants,invc))
    offsets = [[prod(subval(col*width+i,j),invc[j])
                for col in mask for i in range(0,width,2<<(j))]
               for j in range(h)]
    labels=[subval(col*width,h) for col in mask]
    weights=[]
    for a in labels:
        d=1
        for b in labels:
            if a!=b: d=prod(d,a^b)
        w=power(d,(1<<64)-2)
        assert prod(w,d)==1
        weights.append(w)
    return constants,invc,offsets,labels,weights

def evaluate(z,values,tables):
    constants,invc,offsets,labels,weights=tables
    counter=0
    def times(x,y):
        nonlocal counter
        counter+=1
        return prod(x,y)
    s=z
    for j,c in enumerate(constants):
        alpha=times(s,invc[j]) if j else s
        s=times(s,s^c)
        values=[u ^ times(alpha ^ t,u ^ v)
                for u,v,t in zip(values[::2],values[1::2],offsets[j],strict=True)]
    den=[s^a for a in labels]
    num=[times(x,w) for x,w in zip(values,weights,strict=True)]
    while len(num)>1:
        num=[times(n1,d2)^times(n2,d1)
             for n1,n2,d1,d2 in zip(num[::2],num[1::2],den[::2],den[1::2],strict=True)]
        if len(num)>1:
            den=[times(x,y) for x,y in zip(den[::2],den[1::2],strict=True)]
    return num[0],counter

def horner(x,coeff):
    out=0
    for c in reversed(coeff): out=prod(out,x)^c
    return out

if __name__=='__main__':
    rng=Random(8479)
    small=0
    # All 6 masks of size 2 in a four-column grid, 8 basis vectors each, and
    # an independent dense polynomial. Covers all data by field linearity.
    for mask in combinations(range(4),2):
        t=table(mask,h=2)
        for coeff in [[int(k==m) for k in range(8)] for m in range(8)]+[[rng.getrandbits(128) for k in range(8)]]:
            v=[horner(4*c+i,coeff) for c in mask for i in range(4)]
            for z in [*range(16), rng.getrandbits(128)]:
                got,cost=evaluate(z,v,t)
                assert got==horner(z,coeff)
                small+=1
    # Exact profile. Geometric sums give dense degree 8191 with cheap
    # evaluation at every field point, even x=1, via the binary product.
    coeff0,coeff1 = rng.getrandbits(128),rng.getrandbits(128)
    def reference(x):
        # 1+x+...+x^8191 = (1+x)^8191 in characteristic 2.
        return prod(coeff0,power(1^x,8191)) ^ prod(coeff1,power(x,8189)) ^ x
    masks=[list(range(64)),list(range(1,128,2)),sorted(rng.sample(range(128),64))]
    full=0
    for mask in masks:
        t=table(mask)
        values=[reference(128*c+i) for c in mask for i in range(128)]
        points=[128*mask[0],128*mask[-1]+127,128*next(c for c in range(128) if c not in mask)+53,
                0,1,5<<64,rng.getrandbits(128)]
        for z in points:
            got,cost=evaluate(z,values,t)
            assert got==reference(z) and cost==8393
            full+=1
    # Flat independent barycentric interpolation, without the subspace tables.
    # K(i) + K(j) = K(i xor j) maps the received sample set to itself under
    # any within-cell XOR. The full nodal derivative is constant per cell.
    mask=masks[-1]
    nodes=[128*c+i for c in mask for i in range(128)]
    arbitrary=[rng.getrandbits(128) for _ in nodes]
    nodal_inv=[]
    for c in mask:
        x=c*128
        d=1
        for y in nodes:
            if y!=x: d=base(d,x^y)
        nodal_inv.append(power(d,(1<<64)-2))
    for z in [nodes[65],rng.getrandbits(128)]:
        acc,den=0,1
        for i,x in enumerate(nodes):
            k=z^x
            acc=prod(acc,k)^prod(prod(arbitrary[i],nodal_inv[i//128]),den)
            den=prod(den,k)
        assert evaluate(z,arbitrary,t)==(acc,8393)
    print('Two full-grid checks against independent flat barycentric interpolation passed.')
    print(f'{small} reduced-profile and {full} full-profile evaluations pass; full cost = {cost}.')
```
