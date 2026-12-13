# Production Rust Keccak-f counts for the pinned leanVM verifier

This is a measurement note, not a proof. Two credited notes count Keccak-f[1600] calls in the pinned Lean model and leave the Rust side open. PR #34 covers seed, transcript and Merkle calls of `verifyWith` and says "production Rust conformance remain[s] separate". PR #60 covers wire unpruning and says it has "no ... Rust refinement". Here I count the calls of the production Rust verifier (`crates/verifier`, leanVM@d3228718) on 32 real proofs and compare them with both formulas. I also report three places where the Rust and π-interface counts differ. The formulas are PR #34's and PR #60's. Step-level Rust refinements are credited elsewhere (sponge PR #76, transcript reads PR #133, wire read PR #141, Merkle commitment PR #112). Those prove equal outputs and states, not call counts on `verify_execution`.

## Method

A 42-line patch adds a phase-tagged counter to `hash.rs::keccak_f` and logs each `Sponge::absorb` (`a`), each sample with and without a stored grind challenge (`S`/`s`), each `absorb_nonce` (`g`) and each `Transcript::merkle` phase (q openings, leaf width w, height h). Verifier logic is unchanged and `cargo test -p verifier` passes. A driver proves programs with the stable prover (`StableProver::prove`), calls `verify_execution`, round-trips `Proof::to_bytes`/`from_bytes` with counting on, and also tampers one sibling. Programs: Fibonacci-in-the-exponent (the repository benchmark, n = 10^3..10^6) and a chain of k = 8..4096 `keccak` calls, each at `log_inv_rate` 1-4. Proofs are deterministic, so every number below reproduces exactly.

The checker evaluates PR #34's transcript function (its `formula`, verbatim, with `a`->`r` and `S`->`s`), PR #34's Merkle sum `sum q*(floor(8w/136)+1+h)`, and PR #60's `P = S + d*(2+floor(8w/136)) - 1` with S and d from PR #60's `count_tree` on the logged positions.

## Results

All 32 accepting runs match exactly: transcript calls = C, Merkle calls = M, unpruning calls = P, and seed = 1. Columns: L bytecode words, A/S/G absorptions, ordinary samples and grinds, q/d openings and distinct positions summed over phases.

| program | r | L | A/S/G | C | phases, q/d | M | P | proof bytes |
|---|---|---|---|---|---|---|---|---|
| fib 1000 | 1 | 32768 | 1824/439/34 | 698 | 3, 321/314 | 4810 | 2531 | 151836 |
| fib 1000 | 2 | 32768 | 1824/427/34 | 686 | 3, 189/189 | 2947 | 1842 | 114492 |
| fib 1000 | 3 | 32768 | 1824/423/34 | 682 | 3, 140/140 | 2294 | 1525 | 98088 |
| fib 1000 | 4 | 32768 | 1824/420/34 | 679 | 3, 112/112 | 1932 | 1353 | 88904 |
| fib 10000 | 1 | 32768 | 1936/472/34 | 739 | 3, 310/310 | 5276 | 3111 | 180304 |
| fib 10000 | 2 | 32768 | 1936/459/34 | 726 | 3, 184/184 | 3245 | 2141 | 129480 |
| fib 10000 | 3 | 32768 | 1936/454/34 | 721 | 3, 136/136 | 2505 | 1766 | 109904 |
| fib 10000 | 4 | 32768 | 1936/451/34 | 718 | 3, 110/110 | 2122 | 1541 | 98584 |
| fib 100000 | 1 | 32768 | 2072/534/40 | 811 | 4, 329/329 | 6496 | 4243 | 213260 |
| fib 100000 | 2 | 32768 | 2072/518/40 | 795 | 4, 203/203 | 4112 | 2943 | 156228 |
| fib 100000 | 3 | 32768 | 2072/514/40 | 791 | 4, 155/155 | 3254 | 2414 | 133156 |
| fib 100000 | 4 | 32768 | 2072/511/40 | 788 | 4, 128/128 | 2794 | 2155 | 121304 |
| fib 1000000 | 1 | 32768 | 2236/607/46 | 896 | 5, 347/347 | 7806 | 5501 | 257492 |
| fib 1000000 | 2 | 32768 | 2236/586/46 | 875 | 5, 219/219 | 5024 | 3812 | 188556 |
| fib 1000000 | 3 | 32768 | 2236/582/46 | 871 | 5, 170/170 | 4018 | 3082 | 159176 |
| fib 1000000 | 4 | 32768 | 2236/576/46 | 865 | 5, 143/143 | 3493 | 2789 | 146380 |
| kec 8 | 1 | 512 | 1781/421/34 | 678 | 3, 332/312 | 4632 | 2242 | 164224 |
| kec 8 | 2 | 512 | 1781/412/34 | 669 | 3, 194/191 | 2823 | 1622 | 118648 |
| kec 8 | 3 | 512 | 1781/408/34 | 665 | 3, 143/143 | 2194 | 1387 | 101172 |
| kec 8 | 4 | 512 | 1781/406/34 | 663 | 3, 116/116 | 1881 | 1296 | 92824 |
| kec 64 | 1 | 2048 | 1781/421/34 | 678 | 3, 332/319 | 4632 | 2308 | 169496 |
| kec 64 | 2 | 2048 | 1781/412/34 | 669 | 3, 194/191 | 2823 | 1659 | 120656 |
| kec 64 | 3 | 2048 | 1781/408/34 | 665 | 3, 143/142 | 2194 | 1379 | 101284 |
| kec 64 | 4 | 2048 | 1781/406/34 | 663 | 3, 116/116 | 1881 | 1272 | 92504 |
| kec 512 | 1 | 16384 | 1815/430/34 | 688 | 3, 332/314 | 4632 | 2233 | 176952 |
| kec 512 | 2 | 16384 | 1815/421/34 | 679 | 3, 194/193 | 2823 | 1642 | 126480 |
| kec 512 | 3 | 16384 | 1815/417/34 | 675 | 3, 143/143 | 2194 | 1398 | 106212 |
| kec 512 | 4 | 16384 | 1815/415/34 | 673 | 3, 116/115 | 1881 | 1256 | 95064 |
| kec 4096 | 1 | 131072 | 2040/515/34 | 783 | 3, 310/309 | 5276 | 3124 | 208512 |
| kec 4096 | 2 | 131072 | 2040/502/34 | 770 | 3, 184/184 | 3245 | 2139 | 144280 |
| kec 4096 | 3 | 131072 | 2040/497/34 | 765 | 3, 136/136 | 2505 | 1759 | 120104 |
| kec 4096 | 4 | 131072 | 2040/494/34 | 762 | 3, 110/110 | 2122 | 1570 | 107776 |

