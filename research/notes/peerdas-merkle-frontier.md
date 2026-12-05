# Exact sibling-digest bounds for sparse EIP-8479 blob responses

## Scope

The pinned [EIP-8479 draft](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#eth76) uses 128 leaves of 2,048 bytes each, with leaves hashed using Keccak-256 and internal nodes hashed as ordered left and right digests. For an execution-layer response with 1–63 cells, its `BlobCells.authentication_paths` carries seven 32-byte sibling digests per cell. With 64 or more cells, that transport instead requires reconstruction or a full-tree check. The result below concerns only the sparse branch. It quantifies the digest payload of an optional compact representation of the same paths for one blob. The current draft still requires the stated wire format.

## Frontier and path expansion

Let S be the nonempty set of returned column indices, obtained from the existing 16-byte response mask. Define A_j = { floor(i/2^j) : i in S }, the occupied nodes at height j above the leaves. Write k = |S|, N = 128 and h = 7.

At each height j < h, a missing sibling is an unoccupied child of a node in A_(j+1). These missing siblings are the frontier. Their coordinates are determined entirely by the existing mask and can be enumerated by increasing height, then increasing index. The frontier subtrees are disjoint and partition the N−k omitted leaves. A payload carrying their digests in that order does not need to repeat coordinates.

To expand, hash each received cell at its assigned leaf index. Insert the frontier digests at their derived coordinates. Compute occupied parent nodes bottom-up, always hashing left before right. Every sibling required by an ordinary path is either an occupied subtree already computed or a frontier digest. Thus expansion yields exactly the ordinary paths of the underlying tree when fed the corresponding cells and frontier. For verification, require exactly the derived digest count, enforce cell and digest widths, and compare the reconstructed root with the signed blob commitment. Paths that expanded to that same root can then be checked by the draft verifier. This equivalence uses the existing Merkle binding assumption and applies independently to each blob, including when indexed responses use different masks for different transactions.

## Tight bounds

At height j the exact number of added digests is 2|A_(j+1)| − |A_j|. Summing over heights and using |A_h| = 1 gives

`F(S) = 1 − k + sum(|A_j|, j=1..h)`.

The minimum over masks of size k is `popcount(N−k)`. Any frontier partitions N−k into powers of two, so binary carries show that its size is at least the population count. Choosing the prefix of leaf indices 0 through k−1 attains the bound. The unused suffix is partitioned into maximally aligned dyadic intervals of the sizes in the binary expansion of N−k, with the largest intervals nearest the right end.

The maximum is `1 − k + sum(min(k, N/2^j), j=1..h)`. Each level contains at most k occupied nodes and at most N/2^j total nodes. To attain every bound simultaneously, use the h-bit reversals of 0 through k−1 as the selected leaf indices. Occupied ancestors at height j are in bijection with the residues of those original integers modulo 2^(h−j). Consecutive integers starting at zero occupy exactly min(k, 2^(h−j)) residues.

For a uniform k-subset, the expected occupied count at height j is `(N/2^j) * (1 − C(N−2^j,k) / C(N,k))`, where a binomial with an infeasible k is zero. This follows by linearity of expectation on the fixed nodes at height j. The expectation is a random-mask baseline and makes no distribution assumption about EIP-8479 traffic.

| Returned cells | Draft path bytes | Frontier digest bytes, min–max |
| ---: | ---: | ---: |
| 1 | 224 | 224–224 |
| 8 | 1,792 | 128–1,024 |
| 16 | 3,584 | 96–1,536 |
| 32 | 7,168 | 64–2,048 |
| 48 | 10,752 | 64–2,048 |
| 63 | 14,112 | 64–2,048 |

The table excludes RLP overhead and cell data. At 63 cells, a receiver implementing such a format can derive a cap of 2,048 digest bytes before reading any digests. It cannot reuse a frontier across different commitments merely because their column masks match.

## Reproduce

This Python 3 snippet exhaustively checks all nonempty masks up to a 16-leaf tree, then checks the extremal witnesses and table for the 128-leaf tree.

```python
from itertools import combinations

def frontier(n, selected):
    current = set(selected)
    count = 0
    while n > 1:
        count += sum((i ^ 1) not in current for i in current)
        current = {i // 2 for i in current}
        n //= 2
    return count

def bounds(h, k):
    n = 1 << h
    return (n-k).bit_count(), 1-k+sum(min(k, n >> j) for j in range(1, h+1))

for h in range(1, 5):
    n = 1 << h
    for k in range(1, n + 1):
        counts = [frontier(n, xs) for xs in combinations(range(n), k)]
        assert (min(counts), max(counts)) == bounds(h, k)

for k in range(1, 64):
    lo, hi = bounds(7, k)
    assert frontier(128, range(k)) == lo
    assert frontier(128, [int(f'{i:07b}'[::-1], 2) for i in range(k)]) == hi

for k in (1, 8, 16, 32, 48, 63):
    lo, hi = bounds(7, k)
    print(k, 224*k, 32*lo, 32*hi)
```

## Prior work and limitations

[Verified Ethereum PR 37](https://github.com/MuncleUscles/verified-ethereum/pull/37) counts internal parent hashes for cached verification of supplied per-cell paths. This note uses the same tree occupancy but counts the *unoccupied* siblings needed to transmit a frontier instead, gives extremal masks and the uniform-mask expectation, and separates the resulting wire-cost bound from hash work. [PR 33](https://github.com/MuncleUscles/verified-ethereum/pull/33) studies response size at the reconstruction threshold. The standard sparse Merkle multiproof idea is prior art. The contribution is its exact, mask-indexed accounting and path-expansion argument for the pinned sparse response, not a new commitment scheme, production encoding, Lean theorem or Reed–Solomon result.
