# Exact expected leanVM wire phase size under distinct uniform queries

The [pinned branch wire accounting note](https://github.com/MuncleUscles/verified-ethereum/blob/a73398cccb1ca6ed08fe1c902524dde6475d1448/research/notes/leanvm-wire-prefix-and-phase-bound.md) gives a worst-case bound and exact realized phase size. Here we derive an expectation that can be used as an oracle for controlled parser and encoder benchmarks. The model selects a uniform subset of d distinct query positions in a tree of height h, and uses q=d queries and row width w.

Let N=2^h. At level i above leaves a subtree contains m=2^i leaves. Its carried-sibling digest appears exactly when that subtree is empty and its sibling is occupied. The probability is [C(N-m,d)-C(N-2m,d)]/C(N,d), because empty parent implies empty subtree. There are N/m subtrees at this level. Linearity of expectation requires no independence across these events. Sum these terms over i=0..h-1 to obtain E[S]. The expected phase byte count is 16 + 4d + 8wd + 32 E[S], using the same wire layout and sibling accounting as the pinned note. Use zero for C(n,k) when k>n.

For h=3 and d=2, the expectation is 24/7 siblings. The tight worst case is four. At width 4, the expected phase size is 1384/7 bytes, versus a worst case of 216 bytes. This benchmark oracle uses fixed uniform distinct sets, so alternate sampling distributions, repeated queries, or correlations with row shape need their own accounting. It is a parser-level length result, with no statement about proof acceptance or cryptographic security.

Replay the result by enumerating all sets for every population at heights through four. The reference counter detects missing siblings by direct witness traversal.
~~~python
from fractions import Fraction
from itertools import combinations
from math import comb

def expected(h,d):
    n = 2**h
    return sum(Fraction((n>>i)*(comb(n-(1<<i),d)-
                       comb(n-(2<<i),d)),comb(n,d))
               for i in range(h))

def actual(h, xs):
    nodes = set(xs)
    total = 0
    for _ in range(h):
        total += sum((x^1) not in nodes for x in nodes)
        nodes = {x>>1 for x in nodes}
    return total

for h in range(5):
    n = 2**h
    for d in range(1,n+1):
        assert expected(h,d) == Fraction(
            sum(actual(h,xs) for xs in combinations(range(n),d)),comb(n,d))
assert expected(3,2) == Fraction(24,7)
assert 16+4*2+8*4*2+32*expected(3,2) == Fraction(1384,7)
~~~
