# Exact byte-length spectrum of a leanVM Merkle phase

Verified Ethereum goal 5. For the pinned [Lean wire reader](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L127-L204), fix the query count (q), number of distinct positions (k), tree height (h), leaf width (w), and stored row width (r). Assume (1≤ k≤ q≤256), (0≤ h≤32), (k≤ 2^h), and (0≤ r≤ w≤64).

Put (B=16+4q+8kr). If (h=0), the only possible phase length is (B). For (h ≥ 1), the exact set of phase lengths is (B+32s) for every integer (s) in the inclusive range

```text
2 - k + sum(ceil(k / 2^(h-i)), i = 1..h-1)
    <= s <=
2 - k + sum(min(k, 2^i), i = 1..h-1).
```

This is a test for whether a proposed length is attainable for the fixed dimensions across choices of query positions. Once the actual positions are known, the parser instead has one exact length.

## Derivation

Let (n_i) count occupied nodes at depth (i) from the root. Then (n_0=1), (n_h=k), and (n_i≤ n_{i+1}≤ 2n_i). Conversely, every integer sequence satisfying these constraints is realizable. At depth (i), give (n_{i+1}-n_i) of the occupied parents two children and the rest one. The depth-(h) nodes are the required distinct positions. To reach (q) queries, repeat any position as needed. For (r>0), use a canonical field word 1 in the first stored column of one row and fill the remaining words with zeros. For (r=0), use empty stored rows. Both choices satisfy the row-width guard.

The carried digests between depths (i) and (i+1) occupy exactly the missing child slots of occupied parents, so their count is (2n_i-n_{i+1}). Summing gives (s=2-k+Σ n_i (i = 1..h−1)). The query and dimension headers cost (16+4q) bytes and the distinct rows cost (8kr). The reader consumes 32 bytes per carried digest. Arbitrary digest bytes suffice for the syntactic length claim.

The componentwise minimum is (L_i=ceil(k / 2^(h−i))), forced by the remaining descendant capacity, and the componentwise maximum is (U_i=min(k,2^i)), forced by the count of leaves and the tree width. Both vectors satisfy the adjacent-level constraints. For a feasible vector below (U), take the first index (i) with (n_i<U_i). Its predecessor is at (U_{i-1}), so (n_i<2n_{i-1}). If necessary advance to the last index (j) with (n_j=n_i) in that constant run. The run ends before (h) because (n_i<U_i≤ k). Increment (n_j) by one. There is room below its successor, and if (j>i), its equal positive predecessor gives room under the doubling constraint. Since (U_j ≥ U_i), the increment stays at or below (U_j). Each step increases (s) by exactly one, so the walk from (L) to (U) realizes every intervening length.

## Reproduction

The following Python code enumerates every nonempty leaf set through height four. It counts carried siblings directly using the parser's XOR rule, independently of the occupied-node sum.

```python
from itertools import combinations

for h in range(5):
    for k in range(1, (1 << h) + 1):
        counts = set()
        for positions in combinations(range(1 << h), k):
            nodes = set(positions)
            carried = 0
            for _ in range(h):
                carried += sum((node ^ 1) not in nodes for node in nodes)
                nodes = {node >> 1 for node in nodes}
            counts.add(carried)
        lo = 0 if h == 0 else 2 - k + sum(
            (k + (1 << (h - i)) - 1) >> (h - i) for i in range(1, h)
        )
        hi = 0 if h == 0 else 2 - k + sum(min(k, 1 << i) for i in range(1, h))
        assert counts == set(range(lo, hi + 1)), (h, k, counts, lo, hi)
        if (h, k) == (3, 3):
            assert {76 + 32 * s for s in counts} == {140, 172, 204}
print("All 31 height/count pairs passed")
```

For (q=k=3,h=3,w=r=2), the lengths are 140, 172 and 204 bytes. This gives both the bounds and an exact 32-byte step for constructing phase-length fixtures with constant query and row dimensions.

## Relation to prior work

The [earlier phase-bound note](https://github.com/MuncleUscles/verified-ethereum/blob/research/research/notes/leanvm-wire-prefix-and-phase-bound.md) establishes the missing-child-slot count and a single global maximum. This extension conditions on the header dimensions and proves attainability for every aligned intermediate length. Upstream [oneEncoding](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/OneEncoding.lean#L2009-L2034) proves canonical encoding for decoded proofs. The result here concerns syntactic phase length. Protocol-specific query generation, Merkle authentication, and Lean kernel verification are outside its scope.
