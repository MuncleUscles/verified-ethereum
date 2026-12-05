# Exact sparse Merkle multiproof sizes for LeanDA cells

The [pinned EIP-8479 draft](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L98) hashes 128 cells into an ordered depth-seven Keccak tree. Its [execution-layer Cells response](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L434) requires a separate path per cell below 64 cells and omits paths at or above 64. [PR #33](https://github.com/MuncleUscles/verified-ethereum/pull/33) measures that format. This note bounds a possible shared-proof format using the same signed root and returned column mask.

## Exact helper count

Number levels from the root at level 0 to the leaves at level 7. Let A_j count nodes at level j with a selected descendant. For a nonempty mask with k cells, A_0 = 1 and A_7 = k. At level j+1 there are 2 A_j children of active parents. The A_(j+1) active children are reconstructed from selected cells or earlier steps. The other children are the required helper digests. Summing gives H = 2 + sum(A_j for j = 1 through 6) - k.

Each omitted child heads a disjoint subtree with no selected leaf. One digest suffices to summarize that subtree, and direct bottom-up reconstruction needs a digest for it or enough lower-level data to derive one. This is a minimum in the model where the verifier has only the returned cells and computes the unchanged tree bottom-up using supplied subtree digests.

At level j, ceil(k / 2^(7-j)) <= A_j <= min(k, 2^j). Selecting columns 0 through k-1 attains every lower bound simultaneously by filling consecutive subtrees. Selecting the seven-bit reversals of 0 through k-1 attains every upper bound simultaneously because the depth-j prefixes cycle through all 2^j values before repeating. Substitution gives sharp bounds for every k. For the consecutive mask, the complement is a suffix whose maximal aligned dyadic blocks correspond to the set bits of its length 128 - k. Equivalently, H_min = popcount(128 - k) and H_max = 2 + sum(min(k, 2^j) for j = 1 through 6) - k.

| Returned cells | Minimum helpers | Maximum helpers | Separate-path digests |
| ---: | ---: | ---: | ---: |
| 1 | 7 | 7 | 7 |
| 2 | 6 | 12 | 14 |
| 8 | 4 | 32 | 56 |
| 16 | 3 | 48 | 112 |
| 32 | 2 | 64 | 224 |
| 63 | 2 | 64 | 441 |

## Proposed encoding and scope

The receiver derives helper positions from the returned mask. The sender lists helpers bottom-up, in increasing node index within each level. The decoder requires exactly H 32-byte digests, hashes cells at their selected indices, combines children in left-to-right order, and compares the result with the signed root. [PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24) gives the earlier signed-root and reconstruction treatment. This note analyzes the tree and byte counts for sparse responses. The proposed flat helper list would require a negotiated wire-format change.

A 32-byte digest uses 33 bytes as an RLP string. Seven digests use 231 payload bytes or 233 bytes as a nested path list. For 63 returned cells, the pinned draft's outer authentication list is 14,682 bytes. A flat RLP helper list for the same mask ranges from 68 to 2,115 bytes, saving 12,567 to 14,614 bytes per blob in the authentication field. These sizes exclude enclosing RLP prefixes, transport framing, and cells. At 64 or more returned cells, the draft's reconstruction-based path omission still applies. No runtime or client conformance claim is made.

## Reproduction

Run this Python 3 snippet. A dynamic program enumerates all left/right splits at every subtree size to compute exact extrema, while a separate mask traversal checks both attaining constructions at all 128 nonempty mask sizes. The final assertions check the 63-cell RLP calculations and compare fields at every sparse count.

```python
from functools import cache

@cache
def limits(height, count):
    if height == 0 or count == 0:
        return 0, 0
    half = 1 << (height - 1)
    splits = [(a, count - a) for a in range(max(0, count-half), min(half, count)+1)]
    bounds = [
        tuple(x+y+int(a == 0 or b == 0) for x,y in zip(limits(height-1,a), limits(height-1,b)))
        for a,b in splits
    ]
    return min(lo for lo,hi in bounds), max(hi for lo,hi in bounds)

def helpers(indices):
    active = set(indices)
    total = 0
    for _ in range(7):
        total += sum((i ^ 1) not in active for i in active)
        active = {i // 2 for i in active}
    return total

def reverse7(i):
    return int(f'{i:07b}'[::-1], 2)

for k in range(1, 129):
    lo = (128 - k).bit_count()
    hi = sum(min(k, 1 << j) for j in range(1, 7)) + 2 - k
    assert limits(7, k) == (lo, hi)
    assert helpers(range(k)) == lo
    assert helpers(map(reverse7, range(k))) == hi
    if k in (1, 2, 8, 16, 32, 63, 64, 128):
        print(k, lo, hi, 32*lo, 32*hi, 224*k)

def rlp_list_bytes(payload):
    prefix = 1 if payload <= 55 else 1 + (payload.bit_length()+7)//8
    return payload + prefix

for k in range(1, 64):
    lo, hi = limits(7, k)
    assert rlp_list_bytes(33 * hi) <= rlp_list_bytes(k * rlp_list_bytes(33 * 7))
assert rlp_list_bytes(63 * rlp_list_bytes(33 * 7)) == 14682
assert [rlp_list_bytes(33 * h) for h in limits(7, 63)] == [68, 2115]
```
