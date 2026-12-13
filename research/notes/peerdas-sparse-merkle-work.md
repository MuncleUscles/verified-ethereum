# Tight Merkle hash-work bounds for sparse PeerDAS responses

The pinned EIP-8479 draft authenticates 1–63 returned cells per blob using separate seven-sibling paths. The cell digest is Keccak-256 of the 2,048-byte cell and each parent hashes the ordered pair of 32-byte child digests. This note gives exact acceptance-preserving reuse for the receiver and tight layout bounds on the parent calls for paths from one tree. [Blob binding](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L81-L114) · [Sparse response](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L426-L436) · [Ordered path computation](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L539-L557)

## Preserve each path check

After the usual mask, shape and width checks, process all paths in reference order. At height j from the leaves (j = 1 through 7 for a parent), the key for the next parent hash is

    (j, column_index >> j, left_digest, right_digest).

Keep the cache local to the blob. Form the ordered pair from the running digest and the supplied sibling using the reference position bit. A hit reuses the exact deterministic hash on that pair. A miss hashes that pair and stores its output. In either case, proceed to the next sibling and compare the final value to the signed commitment. In particular, two paths at the same coordinate with differing pairs are processed with distinct keys. A cache indexed solely by position could skip evidence that the reference loop would read.

Induction over each path proves equality of the running digest at every level with the uncached verifier. A hit supplies the same value as hashing the same 64 bytes now, and a miss performs precisely the reference step. This preserves acceptance or rejection even for inconsistent supplied paths, without a cryptographic collision assumption. Validate all fixed-width fields and maintain per-response cache limits before allocating. On arbitrary input there are at most 7k entries for k supplied paths because the loop issues at most 7k parent queries.

## Exact count on tree-consistent paths

If all supplied paths come from the same tree as the supplied cells, they share the same ordered child digests at every common parent coordinate. Therefore the coordinate-and-input cache executes exactly one parent hash for each distinct ancestor. A repeated digest at another coordinate cannot change this count. For a set S of k distinct returned columns define

    W(S) = sum(j = 1..7) |{i >> j : i in S}|.

The number of height-j nodes is 128 / 2^j. Each contains at most 2^j selected leaves, and each touched node needs at least one selected leaf. Hence

    sum(j = 1..7) ceil(k / 2^j) <= W(S)
                                <= sum(j = 1..7) min(k, 128 / 2^j).

Both extremal bounds hold simultaneously at all heights. The consecutive prefix S = {0, ..., k−1} touches exactly ceil(k / 2^j) bins of width 2^j. For the upper bound choose the first k indices in seven-bit reversal order. Taking the high 7−j bits of the reversed index reverses the low 7−j bits of the enumeration counter. For a prefix of k counters, these residues occupy exactly min(k, 2^(7−j)) bins. This proves the bound for every sparse k, not merely powers of two. Placement can therefore change cost at the same response size.

| Returned cells | Minimum parents | Maximum parents | Uncached parents |
| ---: | ---: | ---: | ---: |
| 1 | 7 | 7 | 7 |
| 8 | 11 | 39 | 56 |
| 32 | 33 | 95 | 224 |
| 63 | 64 | 126 | 441 |

At Keccak-256’s 136-byte rate, a 2,048-byte cell takes 16 permutations including padding. Each 64-byte parent takes one. With one leaf hash per supplied cell, the total on tree-consistent paths is 16k+W(S), compared with 23k in the uncached loop. For 63 cells even the least favorable consistent layout saves 315 permutations. The draft’s dense case instead hashes the complete tree, 128×16+127 = 2,175 permutations for the root alone, plus any required Reed–Solomon reconstruction. These counts separate cryptographic work from CPU time, path serialization, and reconstruction. [Keccak padding loop at the leanVM pin](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Keccak.lean#L95-L130)

## Reproduction of the combinatorial bound

```python
def work(indices, height):
    return sum(len({i >> j for i in indices}) for j in range(1, height + 1))


def reverse(i, height):
    return int(f"{i:0{height}b}"[::-1], 2)


for k in range(1, 64):
    low = sum((k + (1 << j) - 1) >> j for j in range(1, 8))
    high = sum(min(k, 128 >> j) for j in range(1, 8))
    assert work(range(k), 7) == low
    assert work([reverse(i, 7) for i in range(k)], 7) == high
assert work([reverse(i, 7) for i in range(63)], 7) == 126
assert work(range(63), 7) == 64
```

PR #24 connects reconstructed or sparse cells to the signed root, PR #33 counts response bytes, and PR #34 counts the calls made by the unmodified leanVM opening loop. This note covers a different receiver operation: reuse of exact hash inputs while verifying the original explicit EIP-8479 paths and its tight layout bounds. It is a written conformance argument with executable combinatorial witnesses, scoped to hash-call counts and with integration benchmarks outside its claims. [PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24) · [PR #33](https://github.com/MuncleUscles/verified-ethereum/pull/33) · [PR #34](https://github.com/MuncleUscles/verified-ethereum/pull/34)
