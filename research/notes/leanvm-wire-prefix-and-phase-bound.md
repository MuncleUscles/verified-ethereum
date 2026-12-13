# Proof boundaries and a tight phase size bound in leanVM's wire format

This note concerns the Lean wire reader at [leanVM d3228718](https://github.com/leanEthereum/leanVM/tree/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire). Its results concern syntactic acceptance. The cryptographic verifier imposes additional conditions.

## One proof has one boundary

Define a prefix reader by giving [`readProof`](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L192-L204) the same body through `readPhases` and replacing the final empty-input guard and return with `some ((stream, phases), input)`. This is a definition for the argument, requiring no change to the standalone reader.

For any of these prefix readers, a success `R(b) = some (x, r)` implies `R(b ++ t) = some (x, r ++ t)` for every tail `t`. The proof starts at [`readBytes`](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L89-L132): a successful read has enough bytes in `b`, so appending `t` leaves its take and the length test unchanged and appends `t` to its drop. Mapping the taken bytes preserves this result. Binding two such reads preserves it, including when the second read's size depends on the first read's value. The identity reader used at the bottom of each count recursion preserves it. Guards on decoded values preserve it because those values are unchanged.

Apply these rules first to the counted reads, then to [`readCarriedSiblings`, `readPhase`, and `readPhases`](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/Encoding.lean#L134-L190). The sorted set of positions, the row width, the nonzero check and the sibling counts are all functions of bytes already read. Finally apply the same rules to the proof prefix reader. The final empty-input test of the standalone reader is the one guard this argument excludes.

If the standalone reader accepts `b`, the prefix reader returns the same parsed value on `b ++ t` with exactly `t` left. Therefore the standalone reader accepts that extension only when `t` is empty. In particular, syntactically accepted proof byte strings form a prefix-free language. The proof works before Merkle hashing and uses no collision assumption. It also shows that concatenated accepted encodings can be split uniquely by successive prefix reads. Every proof consumes at least its two 4-byte counts, so each successful read advances. The claim about splitting does not change the standalone reader's behavior, which rejects any nonempty suffix. Upstream's [`oneEncoding`](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/lean_vm/LeanVM/Wire/OneEncoding.lean#L2006-L2033) establishes canonical encoding for a fully decoded proof. The argument here gives the boundary result for different parsed proofs as well.

## Tight bound for the phase reader

Let `q` be the query count, `d` the number of distinct positions, `w` the transmitted row width in 8-byte words, and `h` the tree height. Let `k_i` be the number of occupied nodes at level `i`, starting at the leaves. A node is occupied exactly when some distinct query lies below it. Then `k_0 = d` and `k_h = 1`. Exactly `2 k_(i+1) - k_i` sibling digests are read at level `i`. Each occupied parent has two child slots, and each empty slot under such a parent contributes one digest via the occupied sibling's entry in `carriedSiblings`. This counts a duplicate query only once. The exact number of phase bytes consumed is

```text
16 + 4q + 8wd + 32 * sum(i = 0 .. h-1, 2 k_(i+1) - k_i).
```

To bound the sum, extend the tree to height 32 by adding parents above its root, with all old queries in the left subtree at each new level. This adds one carried digest per new level and preserves the other terms. At height 32, the sum telescopes to `2 - d + sum(i = 1 .. 31, k_i)`. For levels 1 through 24 use `k_i <= d`. For levels 25 through 31 use the capacity bounds `128, 64, ..., 2`, totaling 254. This gives `256 + 23d <= 6144` digests. Since the reader allows at most 256 queries and 64 words per row, a phase consumes at most **328,720 bytes**.

The bound is attained syntactically with height 32 and positions `j * 2^24` for `0 <= j < 256`. Each position remains in a distinct occupied node through level 24, and all nodes are occupied above that. Choose a full 64-word row with a nonzero first word at every position to pass the zero-prefix guard. Any 32-byte strings can supply the carried digests for this parser-level witness. This establishes a tight bound on the phase suffix, without bounding the stream section by the same constant. A parsed frame with stream length `n` consumes at most `8 + 16n + 8 * 328720` bytes. The stream term remains essential because the reader takes its length from an independent u32.

To reproduce the tightness calculation:

```python
positions = [j << 24 for j in range(256)]
counts = [len({p >> level for p in positions}) for level in range(33)]
digests = sum(2 * parent - child for child, parent in zip(counts, counts[1:]))
assert digests == 6144
assert 16 + 4 * 256 + 8 * 64 * 256 + 32 * digests == 328720
```

This is a written derivation from the pinned Lean parser. It does not claim a Lean kernel check, Rust refinement, proof verification, or a resource bound on the entire verifier.
