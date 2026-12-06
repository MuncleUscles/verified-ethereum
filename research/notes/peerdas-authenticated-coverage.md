# Partial PeerDAS coverage and fixed-pattern sampling

Pinned EIP-8479 checks each partial-column cell against the commitment selected by its bitmap. A successful message can contain only some of a column's blobs. This note composes those checks into receiver coverage, then identifies the exact event needed for a fixed-pattern sampling calculation. [Pinned verifier](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L592-L643)

Fix a validated partial-message group and its ordered commitment list C of length b>0. Maintain an initially empty map indexed by (blob index, column index). Check the column bound, bitmap length, popcount and both list lengths first. Enumerate set bits in ascending order and verify each cell against C at that bit's index. Merge only after every check passes. Existing equal bytes are idempotent; reject conflicts. Scope the map to the exact group and ordered commitments.

Induction on admitted messages proves that each stored entry passed its reference cell check, and its key set is exactly the union of admitted message keys. Equal duplicates add no evidence. A conflict-free collection yields the same map in any order. Splitting a partial column into disjoint bitmaps preserves this map, as does replacing a collection that covers every blob at one index by a full column with the same cells and paths. These are deterministic properties of the verifier and union, with no collision assumption needed.

Write K_i for the known distinct columns of blob i. The complete-column set is intersection_i K_i. An all-bits partial message adds one column per blob and retains all paths, as the draft requires. The count of messages alone cannot establish a count of distinct columns for each blob. Each blob is ready for an attempt at the specified reconstruction when |K_i|>=64. All blobs are ready when min_i |K_i|>=64. Their reconstruction and consistency/root checks must still succeed. This can hold with no complete column: take two blobs with K_0={0,...,63} and K_1={64,...,127}. Knowing at least 64 complete columns implies readiness for all blobs. The reverse implication fails by that example. [Reconstruction](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L430-L436)

For a fixed serving pattern let M_i be the missing column set for blob i. Suppose a receiver chooses an s-element uniform subset S of the 128 columns and requires an authenticated cell for every blob in a nonempty set I at every selected column. Let U be union_(i in I) M_i and u=|U|. Success is exactly S intersect U = empty, with probability binom(128-u,s)/binom(128,s), taking binom(n,s)=0 for n<s. This follows by counting the s-subsets of the complement. Sampling with independent replacement instead gives ((128-u)/128)^s. Without replacement the ratio is at most that quantity, since each successive factor (128-u-j)/(128-j) is at most (128-u)/128.

The blobs' success events share S. Two blobs each missing 64 columns have per-blob success 1/2 at s=1. If their missing sets agree, joint success is 1/2; if they are complementary, joint success is zero. Multiplying the marginals gives neither answer. More generally, if only the missing counts m_i are known, max_i m_i <= u <= min(128,sum_i m_i). The success ratio decreases with u, giving sharp upper and lower probability bounds from these endpoints. Nested missing sets attain the first endpoint; spreading the sets to cover as many columns as possible attains the second. Six blobs missing one column each therefore give bounds binom(122,s)/binom(128,s) and binom(127,s)/binom(128,s).

The draft inherits custody and sampling rules. Uniform subset sampling here is an explicit premise to establish for any actual client, and a fixed serving pattern excludes adaptive replies. Authentication supplies the entry evidence that the calculation consumes. [Inherited rules](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L587-L589) · [Availability assumptions](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L720-L726)

The following reduced example exhaustively checks the sampling identity and duplicate coverage.

~~~python
from itertools import combinations
from math import comb
from fractions import Fraction

N = 8
missing = [{0, 1}, {1, 2, 3}, {6}]
union = set().union(*missing)
for s in range(N + 1):
    samples = list(map(set, combinations(range(N), s)))
    count = sum(not (sample & union) for sample in samples)
    expected = comb(N-len(union), s) if s <= N-len(union) else 0
    assert Fraction(count, len(samples)) == Fraction(expected, comb(N,s))

state = {}
messages = [[(0,0,b"a")],[(1,0,b"b")],[(0,1,b"c")],[(0,0,b"a")]]
for message in messages:
    for i,j,cell in message:
        assert (i,j) not in state or state[i,j] == cell
    state.update({(i,j):cell for i,j,cell in message})
assert len(state) == 3
assert [{j for i,j in state if i==blob} for blob in range(2)] == [{0,1},{0}]
~~~

The hypergeometric identity is standard counting. The integration here ties it to the pinned bitmap verifier's accumulated coverage and retains cross-blob dependence. PR #24 treats guest/cell binding, #33 response bytes and #37 hashing work. The present note addresses evidence accumulation. It leaves actual scheduling, adaptive availability and production implementation for separate work. [PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24) · [PR #33](https://github.com/MuncleUscles/verified-ethereum/pull/33) · [PR #37](https://github.com/MuncleUscles/verified-ethereum/pull/37)
