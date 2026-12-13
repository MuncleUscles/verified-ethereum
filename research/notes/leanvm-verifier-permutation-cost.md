# Exact permutation accounting for accepted leanVM verifier runs

The pinned leanVM verifier calls the same permutation for its seed, duplex transcript and Merkle authentication. This note gives an exact count for a realized accepting execution of `verifyWith` or `verifyDeferredWith`. It also gives a sharp transcript-only bound when an accountant knows the numbers of executed operations but lacks their ordering. The count concerns calls to the permutation interface. [Pinned verifier](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Lib.lean#L148-L180)

## Transcript formula

Start at the empty queue and absent ground challenge of `runProof`. Project each executed read to one absorption, and each executed commitment to two consecutive absorptions. An ordinary sample is a sample without a pending ground challenge. It flushes the queue even when the queue is empty. A grind appends its nonce, flushes the queue and stores the next challenge. A sample with that stored challenge consumes it with no permutation. Queries leave the sponge state unchanged.

Split the projected absorption sequence at ordinary samples and grinds. Let s_i count ordinary absorptions since the previous flush barrier and before ordinary sample i. Let g_j count those before grind j, excluding its nonce. Let t count the absorptions after the last barrier. Define f(n) = floor(max(n−1,0)/4). The transcript calls are exactly

```text
C = sum_i (1 + f(s_i)) + sum_j (1 + floor(g_j/4)) + f(t).
```

To see this, the initial four queue slots fill without an immediate call. Absorption five flushes before adding its own scalar, then absorption nine flushes, and so on. Consequently n absorptions from an empty queue incur f(n) calls. An ordinary sample adds one. A grind is an absorption followed by one call, so it costs f(g_j+1)+1 = floor(g_j/4)+1. Either barrier leaves the queue empty. The terminal tail adds only its automatic flushes: successful `runProof` checks consumption of the scalar stream and Merkle phases, while a final partially occupied sponge queue is allowed. These observations also cover a commitment that straddles a queue boundary. [Queue transitions](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L73-L95) · [Executed verifier branches](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L255-L297)

For A ordinary absorptions, S ordinary samples and G grinds, the sharp abstract-trace upper bound is S+G+floor(A/4) if G>0, and S+f(A) if G=0. For the first case, each segment’s automatic flushes are bounded by its length divided by four, rounded down. The sum of rounded-down quotients is at most the rounded-down quotient of the sum. Equality is attained by placing all A absorptions before one grind, consuming its stored challenge before the next absorb or grind, and placing every other barrier on an empty queue. For G=0 and A>0, sum only the nonempty segments. If there are b such segments, the automatic flush total is at most floor((A−b)/4) ≤ f(A). Equality follows by concentrating all absorptions in one segment. A=0 gives zero automatic flushes. These witnesses describe the transition system, while specific verifier programs impose their own ordering and admissibility constraints.

## Seed, Merkle work, and the full count

For bytecode length L in 64-bit words, the ordinary entry point pays floor((9+8L)/136)+2 calls: Keccak-256 over the nine-byte version tag and the words, then one seed permutation. The deferring entry point receives the IV already computed and pays one seed permutation. A Keccak-256 input of length n always costs floor(n/136)+1 calls since the final padded block exists even when n is a multiple of 136. [Seed construction](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Lib.lean#L148-L180) · [Keccak absorb and padding](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Keccak.lean#L95-L130)

For each executed query phase i, let m_i be its number of opened positions, w_i its leaf width in words and h_i its Merkle height. Because the verifier checks the entire phase before returning its rows on an accepting run, each of the m_i openings costs floor(8w_i/136)+1 calls for the leaf and h_i calls for the parents. Each parent hashes exactly 64 bytes. The authentication count is therefore the sum over phases of m_i times (floor(8w_i/136)+1+h_i). The pinned interpreter calls `openOne` per opening, including repeated positions. Wire-level deduplication of sibling digests alone does not reduce that call count. The full count adds seed, C, and authentication. For example, at a leaf-width change from 16 to 17 words, the leaf hash costs two calls instead of one because the latter is exactly one full rate block before padding. [Pinned Merkle opening loop](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L213-L253)

## Reduced reproduction

This code independently executes queue transitions and evaluates the segment formula on short traces. A grind in this transition model denotes a successful proof-of-work check. The alphabet represents a read, commitment, sample and grind as r, c, s and g.

```python
from itertools import product


def step_count(ops):
    q = calls = 0
    ground = False
    for op in ops:
        if op == "s":
            if not ground:
                calls += 1
                q = 0
            ground = False
            continue
        if ground:
            return None
        for _ in range(2 if op == "c" else 1):
            if q == 4:
                calls += 1
                q = 0
            q += 1
        if op == "g":
            calls += 1
            q = 0
            ground = True
    return calls


def formula(ops):
    n = result = 0
    ground = False
    for op in ops:
        if ground:
            assert op == "s"
            ground = False
        elif op == "s":
            result += 1 + max(n - 1, 0) // 4
            n = 0
        elif op == "g":
            result += 1 + n // 4
            n = 0
            ground = True
        else:
            n += 2 if op == "c" else 1
    return result + max(n - 1, 0) // 4


for count in range(9):
    for ops in product("rcsg", repeat=count):
        expected = step_count(ops)
        if expected is not None:
            assert formula(ops) == expected
assert step_count("rrrrs") == 1
assert step_count("rrrrgs") == 2
assert step_count("crrs") == 1
assert step_count("crrrs") == 2
assert [8*w//136 + 1 for w in (16,17,18)] == [1,2,2]
```

Prior contributions establish transcript recovery, normalization, and state-threaded composition, while PR #27 accounts for bytes in the wire encoding. This note instead decomposes execution costs under the pinned verifier operations and gives a tight transcript bound from operation counts. The exact formula is for realized accepting runs, with the commitment and query parameters of those runs. A global worst-case bound over all layouts or rejecting inputs and production Rust conformance remain separate tasks. [PR #7](https://github.com/MuncleUscles/verified-ethereum/pull/7) · [PR #9](https://github.com/MuncleUscles/verified-ethereum/pull/9) · [PR #20](https://github.com/MuncleUscles/verified-ethereum/pull/20) · [PR #27](https://github.com/MuncleUscles/verified-ethereum/pull/27)
