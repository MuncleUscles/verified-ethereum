# A rank bound for LeanDA's shared Reed–Solomon challenges

In the pinned EIP-8479 draft, every blob in a transaction receives the same ordered pair of field challenges. For a fixed batch, the probability of a false membership result depends on the common roots of its residual polynomials. This note derives that root set from the guest's multiplication loop and bounds its size by the rank of the batch's error syndromes. [Pinned EIP-8479, challenge derivation and guest validation](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L178-L253)

## From the verifier loop to a syndrome map

Let F be the draft's 128-bit symbol field, and let k = 8192 in the fixed-size draft. The argument also holds for k = 2^m with the same construction and 2k distinct points. Write x_i = K(i), embedded in F, for 0 ≤ i < 2k, in the order in which the guest reads the 16-byte symbols. The first m normalized subspace polynomials are V_j = s_j / s_j(t^j). They have degree 2^j, with nonzero leading coefficients because t^j is outside the span of 1, t, …, t^(j−1).

For a < k let N_a(X) be the product of V_j(X) over the one-bits j of a. An empty product is 1. Expanding the draft's product in its challenge Z yields

```text
L_Z(X) = product_j (1 + Z^(2^j) V_j(X)) = sum_(a < k) Z^a N_a(X).
R_w(Z) = sum_(i < 2k) w_i L_Z(x_i) = sum_(a < k) sigma_a(w) Z^a.
sigma_a(w) = sum_(i < 2k) w_i N_a(x_i).
```

The map w ↦ R_w is linear over F. The polynomial N_a has degree a with a nonzero leading coefficient. Therefore the N_a form a triangular basis of the degree-below-k polynomials. Evaluation at all 2k points is injective on that space, so its transpose, the map w ↦ (sigma_a(w)), has rank k.

Its kernel is the prescribed Reed–Solomon code. To see containment, let w_i = p(x_i) with deg p < k. The full evaluation domain is an additive subspace, and its vanishing polynomial is the linearized polynomial s_(m+1). The recurrence makes its derivative a nonzero constant: s_0' = 1, and s_(j+1)' = s_j(t^j) s_j' in characteristic two. Lagrange interpolation at the 2k points gives

```text
coefficient of X^(2k−1) in h = sum_i h(x_i) / s_(m+1)'(x_i)
```

for deg h < 2k. Apply it to h = p N_a, whose degree is at most 2k−2. The coefficient on the left is zero, and the common nonzero derivative can be cleared. Every codeword is in the kernel. Both spaces have dimension k, so they coincide. This recovers the single-blob syndrome description using the exact basis and ordering of the pinned guest. [Pinned guest recurrence](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L218-L253) · [Prior single-blob certificate, PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24)

## Exact batch acceptance and the rank bound

Let W be the span of the residual polynomials R_w of all blobs in the fixed batch and r = dim W. This is also the rank of their syndrome coefficient rows, or the dimension of their error cosets in the quotient by the Reed–Solomon code. Valid blobs contribute zero rows. If r = 0, all blobs are valid and every challenge pair passes.

For r ≥ 1, let G be the monic greatest common divisor of any basis of W. The basis generates the same polynomial ideal as the full row list, so the choice of basis leaves G unchanged. A field element z is a root of G exactly when all R_w(z) vanish. In particular, keeping the checks separate across blobs gives intersection of their root sets. If the two challenge values are c_0 and c_1, the guest accepts exactly when both are in this common root set.

Write D = deg G. Every element of W is a multiple of G of degree below k. The space of such multiples has dimension k−D by injective multiplication by G on degree-below-(k−D) polynomials. Therefore

```text
# common roots in F ≤ D ≤ k−r.
```

For exact root counting, let S = gcd(G, Z^|F| − Z). The second argument is the squarefree product of all monic linear factors over F, so deg S counts the distinct common roots in F. One way to obtain S uses 128 squarings of Z modulo G, followed by a gcd, avoiding construction of the degree-2^128 polynomial. If G = 1 the root count is already zero.

