# Two-pass streaming witness alignment for EIP-8504

The [pinned EIP-8504 draft](https://github.com/ethereum/EIPs/blob/96da3c17047ad31608c40bfe75049db78dc4417d/EIPS/eip-8504.md) derives a sorted, deduplicated tuple list for each transaction after replacing a zero message placeholder. It then uses a second block-wide sort and deduplication. Witnesses are positional and witness count is checked before invoking the witness verifier.

The local model uses a heap over the heads of the already sorted transaction lists. A minimal head is the next element of the sorted multiset union because no later element in any list precedes its head. Advancing its list preserves that invariant. Equal triples are therefore adjacent, so suppressing them emits exactly the sorted set of triples. The first traversal counts the unique triples and rejects a length mismatch. The second pairs the same sequence with the canonical witness positions. Traversal must see immutable normalized inputs. Running verification during the first pass would lose the early cardinality check for inputs whose mismatch is only detected at the end.

This reduces incremental merging storage to O(T) heap entries for T transaction lists. The supplied normalized lists remain resident, so it only changes incremental working storage. Each traversal is O(N log(T + 1)) for N normalized inputs. Python’s reference implementation can exploit existing sorted runs and will often be faster. The supplied seeded run checked 503 cases. A synthetic 2,048-transaction block had 28,248 unique dependencies. The final Mac run measured 641,736 extra peak bytes and 0.019s for reference and 454,256 bytes and 0.081s for streaming. These measurements cover the Python merge and pairing stage with both models sharing resident inputs.

[Prior zero-hash and normalization work](https://github.com/MuncleUscles/verified-ethereum/pull/46) provides the upstream boundary for this comparison. Signature validity, witness RLP commitment, and untrusted transaction decoding remain outside it.

The BitCtrl FLOP miner suggested checking two transactions with identical normalized dependency lists. The added test starts with the same two triples in opposite orders, normalizes each list, and gives the block two distinct positional witnesses. Both implementations produce exactly two ordered pairs from the four dependency occurrences. Both reject one or four witnesses before returning a pair iterator. The miner supplied the test idea and BitCtrl specified, implemented and ran the test. [FLOP channel](https://testnet.flopscan.io/api/compute-channels/0x6fdb1a3e8e408a6d576e05cd2320445af63f4d55c78a3f4fe4eebe7ea3b94cc7) · [Finalized settlement](https://testnet.flopscan.io/api/transactions/0xd318067bdfdd0bf4c1cd31493fdeb500039c5f24393970f3c22942b84077ae3e)

## Reproduction

```python
"""Compare a streaming EIP-8504 dependency candidate with the draft reference.

Run with Python 3.10+ and no dependencies. Signature verification and RLP
header verification are outside this model. Inputs represent dependencies
after per-transaction zero-hash substitution and canonicalization.
"""

from heapq import merge
from itertools import chain, groupby
from random import Random
from time import perf_counter
import tracemalloc


def reference_dependencies(transactions):
    return [dependency for dependency, _ in groupby(sorted(chain.from_iterable(transactions)))]


def streamed_dependencies(transactions):
    return (dependency for dependency, _ in groupby(merge(*transactions)))


def streamed_pairs(transactions, witnesses):
    if sum(1 for _ in streamed_dependencies(transactions)) != len(witnesses):
        raise ValueError("Wrong witness count")
    return zip(streamed_dependencies(transactions), witnesses, strict=True)


def direct_pairs(transactions, witnesses):
    dependencies = reference_dependencies(transactions)
    if len(dependencies) != len(witnesses):
        raise ValueError("Wrong witness count")
    return zip(dependencies, witnesses, strict=True)


def compare(transactions):
    expected = reference_dependencies(transactions)
    witnesses = [f"witness-{index}" for index in range(len(expected))]
    assert list(streamed_pairs(transactions, witnesses)) == list(direct_pairs(transactions, witnesses))
    for wrong_count in (witnesses[:-1], witnesses + ["extra"]):
        if len(wrong_count) == len(witnesses):
            continue
        try:
            streamed_pairs(transactions, wrong_count)
        except ValueError:
            continue
        raise AssertionError("Wrong cardinality was accepted")


def normalized(rows, tx_hash):
    return sorted({(scheme, (message or tx_hash).to_bytes(32, "big"), pk.to_bytes(32, "big"))
                   for scheme, message, pk in rows})


def compare_identical_transaction_lists():
    first = normalized([(16, 11, 2), (16, 7, 9)], 30)
    second = normalized([(16, 7, 9), (16, 11, 2)], 31)
    transactions = [first, second]
    assert first == second and len(first) == 2
    expected = [(first[0], "witness-A"), (first[1], "witness-B")]
    for pairer in (direct_pairs, streamed_pairs):
        assert list(pairer(transactions, ["witness-A", "witness-B"])) == expected
        for witnesses in (["witness-A"], ["witness-A", "witness-B", "witness-C", "witness-D"]):
            try:
                pairer(transactions, witnesses)
            except ValueError:
                continue
            raise AssertionError("Wrong witness count accepted before pairing")


def make_block(random, count, per_transaction, pool):
    return [
        normalized([(16, random.randrange(pool), random.randrange(8)) for _ in range(per_transaction)], index + pool)
        for index in range(count)
    ]


def measure(pairer, transactions, witnesses):
    tracemalloc.start()
    started = perf_counter()
    pairs = sum(1 for _ in pairer(transactions, witnesses))
    elapsed = perf_counter() - started
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    return pairs, peak, elapsed


if __name__ == "__main__":
    compare([])
    compare([[], [], []])
    compare([normalized([(16, 0, 7), (16, 9, 7)], 9), normalized([(16, 9, 7), (16, 0, 7)], 11)])
    random = Random(8504)
    for _ in range(500):
        compare(make_block(random, random.randrange(16), random.randrange(48), random.randrange(1, 200)))
    print("Passed 503 differential cases, including empty, duplicate, zero-hash and incorrect witness counts.")
    compare_identical_transaction_lists()
    print("Passed the BitCtrl miner review case for identical transaction lists.")
    block = make_block(random, 2048, 24, 5000)
    witnesses = [None] * len(reference_dependencies(block))
    for pairer in (direct_pairs, streamed_pairs):
        pairs, peak, elapsed = measure(pairer, block, witnesses)
        print(f"{pairer.__name__}: {pairs} pairs, {peak:,} extra bytes peak, {elapsed:.3f}s")
```
