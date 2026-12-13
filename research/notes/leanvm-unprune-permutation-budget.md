# Exact Keccak permutation budget for leanVM wire unpruning

At leanVM commit d3228718029c792de015f75f469624ba2ac8f080, unpruning one syntactically accepted phase invokes its Keccak-f[1600] callback at most **7,423 times**. The maximum ratio of callback invocations to phase bytes is **1,279 / 1,040**, attained using zero-width transmitted rows. These are parser-side costs before proof verification.

## Counting the work

Use the pinned [wire parser](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L163-L204), [unpruning code](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L211-L255) and [Keccak padding](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Keccak.lean#L95-L130). Write d for the number of distinct queried positions, q for the number of queries including duplicates, w for the full leaf width, r for the transmitted row width and S for the number of carried sibling digests.

Each distinct leaf is hashed once, after padding to w eight-byte words. The 136-byte rate gives floor(8w / 136) + 1 permutations per leaf. A parent hash takes two 32-byte digests and uses one permutation. The first-child filter selects exactly one child per occupied parent. If I counts occupied parents over all levels, then S = I + 1 - d for nonempty positions. Indeed the occupied tree has d + I - 1 edges, out of 2I child slots, and each unused slot contributes one carried digest.

For every nonempty phase the precise callback count is therefore

    P = S + d * (2 + floor(8w / 136)) - 1.

An empty phase position set uses zero callbacks. The byte count is B = 16 + 4q + 8rd + 32S. The byte result and exact sibling ceiling S <= 6,144 are prior work in [credited PR #27](https://github.com/MuncleUscles/verified-ethereum/pull/27). The new calculation counts unpruning and distinguishes full leaf width from transmitted width. [PR #34](https://github.com/MuncleUscles/verified-ethereum/pull/34) concerns verifier permutation costs.

## Two sharp bounds

The pinned caps give d <= 256 and w <= 64. Thus P <= 6,144 + 5 * 256 - 1 = 7,423. Use height 32, positions j * 2^24 for j from 0 through 255, full width 64, and r = 0. This keeps every leaf distinct through level 24, then halves occupied nodes at every step. The parser pads the rows to 64 zero words, giving four permutations per leaf. Any syntactically valid digest words, including all zeroes, suffice for counting. Repeating this fixture over eight phases gives 59,384 total unpruning permutations in a syntactically accepted proof frame.

For fixed d >= 1, P/B <= (5d - 1 + S) / (16 + 4d + 32S), since q >= d and r >= 0. This upper bound decreases with S, as 32(5d - 1) > 16 + 4d. At S = 0 the bound (5d - 1)/(16 + 4d) increases with d. Its maximum is 1,279/1,040. It is attained by height 8, all 256 positions queried once, full width w = 64 and transmitted width r = 0. The dense tree needs no carried digests and still hashes 256 padded leaves and 255 parents. The counts cover callback invocations in the Lean model. Wall-clock cost and validity under the proof verifier are outside scope.

## Reproduce

Run the Python 3 block. It constructs both phase byte strings, reads their fields, derives the carried sibling reads, and counts parents via the source's first-child filter. It also checks small trees and the Keccak block-count transitions.

```python
import struct
from fractions import Fraction

def count_tree(queries, height):
    nodes = set(queries)
    carried = 0
    parents = 0
    for _ in range(height):
        carried += sum((n ^ 1) not in nodes for n in nodes)
        first = {n for n in nodes if n % 2 == 0 or (n ^ 1) not in nodes}
        parents += len(first)
        nodes = {n >> 1 for n in first}
    return carried, parents

def count_phase(phase):
    q, = struct.unpack_from('<I', phase)
    positions = struct.unpack_from(f'<{q}I', phase, 4)
    h, w, r = struct.unpack_from('<3I', phase, 4 + 4 * q)
    assert q <= 256 and h <= 32 and r == 0 <= w <= 64
    assert positions and max(positions) >> h == 0
    carried, parents = count_tree(positions, h)
    d = len(set(positions))
    assert 16 + 4 * q + 32 * carried == len(phase)
    assert parents == carried + d - 1
    leaves = d * (1 + 8 * w // 136)
    return leaves + parents, len(phase)

for mask in range(1, 1 << 16):
    queries = [i for i in range(16) if mask & (1 << i)]
    carried, parents = count_tree(queries, 4)
    assert parents == carried + len(queries) - 1

assert [1 + 8 * w // 136 for w in (0, 16, 17, 33, 34, 50, 51, 64)] == [
    1, 1, 2, 2, 3, 3, 4, 4
]

def phase(height, stride, carried):
    queries = [j * stride for j in range(256)]
    return struct.pack('<260I', 256, *queries, height, 64, 0) + bytes(32 * carried)

assert count_phase(phase(32, 1 << 24, 6144)) == (7423, 197648)
work, size = count_phase(phase(8, 1, 0))
assert (work, size) == (1279, 1040)
assert all(Fraction(5*d - 1 + s, 16 + 4*d + 32*s) <= Fraction(work, size)
           for d in range(1, 257) for s in (0, 1, 6144))
print('Maximum callbacks: 7423; maximum callbacks/byte: 1279/1040')
```