Under the draft's heuristic of a uniform seed for the fixed signed commitment list, the two 16-byte halves decode as independent uniform draws from F, with replacement. The exact probability for a fixed batch with r ≥ 1 is (deg S)^2 / 2^256. Reusing the pair across blobs yields this square once for the batch. In particular, multiple different words can have the same nonzero syndrome when they differ by a codeword, so counting suspicious blobs alone cannot improve the single-blob bound. [Draft limits and sampling assumptions](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L56-L73) · [Draft security considerations](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L720-L726)

| Syndrome rank | Maximum number of common roots | Maximum ordered pairs at k = 8192 |
| ---: | ---: | ---: |
| 1 | 8,191 | 67,092,481 |
| 2 | 8,190 | 67,076,100 |
| 6 | 8,186 | 67,010,596 |

The bound is sharp for each possible nonzero r. Choose a monic G with k−r distinct linear factors in F. The r polynomials G, ZG, …, Z^(r−1)G lie below degree k, have rank r, and have precisely that joint root set. Surjectivity of the syndrome map supplies an abstract word for each polynomial. Equality also has a precise characterization. If the joint root set has k−r elements, its monic product divides every polynomial in W. The resulting degree-bounded space of multiples has dimension r, so it must equal W.

## Reproduction on a reduced instance

The code below checks two synthetic 8-symbol words with k = 4. It uses the base-field subset of the pinned field, where the high limb is zero, and the same two factors in the verifier product. The two residuals are G and ZG with G = (Z + 3)(Z + 5) = Z² + 6Z + 15 in the bit-vector representation. Both roots are in the base field and the degree certifies there are exactly two in the full extension.

```python
def mul(a, b):
    out = 0
    while b:
        if b & 1:
            out ^= a
        b >>= 1
        a <<= 1
        if a >> 64:
            a ^= (1 << 64) | 0x1B
    return out


def power(a, exponent):
    result = 1
    while exponent:
        if exponent & 1:
            result = mul(result, a)
        a = mul(a, a)
        exponent >>= 1
    return result


inv6 = power(6, (1 << 64) - 2)
words = [[8, 6, 3, 2, 0, 0, 0, 0], [8, 14, 11, 13, 0, 0, 0, 0]]


def syndrome(word):
    out = [0] * 4
    for x, symbol in enumerate(word):
        v1 = mul(mul(x, x ^ 1), inv6)
        for a, weight in enumerate((1, x, v1, mul(x, v1))):
            out[a] ^= mul(symbol, weight)
    return out


def draft_residual(word, z):
    out = 0
    for x, symbol in enumerate(word):
        v1 = mul(mul(x, x ^ 1), inv6)
        weight = mul(1 ^ mul(z, x), 1 ^ mul(mul(z, z), v1))
        out ^= mul(symbol, weight)
    return out


assert [syndrome(word) for word in words] == [[15, 6, 1, 0], [0, 15, 6, 1]]
assert {z for z in range(16) if all(draft_residual(w, z) == 0 for w in words)} == {3, 5}
assert all(draft_residual([1] * 8, z) == 0 for z in range(16))
assert [(8192 - r) ** 2 for r in (1, 2, 6)] == [67092481, 67076100, 67010596]
```

## Scope and prior work

PR #24 proves the fixed single-word zero-set bound and connects the guest to a signed cell opening. This note extends that analysis to the exact conjunction across blobs, gives the rank bound and its equality criterion, and reproduces a small instance of the pinned recurrence. The probability statement assumes a fixed batch and a uniform seed, with the draft's host derivation and blob binding in place. Adaptive choice of commitments, quantum oracle access, STARK extraction and actual PeerDAS availability each require separate arguments. The full proof here is algebraic and the executable example checks the reduced instance. [Prior certificate, PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24) · [Draft host binding to EIP-8288](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L330-L365)
