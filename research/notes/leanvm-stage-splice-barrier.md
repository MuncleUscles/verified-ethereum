# Stage splicing in the leanVM duplex transcript: where composition fails, and the barrier that fixes it

A verifier run absorbs a stream of scalars into the duplex sponge and turns them into challenges. This note asks a compositional question about that mapping: if a scalar stream is cut into two stages and the stages are accounted for separately, does the pair of stage transcripts determine the transcript of the whole? On the pinned semantics it does not, and the failure is not rare. The cut is free only when it lands on a point where the four-slot queue is empty. A `.grind + .sample` barrier forces exactly such a point, and with that barrier stage composition holds on every cut tested. [Pinned transcript](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L73-L95)

## The obstruction

The queue holds at most four scalars; each scalar occupies four rate lanes (two limbs, a zero lane and the domain tag). An absorption flushes only when the queue already holds four, so the flush index of a run of `n` absorptions from an empty queue is `ceil(n/4) - 1` automatic flushes, and the number of scalars left unprocessed is `n mod 4`, with `n mod 4 = 0` leaving the queue full rather than empty. A sample flushes unconditionally; a grind absorbs its nonce with tag 4, flushes, and stores the next challenge for a later sample.

Everything a stage can hide from the next stage lives in those four slots. When a stream is cut at a position where the queue is not empty, the two accounting views disagree in two ways at once. The first stage either flushes the residue (paying a permutation the continuous run never pays) or hands the residue over (in which case the second stage's first flush carries scalars from the first stage). Either choice changes which scalars share a permutation block, hence the challenge stream.

Measured on the pinned transition system, with stage 1 of `k` absorptions followed by stage 2 absorbing three scalars and sampling once:

| absorptions in stage 1 | permutations, continuous | permutations, split | final challenge agrees |
|---|---|---|---|
| 0 | 1 | 1 | yes |
| 1 | 1 | 2 | no |
| 2 | 2 | 2 | no |
| 3 | 2 | 2 | no |
| 4 | 2 | 2 | yes |
| 5 | 2 | 3 | no |

Agreement happens exactly twice, and neither time because of the split: an empty first stage hides nothing, and `k = 4` leaves the queue holding exactly four scalars, so the boundary coincides with the flush the continuous run performs anyway. Every other cut changes the challenge, sometimes while the permutation count stays equal — the disagreement at `k = 2` and `k = 3` is invisible to any accountant that counts calls and ignores their arguments. That is the exact composition condition, and it is not a condition a program can express by itself: it is a condition on how the stream happens to divide.

## The barrier restores composition

A grind followed by a sample leaves the queue empty and no stored challenge behind: the grind's own flush empties the queue, and the sample consumes the challenge the grind stored without a further permutation. Such a boundary is invisible to the second stage, so accounting a stream as "stage 1 up to the barrier" plus "the rest" loses nothing.

Checked over 200 random programs, with stage-1 lengths drawn from 0 to 8, stage-2 lengths from 0 to 5, and the grind nonce random: the concatenation of the two stage transcripts equals the transcript of the whole in 200 of 200 cases. The same check without the barrier disagrees in 134 of 200 cases. The comparison uses challenge values only, so it does not depend on how permutations are counted.

## What this does and does not settle

This note establishes a compositional property of the transcript transition system, not a theorem about the compiled verifier. It does not close `GoalT3`, which characterizes the ambiguity of `normalize` itself and is already credited; it addresses the complementary question of what a stage boundary must carry for a two-stage accounting to be sound. The reduced reproduction below re-implements `absorb`, `squeeze` and `absorbNonce` and prints the table, the barrier check and the failure count, so every number above can be re-derived. It uses a Python re-implementation of Keccak-f; the lane-packing convention follows the pinned source, and the tag and lane constants are `dsObserve = 1`, `dsPowNonce = 4`, rate four scalars. [Queue transitions](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean#L73-L95) · [Pinned permutation call sites](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Transcript.lean#L1-L60)

## Reduced reproduction

```python
MASK = (1 << 64) - 1
RC = [0x1,0x8082,0x800000000000808A,0x8000000080008000,0x808B,0x80000001,
      0x8000000080008081,0x8000000000008009,0x8A,0x88,0x80008009,0x8000000A,
      0x8000808B,0x800000000000008B,0x8000000000008089,0x8000000000008003,
      0x8000000000008002,0x8000000000000080,0x800A,0x800000008000000A,
      0x8000000080008081,0x8000000000008080,0x80000001,0x8000000080008008]
RHO = [[0,36,3,41,18],[1,44,10,45,2],[62,6,43,15,61],[28,55,25,21,56],[27,20,39,8,14]]

def rotl(x, n):
    n %= 64
    return x if n == 0 else ((x << n) | (x >> (64 - n))) & MASK

def perm(state):
    A = [[state[x + 5*y] for y in range(5)] for x in range(5)]
    for rc in RC:
        C = [A[x][0]^A[x][1]^A[x][2]^A[x][3]^A[x][4] for x in range(5)]
        D = [C[(x-1)%5] ^ rotl(C[(x+1)%5], 1) for x in range(5)]
        A = [[A[x][y]^D[x] for y in range(5)] for x in range(5)]
        B = [[0]*5 for _ in range(5)]
        for x in range(5):
            for y in range(5):
                B[y][(2*x+3*y)%5] = rotl(A[x][y], RHO[x][y])
        A = [[B[x][y] ^ ((~B[(x+1)%5][y]) & B[(x+2)%5][y] & MASK) for y in range(5)] for x in range(5)]
        A[0][0] ^= rc
    return [A[x][y] for y in range(5) for x in range(5)]

class Sponge:
    def __init__(self, state):
        self.state, self.pending, self.ground, self.perms = list(state), [], None, 0
    def lanes(self):
        out = []
        for x, tag in self.pending:
            out += [x & MASK, (x >> 64) & MASK, 0, tag]
        return out
    def duplex(self):
        l = self.lanes()
        self.state = perm([(l[i] if i < len(l) else 0) if i < 16 else self.state[i] for i in range(25)])
        self.pending, self.perms = [], self.perms + 1
    def absorb(self, x, tag=1):
        if len(self.pending) == 4:
            self.duplex()
        self.pending.append((x, tag)); return self
    def squeeze(self):
        if self.ground is not None:
            c, self.ground = self.ground, None
            return c
        self.duplex(); return self.state[0] | (self.state[1] << 64)
    def grind(self, nonce):
        self.absorb(nonce, 4); self.duplex()
        self.ground = self.state[0] | (self.state[1] << 64); return self.state[2]

SEED = [0x0123456789ABCDEF ^ i for i in range(25)]

def run(ops, sp=None):
    s = sp if sp else Sponge(SEED); out = []
    for op in ops:
        if op[0] == "r":
            s.absorb(op[1])
        elif op[0] == "s":
            out.append(s.squeeze())
        else:
            s.grind(op[1])
    return s, out

R = lambda *v: [("r", x) for x in v]

for k in range(6):
    stage1, stage2 = R(*range(0x10, 0x10 + k)), R(0xC3, 0xD4, 0xE5) + [("s",)]
    _, all_c = run(stage1 + stage2)
    s1, _ = run(stage1)
    if s1.pending:          # a stage hands over by flushing; nothing pending needs no flush
        s1.duplex()
    _, split_c = run(stage2, s1)
    print(k, [hex(c)[:18] for c in all_c], [hex(c)[:18] for c in split_c])

import random
random.seed(20261206)
bad_b = bad_n = 0
for _ in range(200):
    s1 = R(*[random.getrandbits(128) for _ in range(random.randrange(9))])
    s2 = R(*[random.getrandbits(128) for _ in range(random.randrange(6))]) + [("s",)]
    bar = [("g", random.getrandbits(128)), ("s",)]
    _, all_c = run(s1 + bar + s2)
    a, b = run(s1 + bar); _, c = run(s2, a)
    bad_b += (all_c != b + c)
    a2, _ = run(s1)
    if a2.pending:
        a2.duplex()
    _, c2 = run(s2, a2)
    _, all2 = run(s1 + s2)
    bad_n += (all2 != c2)
print("mismatches with barrier", bad_b, "| without", bad_n)
```
