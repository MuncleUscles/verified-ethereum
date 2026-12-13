# Sharp bounds on decoded Merkle payload in leanVM's proof reader

The pinned Rust reader expands an ordered list of Merkle queries into owned paths. At its documented parser limits, one decoded proof can return up to **3,145,728 bytes** of leaf-word and sibling-digest payload. The sharp ratio of that payload to the entire encoded proof length is **131,072/603**, about **217.37**. These bounds apply to the returned Merkle data at the decoder interface. Allocator metadata, vector capacity, transient maps, transcript elements, hash work and protocol acceptance are outside the metric.

## Source and metric

The source is [leanVM at d3228718029c792de015f75f469624ba2ac8f080, wire.rs](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/wire.rs). Lines 11–14 cap phases, queries, leaf words and height at 8, 256, 64 and 32. Lines 47–55 read a stream of two 8-byte words per element, then the phase count and phases. The phase header at lines 102–114 contains four 4-byte counts or sizes and one 4-byte position per ordered query. Lines 115–130 materialize a full-width leaf at each distinct position, inserting the omitted leading zeros. Lines 133–151 visit the frontier at each level and read one 32-byte digest whenever the sibling is absent. Lines 153–154 clone the reconstructed path for each ordered query, including repeats.

For a phase with `q` ordered queries, `d` distinct positions, height `h`, full leaf width `w`, transmitted row width `r`, and `b` absent siblings, the exact wire and return-payload sizes are

```text
wire(q,d,h,w,r,b) = 16 + 4q + 8dr + 32b
payload(q,h,w)   = q(8w + 32h).
```

The payload formula counts the bytes represented by all returned leaf words and digests. In particular it counts duplicated positions once per returned path, matching the reader's final clone operation. [The pinned MerklePath definition](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/merkle.rs#L18-L25) stores an owned leaf vector and an owned vector of 32-byte siblings.

## Sharp frontier minimum

Fix a nonempty distinct-position set of size `d <= q`. Start at the root of its occupied prefix tree. At a binary node descend through the child having fewer occupied leaves; at a unary node descend through its only occupied child. After `j` binary nodes the number of occupied leaves below the current node is at most `d / 2^j`, and it is always at least one. Thus this root-to-leaf path has at most `floor(log2 d)` binary nodes and at least `h - floor(log2 d)` unary nodes. Each unary node corresponds to a different missing sibling that the level scan must read. Therefore

```text
b >= max(0, h - floor(log2 q)).
```

Equality is attained by opening all leaves of one aligned complete subtree of height `min(h, floor(log2 q))`, repeating a position if necessary to make exactly `q` ordered queries. Within that complete subtree every sibling is present. Exactly one sibling is absent per level above its root. All-zero rows give `r = 0`, which is permitted by the minimal-row guard at lines 126–130. The guard on positions is satisfied because every chosen leaf is in range. This construction concerns decoder structure only and supplies no claim about reachable transcripts or accepted proofs.

## Whole-proof bound

Let `P_i` and `B_i` denote the payload and wire length of a phase. A proof's two count words occupy 8 bytes and the stream consumes a nonnegative number of additional bytes. With at most eight phases the ratio is bounded by the largest `P_i / (B_i + 1)`, since `8 + sum(B_i) >= sum(B_i + 1)`. Equality is possible in this accounting with an empty stream and eight equal maximizers.

