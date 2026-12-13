# Exact single-row update of leanVM's bus padding correction

Scope: verifier snapshot leanVM d3228718029c792de015f75f469624ba2ac8f080. The result is about the public correction term in bus sumcheck initialization with a fixed aligned layout.

## Statement

For a table block of width w variables, let a be its aligned base index, n its number of active rows, p the stack evaluation point and g the block form evaluated at its fixed padding tuple. Hold the layout, point and form fixed. If 0 <= n <= m <= 2^w, changing this block's cutoff from n to m changes the public correction by

    (g + 1) * sum_{j=n}^{m-1} eq(p, a + j).

Indices are least-significant bit first. For one row, this is one stack equality evaluation, with no suffix evaluation or division. It includes m = 2^w. If g = 1, the correction is independent of the cutoff.

## Derivation against the implementation

The upstream paper's Weight of a suffix lemma and paddingWeight_eq_padWeight in BusPadding.lean identify the recurrence in Rust padding_weight with the suffix MLE. Write it as P(n) = sum_{j>=n} eq(p_low,j). Then P(2^w)=0, because the cube has no vertex at that index.

In verify_bus_balance, ones_padding depends only on the fixed framework and table block selectors. When comparing two cutoffs, this term and every unchanged block cancel. The remaining difference is selector * (P(n)+P(m)) * (g+1). In the field of characteristic two, the intersection of the two suffixes cancels, leaving exactly the interval [n,m).

For each j < 2^w, alignment gives low bits j and high bits a >> w for a+j. Therefore eq(p,a+j) = selector * eq(p_low,j). Substituting this factorization proves the statement at arbitrary field points, including zeros and ones. No quotient of equality weights is used.

For an independent dense interpretation of both public corrections together, assign value one outside all subcubes, zero in each framework subcube and in active table rows, and g+1 in each padded table row. Its MLE equals ones_padding + padding_rows: selectors remove the one baseline on occupied subcubes, then the suffix weights insert the padded-row correction. The known framework contribution and the symbolic forms handled by table sumcheck are separate terms in the Rust implementation.

## Verification and limits

The companion experiment checks 5,022 suffix cases over GF(4) on widths zero through four and 15,360 cases on a stacked cube with two differently sized table blocks, one framework block, and an uncovered row. It compares the Rust recurrence, transcribed in Python, with a dense multilinear sum and tests the adjacent-update identity at all evaluation points in the test field. This includes non-Boolean points. The algebraic proof applies in characteristic two independently of the experiment.

The result gives a diagnostic and an incremental computation when two cutoffs are evaluated at the same point and form. It assumes disjoint aligned placements and valid cutoffs. There is no claim of an optimization for the current single-cutoff execution, Rust binary conformance, or soundness for the full bus argument.

## Sources

- [Rust suffix fold and placement](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/multilinear.rs)
- [Rust bus correction](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/bus.rs)
- [Upstream Lean theorem for the suffix fold](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Protocol/EndToEnd/Front/BusPadding.lean)
- [Upstream paper's suffix lemma](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/doc/leanvm/body/03-proving-primitives.tex)
- [Verified Ethereum PR #118](https://github.com/MuncleUscles/verified-ethereum/pull/118) studies block placement and selectors; the cutoff law conditions on a fixed placement.

## Reproduction

```python
"""Exhaustive small-cube checks of pinned leanVM suffix and bus corrections."""

from itertools import product


def mul(a, b):
    """GF(4), with t² = t + 1. Addition is XOR."""
    a0, a1 = a & 1, a >> 1
    b0, b1 = b & 1, b >> 1
    carry = a1 & b1
    return (a0 & b0 ^ carry) | (((a0 & b1) ^ (a1 & b0) ^ carry) << 1)


def suffix_fold(point, n):
    # Same low-bit-first recurrence as pinned Rust padding_weight.
    pad = 1
    for k, r in enumerate(point):
        b = n >> k & 1
        pad = mul(1 ^ b, r) ^ mul(1 ^ b ^ r, pad)
    return mul(1 ^ (n >> len(point) & 1), pad)


def equality(point, index):
    weight = 1
    for k, r in enumerate(point):
        weight = mul(weight, r if index >> k & 1 else 1 ^ r)
    return weight


def dense_mle(point, values):
    answer = 0
    for index, value in enumerate(values):
        answer ^= mul(value, equality(point, index))
    return answer


def check_adjacent_suffixes():
    checked = 0
    for width in range(5):
        size = 1 << width
        for point in product(range(4), repeat=width):
            for n in range(size + 1):
                expected = dense_mle(point, [int(x >= n) for x in range(size)])
                assert suffix_fold(point, n) == expected, (point, n)
                if n < size:
                    assert suffix_fold(point, n) ^ suffix_fold(point, n + 1) == equality(point, n)
                checked += 1
    return checked


def check_bus_rows():
    # Two table blocks, a one-row framework block and an uncovered row.
    blocks = ((0, 2), (6, 1))
    checked = 0
    for point in product(range(4), repeat=3):
        for n0, n1, g0, g1 in product(range(5), range(3), range(4), range(4)):
            expected = [1] * 8
            expected[4] = 0
            correction = 1 ^ equality(point, 4)
            for (base, width), n, g in zip(blocks, (n0, n1), (g0, g1)):
                selector = equality(point[width:], base >> width)
                correction ^= selector
                correction ^= mul(mul(selector, suffix_fold(point[:width], n)), g ^ 1)
                for row in range(1 << width):
                    expected[base + row] = int(row >= n) * (g ^ 1)
                if n < 1 << width:
                    marginal = mul(mul(selector, g ^ 1),
                                   suffix_fold(point[:width], n) ^ suffix_fold(point[:width], n + 1))
                    assert marginal == mul(equality(point, base + n), g ^ 1)
            assert correction == dense_mle(point, expected), (point, n0, n1, g0, g1)
            checked += 1
    return checked


if __name__ == "__main__":
    print(f"Suffix cases: {check_adjacent_suffixes()}")
    print(f"Stacked bus cases: {check_bus_rows()}")
```
