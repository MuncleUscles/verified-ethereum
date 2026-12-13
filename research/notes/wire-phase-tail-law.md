# Exact byte-budget tails for a leanVM wire phase with repeated queries

In a height-16 tree, draw eight query positions independently and uniformly with replacement. Fix the transmitted row width at four words. The smallest byte budget covering at least 99% of phases is **3,600 bytes**. At that budget about 0.2403% of phases exceed it. One byte lower, about 3.6049% exceed it. These values describe a controlled parser benchmark. They depend on the sampling law.

## What the parser counts

At the pinned revision, a phase carries four u32 header fields and a u32 for each of the q positions in sampling order. The reader sorts and deduplicates positions to determine how many rows to read, then consumes a 32-byte digest for each missing sibling of an occupied node. Fix a legal transmitted row width w and a leaf width at least w. A valid row payload can always be chosen, for example by setting the first transmitted word to one when w is positive. For d distinct positions and s carried siblings, the phase occupies 16 + 4q + 8wd + 32s bytes. [Pinned readPhase and readCarriedSiblings](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L134-L190) and [prior exact length and extremal bound](https://github.com/MuncleUscles/verified-ethereum/blob/a73398cccb1ca6ed08fe1c902524dde6475d1448/research/notes/leanvm-wire-prefix-and-phase-bound.md).

The d rows and s siblings depend on the same query positions. Sampling distinct positions changes the experiment. Taking expectations alone also discards the jump in the exceedance probability at a budget. [Prior distinct-set mean](https://github.com/MuncleUscles/verified-ethereum/pull/284).

## Count ordered query tuples by payload length

Let F(h,q) be a polynomial whose coefficient at x^b counts the ordered q-tuples of leaves in a height-h subtree that require b row and sibling bytes inside it. The row width w is fixed. An empty subtree has polynomial 1 for every height, since the parent accounts for any digest referencing it. At a leaf with q positive, all query labels hit the same row, so F(0,q) = x^(8w).

For h and q positive, split the q labels into i left and q-i right. The recurrence is

    F(h,q) = sum over i=0..q of
        C(q,i) x^(32 [i=0 or i=q]) F(h-1,i) F(h-1,q-i).

Choosing the left labels and one ordered tuple in each child reconstructs the parent tuple uniquely by interleaving in label order. An occupied node contributes a digest precisely when one child is empty. With two occupied children it contributes none. Internal child costs add, giving polynomial multiplication. This proves the coefficient interpretation by induction and accounts for repeats, including an entire query list at one leaf.

The coefficients sum to 2^(hq), the number of ordered samples. For any phase budget B the exact exceedance probability is the sum of coefficients with b > B-16-4q, divided by 2^(hq). The implementation uses integer counts for the quantile decision, including ties. Caching by height and label count avoids enumerating 2^128 tuples in the example. Polynomial products can still become expensive at large q.

## Replay

Run the following block with Python 3. The independent small-tree oracle constructs each occupied level directly and counts absent siblings. It checks every histogram bin at heights zero through three, query counts one through four, and four widths. The final line prints the p99 budget, then exceedance at that budget and one byte lower. The result concerns one syntactically valid phase under the specified sampling model. It does not characterize the distribution of deployed Fiat–Shamir transcripts or whole proofs.

```python
from collections import Counter
from functools import cache
from itertools import product
from math import comb

@cache
def histogram(h, q, w):
    if q == 0:
        return {0: 1}
    if h == 0:
        return {8*w: 1}
    counts = Counter()
    for left in range(q+1):
        right = q-left
        assignments = comb(q, left)
        sibling_bytes = 32 * (left == 0 or right == 0)
        for a, n in histogram(h-1, left, w).items():
            for b, m in histogram(h-1, right, w).items():
                counts[a+b+sibling_bytes] += assignments*n*m
    return counts

def direct(h, queries, w):
    nodes = set(queries)
    size = 8*w*len(nodes)
    for _ in range(h):
        size += 32*sum((x ^ 1) not in nodes for x in nodes)
        nodes = {x >> 1 for x in nodes}
    return size

for h in range(4):
    for q in range(1, 5):
        for w in (0, 1, 4, 64):
            exhaustive = Counter(direct(h, xs, w)
                                 for xs in product(range(2**h), repeat=q))
            assert exhaustive == histogram(h, q, w)

h, q, w = 16, 8, 4
base = 16+4*q
counts = histogram(h, q, w)
total = 2**(h*q)
assert sum(counts.values()) == total
cumulative = 0
for size, count in sorted(counts.items()):
    cumulative += count
    if 100*cumulative >= 99*total:
        print(base+size, (total-cumulative)/total,
              (total-cumulative+count)/total)
        break
```