For a fixed height, the maximum is attained at `w = 64`, `r = 0`, and the minimum frontier above. Dividing the denominator of the ratio by `q` shows that the ratio increases with `q`: its variable term is `(17 + 32 max(0,h-floor(log2 q))) / q`, whose positive numerator does not increase as `q) grows. Thus it remains to compare heights at `q = 256`. Up to height 8 the denominator is constant while the numerator increases. Above height 8 the ratio is proportional to `(512+32h)/(1041+32(h-8))`, which increases because the denominator exceeds the numerator by a positive constant, 273. The maximum is at height 32:

```text
per-phase payload = 256 * (512 + 32*32) = 393,216
per-phase wire    = 16 + 4*256 + 32*24   = 1,808
whole-proof ratio = 393,216 / (1,808+1) = 131,072 / 603
absolute payload  = 8 * 393,216         = 3,145,728 bytes
```

For resource accounting, a caller can sum `q(8w + 32h)` after each bounded header and before expanding its paths. This gives an exact budget for the stated payload metric, independently of sibling overlap and without changing which path values a successful decode would return. Any caller-imposed budget lower than the sharp bound restricts accepted decoder inputs. The result gives no bound on total heap usage or allocator behavior.

## Relation to known work

[PR #289](https://github.com/MuncleUscles/verified-ethereum/pull/289) derives a distribution for wire bytes in a uniform-query model and records the related phase-size work of [PR #284](https://github.com/MuncleUscles/verified-ethereum/pull/284). [PR #291](https://github.com/MuncleUscles/verified-ethereum/pull/291) estimates expected decoder work by occupancy. [PR #224](https://github.com/MuncleUscles/verified-ethereum/pull/224) replaces path use with a root and ordered row view and analyzes saved permutations. [PR #68](https://github.com/MuncleUscles/verified-ethereum/pull/68) proves the pinned wire reader's non-malleability. This note uses the existing wire layout and considers a different quantity: the worst-case ratio of returned owned path payload to whole-proof bytes in the reader as written. It adds the sharp frontier-minimization lemma, whole-proof optimum and finite checks. It requires no distributional model, verifier replacement or claim of formal verification.

## Reproduction

Save the following stdlib-only Python as `check-wire-budget.py` and run it with Python 3. The check exhausts all 65,809 nonempty distinct leaf sets through height four against the frontier bound, then performs exact ratio comparisons for all 8,448 legal query-count and height pairs. The expected output is the ratio `131072/603`, at `q = 256` and `h = 32`, and the absolute payload `3145728` bytes. These finite checks exercise the counting and arithmetic; the argument above establishes the unbounded frontier lemma.

```python
"""Exhaustive small-tree checks and exact arithmetic for the wire budget note."""

from fractions import Fraction


def boundary_size(height, leaves):
    """Count the siblings absent from the opened frontier."""
    nodes = set(leaves)
    siblings_read = 0
    for _ in range(height):
        siblings_read += sum((node ^ 1) not in nodes for node in nodes)
        nodes = {node >> 1 for node in nodes}
    return siblings_read


def minimum_boundary(queries, height):
    return max(0, height - (queries.bit_length() - 1))


def phase_bound(queries, height):
    # The ratio is maximized at full leaf width and zero transmitted row words.
    returned = queries * (8 * 64 + 32 * height)
    wire = 16 + 4 * queries + 32 * minimum_boundary(queries, height)
    return returned, wire


def main():
    checked = 0
    for height in range(5):
        leaf_count = 1 << height
        best = [height] * (leaf_count + 1)
        for mask in range(1, 1 << leaf_count):
            leaves = [i for i in range(leaf_count) if mask >> i & 1]
            best[len(leaves)] = min(best[len(leaves)], boundary_size(height, leaves))
            checked += 1
        for queries in range(1, leaf_count + 4):
            assert min(best[1 : queries + 1]) == minimum_boundary(queries, height)

    worst = max(
        (Fraction(returned, wire + 1), queries, height)
        for queries in range(1, 257)
        for height in range(33)
        for returned, wire in [phase_bound(queries, height)]
    )
    assert worst == (Fraction(393_216, 1_809), 256, 32)
    print(f"Nonempty leaf sets checked: {checked:,}")
    print("Worst whole-proof ratio:", worst[0], "at q =", worst[1], "and h =", worst[2])
    print("Maximum returned payload:", 8 * 393_216, "bytes")


if __name__ == "__main__":
    main()
```