## Why the counts agree (line-cited)

- Transcript: `Sponge::absorb` flushes only when four scalars wait ([transcript.rs L62-69](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/transcript.rs#L62-L69)). `sample` permutes unless a grind left a challenge (L75-80). `absorb_nonce` absorbs, then permutes once (L84-89). Commitments are `next_scalars(2)`. These are exactly the queue rules PR #34 counts.
- Merkle: `Transcript::merkle` checks `path.root() == root` for every opening, including repeated positions (L183-214). `MerklePath::root` hashes the leaf once and each level once ([merkle.rs L28-38](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/merkle.rs#L28-L38)).
- Unpruning: `read_phase` hashes each distinct leaf once (L134) and each occupied parent once through `or_insert_with` (L146), which is PR #60's first-child count ([wire.rs L102-159](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/wire.rs#L102-L159)).

## Where Rust and the π-interface counts differ

1. **IV placement.** Lean `verifyWith` pays `floor((9+8L)/136)+1` IV calls in every verification. Rust hashes the IV once in `Bytecode::new` ([bytecode.rs L35-46](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/bytecode.rs#L35-L46)), and `verify_execution` pays one seed call. Measured IV cost: 31 (L=512) to 7,711 (L=131,072) calls per program, not per proof.
2. **One extra permutation per verification.** `build_layout` calls `tables()` ([lib.rs L275](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/lib.rs#L275)), which runs `keccak_f` on the zero state for the Keccak padding row ([layout.rs L459-461](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/layout.rs#L459-L461)). Lean computes the same constant with a direct `keccakF1600` call, outside π ([Layout.lean L421](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Layout.lean#L421)). So the measured Rust count is `1 + C + M + 1`, one above PR #34's deferred-entry count, in all 32 runs.
3. **Merkle work done twice on the bytes path.** `from_bytes` already computes every leaf hash, internal node and root of each phase (P calls). `verify_execution` then recomputes every opening's full path (M calls, including duplicate positions: q > d in 10 runs). From bytes to verdict the total is `P + 1 + C + M + 1`. Here M is 74-90% of the verifier's own calls and 48-61% of the total. A decoder that returned each phase's root could replace those M calls by a root comparison. That is a cost observation only: it needs an API change and a binding argument (for example PR #112's), which I have not checked.

Rejected runs follow neither formula. With one flipped sibling in phase 1, `all()` stops at the first bad path (e.g. 1,008 Merkle calls instead of 1,881). PR #34's count is for accepting runs, as it says.

## Checker (core)

```python
import re
def formula(ops):  # PR #34, verbatim logic
    n = res = 0; ground = False
    for op in ops:
        if ground: assert op == "s"; ground = False
        elif op == "s": res += 1 + max(n - 1, 0) // 4; n = 0
        elif op == "g": res += 1 + n // 4; n = 0; ground = True
        else: n += 2 if op == "c" else 1
    return res + max(n - 1, 0) // 4
def count_tree(qs, h):  # PR #60, verbatim logic
    nodes = set(qs); carried = parents = 0
    for _ in range(h):
        carried += sum((n ^ 1) not in nodes for n in nodes)
        first = {n for n in nodes if n % 2 == 0 or (n ^ 1) not in nodes}
        parents += len(first); nodes = {n >> 1 for n in first}
    return carried, parents
def check(log, counts, phases):  # counts: [other, seed, transcript, merkle, iv, tables]
    ops = re.sub(r"\[[^\]]*\]", "", log).replace("a", "r").replace("S", "s")
    M = sum(q*(8*w//136+1+h) for q, w, h in map(lambda m: map(int, m), re.findall(r"\[m(\d+),w(\d+),h(\d+)\]", log)))
    P = sum(count_tree(p, h)[0] + len(set(p))*(2+8*w//136) - 1 for p, h, w in phases)
    return counts[1] == 1 and counts[2] == formula(ops) and counts[3] == M and counts[5] == 1, P
```

## Limits

This is evidence on 32 executions of two program families, plus a line-cited argument. It is not a kernel-checked refinement and not a bound over all layouts. I did not measure aggregation-guest proofs, `verify_keccak_batch`, or the experimental prover's proofs, and I did not measure wall-clock time. Point 3 is not a proposal checked for safety.

## Reproduce

Harness: DikaCream/verified-ethereum@4ffd30a7 (branch `verifier-permutation-harness`). It contains `instrument.patch` (for leanVM@d3228718), the driver, `check.py`, `runall.sh` and the raw logs. Run `git apply instrument.patch && cargo build --release -p pcount && ./runall.sh && python3 check.py grid.jsonl` (Rust 1.100.1, x86-64). One run, e.g. `pcount fib 1000 1`, prints counts `[0,1,698,4810,0,1]` with IV 1,928 at construction and unpruning 2,531.
