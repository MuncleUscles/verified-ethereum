# Batched erasure repair for fixed-size EIP-8479 PeerDAS

The [pinned draft](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md) represents a degree-below-8,192 polynomial over its symbol field F by 16,384 evaluations, in 128 cells of 128 symbols each. We recover all 64 missing cells from any 64 correct cells with **292,642 online F-by-K products** and zero online inversions, where K is the draft's degree-64 binary base field.

## Reduction

Cell c evaluates at a_c + H with a_c = K(128c) and H the span of the first seven binary basis vectors. The monic subspace polynomial s of H is additive, so b_c = s(a_c) labels the coset. The labels are distinct since s has kernel H and the offsets have their low seven bits zero.

Use [PR #72](https://github.com/MuncleUscles/verified-ethereum/pull/72)'s interpolation identity. R_c is the degree-below-128 polynomial for cell c in the global variable X. L_c is the Lagrange cardinal polynomial for b_c among the received labels. Then P(X) = sum_c L_c(s(X)) R_c(X). This agrees on the 8,192 received points and has degree at most 63 × 128 + 127. On target cell e, the scalar L_c(b_e) is constant. Therefore all target coefficient rows are W R with W[e,c] = L_c(b_e) in K and R[c,j] the j-th coefficient of R_c in the common subspace-polynomial basis.

For the transforms, the normalized draft polynomial V_j satisfies V_j(X) + V_j(a) = 0 on the left child of a + H_(j+1) and 1 on the right. If A,B are the child polynomials, expand A + (V_j(X) + V_j(a))(A+B). Its low and high coefficient blocks are A + V_j(a)(A+B) and A+B. Splitting reverses that identity. This takes 64 products per level for seven levels in either direction. Left-first traversal gives index order K(128c+j), and the two little-endian limbs give the draft's byte order.

## Cost

Tile W R with b × b square blocks for power-of-two b dividing the matrix dimensions. [Strassen's identity](https://doi.org/10.1007/BF02165411) applies because scaling F by K is bilinear. Differences become XOR. For m target rows the count, including both transforms, is 28,672 + 448m + (m/b)(64/b)(128/b)7^log2(b). For other target counts, split the rows into power-of-two groups and share the input transforms.

| Targets | PR #72 repeated | Batch, b = m |
| ---: | ---: | ---: |
| 2 | 45,696 | 43,904 |
| 8 | 96,768 | 76,160 |
| 32 | 301,056 | 177,464 |
| 64 | 573,440 | 292,642 |

At 64 targets the two panels each use 7^6 products. The total is 51,422 fewer counted products than [PR #55](https://github.com/MuncleUscles/verified-ethereum/pull/55)'s locator-derivative decoder. One F-by-K product is two K products. The panel products also use 984,126 symbol XORs, from 13(b/2)^2 per internal node, plus left-side base-field sums. The comparison counts operations. Latency needs a separate benchmark.

For k received labels, form D_c = product of b_c + b_d for d != c using k(k−1) products. Batch inversion uses 3(k−1) products and one inverse. A prefix and suffix scan for each target gives every numerator excluding its own factor, at 4k−2 products per row including scaling by inverse denominators. At k = m = 64 this is 20,477 K products and one K inversion. Fixed-grid coefficients are tabulated separately.

The novelty is tiling the shared-input, multi-target repair. PR #72 computes targets separately, and [PR #61](https://github.com/MuncleUscles/verified-ethereum/pull/61) and [PR #73](https://github.com/MuncleUscles/verified-ethereum/pull/73) address point openings. The receiver still compares all supplied cells with the reconstruction and verifies the full root for pathless responses. The evidence below is mathematical and executable.

## Reproduce

Run the Python 3 block. It checks all small half-masks on monomials, then byte equality and product counts for batches of 8 and 64 fixed-profile outputs against direct polynomial evaluation.

```python
from functools import cache
from itertools import combinations
from random import Random

MASK = (1 << 64) - 1
MOD = (1 << 64) | 0x1b

def multiply(a, b):
    result = 0
    while b:
        if b & 1:
            result ^= a
        a <<= 1
        if a >> 64:
            a ^= MOD
        b >>= 1
    return result

def power(a, n):
    result = 1
    while n:
        if n & 1:
            result = multiply(result, a)
        a = multiply(a, a)
        n >>= 1
    return result

@cache
def inverse(a):
    assert a
    return power(a, MASK - 1)

@cache
def subspace(j, x):
    if j == 0:
        return x
    u = subspace(j - 1, x)
    return multiply(u, u ^ subspace(j - 1, 1 << (j - 1)))

@cache
def twist(j, x):
    return multiply(subspace(j, x), inverse(subspace(j, 1 << j)))

def xor_matrix(a, b):
    return [[x ^ y for x, y in zip(ar, br)] for ar, br in zip(a, b)]

def square_product(a, b, scale):
    n = len(a)
    if n == 1:
        return [[scale(a[0][0], b[0][0])]]
    h = n // 2
    def split(matrix):
        return tuple([row[c:c+h] for row in matrix[r:r+h]]
                     for r in (0, h) for c in (0, h))
    a11, a12, a21, a22 = split(a)
    b11, b12, b21, b22 = split(b)
    add = xor_matrix
    p1 = square_product(add(a11, a22), add(b11, b22), scale)
    p2 = square_product(add(a21, a22), b11, scale)
    p3 = square_product(a11, add(b12, b22), scale)
    p4 = square_product(a22, add(b21, b11), scale)
    p5 = square_product(add(a11, a12), b22, scale)
    p6 = square_product(add(a21, a11), add(b11, b12), scale)
    p7 = square_product(add(a12, a22), add(b21, b22), scale)
    c11 = add(add(p1, p4), add(p5, p7))
    c12 = add(p3, p5)
    c21 = add(p2, p4)
    c22 = add(add(p1, p2), add(p3, p6))
    return [x + y for x, y in zip(c11, c12)] + [x + y for x, y in zip(c21, c22)]

def repair_many(received, targets, height, tile):
    width = 1 << height
    columns = list(received)
    assert tile > 0 and tile & (tile-1) == 0
    assert len(columns) % tile == width % tile == len(targets) % tile == 0
    assert len(set(targets)) == len(targets) and not (set(targets) & set(columns))
    steps = 0

    def scale(a, x):
        nonlocal steps
        steps += 1
        return multiply(a, x & MASK) | (multiply(a, x >> 64) << 64)

    def transform(v, offset, level, inverse_transform):
        if level == 0:
            return v
        m = 1 << (level - 1)
        u = twist(level - 1, offset)
        left, right = v[:m], v[m:]
        if inverse_transform:
            left = transform(left, offset, level - 1, True)
            right = transform(right, offset ^ m, level - 1, True)
            diff = [x ^ y for x, y in zip(left, right)]
            return [x ^ scale(u, y) for x, y in zip(left, diff)] + diff
        first = [x ^ scale(u, y) for x, y in zip(left, right)]
        second = [x ^ y for x, y in zip(first, right)]
        return (transform(first, offset, level - 1, False)
                + transform(second, offset ^ m, level - 1, False))

    # Weights depend only on the mask and targets. Count their base-field
    # operations separately from the payload operations.
    preparation = 0
    def prepare_mul(a, b):
        nonlocal preparation
        preparation += 1
        return multiply(a, b)

    labels = [subspace(height, column * width) for column in columns]
    denominators = [1] * len(labels)
    for i, x in enumerate(labels):
        for j in range(i):
            difference = x ^ labels[j]
            denominators[i] = prepare_mul(denominators[i], difference)
            denominators[j] = prepare_mul(denominators[j], difference)

    prefix = [denominators[0]]
    for d in denominators[1:]:
        prefix.append(prepare_mul(prefix[-1], d))
    suffix_inverse = inverse(prefix[-1])
    inverse_d = [0] * len(labels)
    for i in range(len(labels) - 1, 0, -1):
        inverse_d[i] = prepare_mul(prefix[i-1], suffix_inverse)
        suffix_inverse = prepare_mul(suffix_inverse, denominators[i])
    inverse_d[0] = suffix_inverse

    def lagrange_row(target):
        x = subspace(height, target * width)
        factors = [x ^ label for label in labels]
        prefix = [1]
        for factor in factors[:-1]:
            prefix.append(prepare_mul(prefix[-1], factor))
        weights = [0] * len(labels)
        suffix = 1
        for i in range(len(labels) - 1, -1, -1):
            excluded = prepare_mul(prefix[i], suffix)
            weights[i] = prepare_mul(excluded, inverse_d[i])
            if i:
                suffix = prepare_mul(suffix, factors[i])
        return weights

    left = [lagrange_row(t) for t in targets]
    right = [transform(received[c], c * width, height, True) for c in columns]
    result = [[0] * width for _ in targets]
    for i in range(0, len(targets), tile):
        for k in range(0, len(columns), tile):
            block_left = [row[k:k+tile] for row in left[i:i+tile]]
            for j in range(0, width, tile):
                block_right = [row[j:j+tile] for row in right[k:k+tile]]
                product = square_product(block_left, block_right, scale)
                for r, row in enumerate(product):
                    for c, value in enumerate(row):
                        result[i+r][j+c] ^= value
    recovered = [transform(v, t * width, height, False)
                 for v, t in zip(result, targets)]
    return recovered, steps, preparation

def long_product(left, right):
    # Polynomial long multiplication and reduction, independent of the butterfly code.
    polynomial = 0
    while right:
        bit = right & -right
        polynomial ^= left << (bit.bit_length() - 1)
        right ^= bit
    while polynomial >> 64:
        polynomial ^= MOD << (polynomial.bit_length() - 65)
    return polynomial

def reference_power(a, n):
    if not n:
        return 1
    half = reference_power(a, n // 2)
    square = long_product(half, half)
    return long_product(square, a) if n & 1 else square

def direct_polynomial(x, terms):
    lo = hi = 0
    for degree, coefficient in terms.items():
        monomial = reference_power(x, degree)
        lo ^= long_product(monomial, coefficient & MASK)
        hi ^= long_product(monomial, coefficient >> 64)
    return lo | (hi << 64)

def expected_count(cols, targets, width, height, tile):
    return ((cols + targets) * height * (width // 2)
            + (cols // tile) * (targets // tile) * (width // tile)
            * 7 ** (tile.bit_length() - 1))

def check(height, cols, targets, tile, terms):
    width = 1 << height
    def direct_row(col):
        return [direct_polynomial(col * width + j, terms) for j in range(width)]
    lookup = {col: direct_row(col) for col in cols}
    recovered, steps, preparation = repair_many(lookup, targets, height, tile)
    assert steps == expected_count(len(cols), len(targets), width, height, tile)
    k, m = len(cols), len(targets)
    assert preparation == k*(k-1) + 3*(k-1) + m*(4*k-2)
    actual_bytes = [b''.join(x.to_bytes(16, 'little') for x in row) for row in recovered]
    expected_bytes = [b''.join(x.to_bytes(16, 'little') for x in direct_row(col)) for col in targets]
    assert actual_bytes == expected_bytes
    return steps, preparation

for columns in combinations(range(4), 2):
    missing = sorted(set(range(4)) - set(columns))
    for degree in range(8):
        check(2, columns, missing, 2, {degree: (11 << 64) | 9})

rng = Random(8479)
known = sorted(rng.sample(range(128), 64))
missing = sorted(set(range(128)) - set(known))
terms = {0: 123, 1: 31 << 64, 127: 4, 4096: (37 << 64) | 41,
         8191: (0xda << 64) | 0xa5}
assert check(7, known, missing[:8], 8, terms) == (76160, 6253)
assert check(7, known, missing, 64, terms) == (292642, 20477)
print('48 small monomial/mask cases passed; 8 and 64 fixed-profile cells match byte for byte.')
print('64 targets: 292,642 online symbol-by-base-field products; 20,477 preparation products.')
```
