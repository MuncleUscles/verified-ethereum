# The 64-bit partition envelope: 512-block splitting doubles the admissible batch

## Scope and model

This note combines two already established results about leanVM's stable Keccak GKR witness at `leanVM@daa95928`:

- `Shape::new` pads a request to `max(512, n)` and then to the least power of two, sets `n_log = log2` of that padded size, and accepts the shape only when `stack_log = n_log + slot_log(d) < usize::BITS = 64`.
- For a commit depth `d` dividing 24, `slots(d) = 25 * (24/d)` and `slot_log(d) = ceil(log2 slots(d))`. Write `L = slot_log(d)`.
- `#238` proves the exact single-batch bound: the largest accepted number of real instances is `2^(63-L)` (equivalently, the largest `n_log` is `63-L`); the committed stack is `2^(n_log+L)` words.
- `#266` proves the minimum-column partition: splitting `n` instances into batches costs exactly `512 * ceil(n/512)` instance columns, attained by blocks of 512, and this is minimal over every list of batch sizes. That result explicitly does not model the `usize` precondition; it factors `slots` out and minimizes columns only.

This note supplies the missing composition: the exact number of inputs that the minimum-column partition can hold under the same 64-bit `stack_log < 64` requirement, and the exact crossover against one batch. It is a capacity result about `Shape::new`, not a runtime, byte, gas or proof-cost claim.

## Two budgets

### One batch

For one batch the accepted `n_log` is at most `63-L`, so the exact maximum is

    N_single(L) = 2^(63-L).

At that maximum the committed stack is `N_single * 2^L = 2^63` words, still below `2^64`.

### Minimum-block partition

A 512-instance batch has `n_log = 9` and committed stack `2^(9+L) = 512 * 2^L` words. If the partition's block stacks are materialized together, the total is `b * 512 * 2^L` words for `b` blocks of 512. The largest integer `b` with this total strictly below `2^64` is

    b_max(L) = 2^(55-L) - 1,

because `512 * 2^L = 2^(9+L)` and `2^64 / 2^(9+L) = 2^(55-L)`. Filling all blocks with 512 real instances gives

    N_part(L) = 512 * b_max(L) = 2^(64-L) - 512.

Every `n <= N_part(L)` can be placed in `ceil(n/512) <= b_max(L)` blocks, with the last block partially filled; the committed columns are `512 * ceil(n/512)` by `#266`, and the same bound applies.

## The exact comparison

For every depth `d | 24`, with `L = slot_log(d)`:

    N_part(L) = 2 * N_single(L) - 512.

So the minimum-block partition holds **just under twice** as many inputs as one batch under the same `stack_log < 64` precondition. At `N_single(L)` the two costs coincide:

- one batch: `N_single * 2^L = 2^63` words;
- partition: `b = N_single/512 = 2^(54-L)` blocks, total `b * 512 * 2^L = 2^63` words.

At `N_single(L)+1` a single batch is impossible (`n_log = 64-L` makes `stack_log = 64`), while the partition uses `2^(54-L)+1` blocks and `2^63 + 512*2^L` words, still below `2^64`. Thus the partition extends the machine envelope by exactly `N_single(L)-512` additional inputs, while never using more columns than one batch for the same `n`.

For the eight allowed depths the exact endpoints are:

| depth | `L` | `N_single` | `N_part` |
| --- | --- | --- | --- |
| 24 | 5 | `2^58` | `2^59 - 512` |
| 12 | 6 | `2^57` | `2^58 - 512` |
| 8 | 7 | `2^56` | `2^57 - 512` |
| 6 | 7 | `2^56` | `2^57 - 512` |
| 4 | 8 | `2^55` | `2^56 - 512` |
| 3 | 8 | `2^55` | `2^56 - 512` |
| 2 | 9 | `2^54` | `2^55 - 512` |
| 1 | 10 | `2^53` | `2^54 - 512` |

The pairs with equal `L` have the same capacity; they differ only in segment count, not in the committed-stack envelope.

## What this does and does not establish

It establishes an exact `Shape`-level capacity statement: the minimum-column partition is not only cheaper in committed columns than one padded batch, it also accepts almost twice as many inputs before the `usize` assertion fires. The proof is the two arithmetic identities above plus `#238`'s single-batch precondition and `#266`'s block floor; no new combinatorics is claimed.

It does **not** model a fixed cost per proof. `#198` observes that a split can still lose when each batch carries a positive fixed overhead `C_proof`; the capacity result is independent of that overhead. It also does not claim that materializing all block stacks at once is practical, that `2^64` 64-bit words fit any machine, or that the Rust `usize` bound equals a byte or gas bound. The `stack_log < 64` check is a word-count guard, not a physical-memory guarantee.

## Prior art and provenance

- `#238` (merged) supplies `Shape`'s exact size ledger and the single-batch maximum `2^(63-L)`, but states no partition capacity.
- `#266` (open formal result) supplies the minimum `512 * ceil(n/512)` column partition and explicitly leaves the `usize` precondition unmodelled.
- `#198` (open research note) states the partition/crossover bounds in prose and explicitly separates a fixed per-proof cost `C_proof`.
- `#79` (open) covers the single-batch per-permutation bounds and the 512-block minimum; it does not compose that minimum with the `usize` total-capacity envelope.
- The pinned Rust source is `crates/stable_prover/keccak_gkr/src/witness.rs` L14-L81 at `leanVM@daa95928`; the `usize::BITS` assertion is `Shape::new`'s `stack_log() < usize::BITS`.
