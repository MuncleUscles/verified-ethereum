# leanVM's Rust `verify_keccak_batch` at every admitted depth

Pin: `leanEthereum/leanVM@d3228718`.

## Gap

The Lean statement fixes the Keccak reduction's depth. `formal/Statement/Verifier/Layout.lean:44` sets
`keccakDepth := 12`, and `verifyKeccakLayer` (`Statement/Verifier/Keccak.lean:100`) uses that constant.

The public Rust `verify_keccak_batch` (`crates/verifier/src/lib.rs:209-255`) takes `depth` from its caller. It admits a
shape when all of these hold (checks at `lib.rs:216-227`, constants at `layout.rs:82-94`):

- `log_steps >= 9`
- `depth > 0`
- `24 % depth == 0`
- `16 <= log_steps + slot_bits <= 30`, where `slot_bits = ceil(log2(25*24/depth))` (`keccak.rs:70`)

Only depth 12 is specified in Lean or used by execution proofs (`layout.rs:496-501`). `LIMITATIONS.md` says the Rust
verifier is "tested against the Lean, not proved equal to it". No PR on this track covers `verify_keccak_batch` or
`KeccakShape`. #130 covers the depth-12 slot map and #147/#148 cover `linear_transpose`.

## Results

**R1. Admitted domain.**

| d | segments | seg_bits | padded segments | slot_bits | log_steps range |
|---:|---:|---:|---:|---:|---|
| 1 | 24 | 5 | 8 | 10 | 9..20 |
| 2 | 12 | 4 | 4 | 9 | 9..21 |
| 3 | 8 | 3 | 0 | 8 | 9..22 |
| 4 | 6 | 3 | 2 | 8 | 9..22 |
| 6 | 4 | 2 | 0 | 7 | 9..23 |
| 8 | 3 | 2 | 1 | 7 | 9..23 |
| 12 (Lean) | 2 | 1 | 0 | 6 | **10**..24 |
| 24 | 1 | 0 | 0 | 5 | **11**..25 |

**R2. Iota schedule.** `verify_layer` uses `KECCAK_RC[d*(m+1)-step-1]` (`keccak.rs:144`). That is Lean's expression
(`Keccak.lean:110`) with `keccakDepth` replaced by `d`. For every admitted `d`, `(m, step)` on `[0, 24/d) x [0, d)`
maps bijectively onto the 24 rounds:

- segment `m` covers rounds `[dm, d(m+1))`;
- `step = 0` is the segment's last round;
- no round is skipped or repeated.

The round constants are rebuilt from the FIPS 202 LFSR.

**R3. Padding.** For d = 1, 2, 4 and 8 the segment cube has 8, 4, 2 and 1 padded points. All three places treat them
the same way, as zero input and zero output states:

- the layer check's iota sum runs `.take(segments)` (`keccak.rs:143`);
- the first claim is `committed + eq(seg)[segments-1]*output` (`keccak.rs:259-266`);
- both openings weigh only real segments (`open`, `keccak.rs:218`), and padded segments have no committed slots.

That is a valid execution only because a Keccak round without iota fixes the zero state (theta, rho and pi are linear,
and `chi(0) = 0`). A round with any real constant does not. The extended computation is therefore honest, and the GKR
over the padded cube follows the power-of-two argument. This is a written argument, not a Lean proof.

**R4. Upstream code, run at all depths.** Upstream's end-to-end test covers d = 6, 8, 12 and 24. The tests below reuse
its `end_to_end`, `prove` and `verify` unchanged.

- **d = 1, 2, 3, 4.** Honest proofs verify. Every sampled single-scalar change is rejected with the error that
  upstream's `keccak_check` predicts.
- **All 8 depths, at the least admitted batch.** A proof is rejected at each of the other 7 depths:
  - 43 of the 56 pairs fail with `GrindingNonce`. `depth` is statement word 1 (`lib.rs:229-236`), so the transcript
    differs from the first grind.
  - 13 pairs fail with `CommittedSize`, where `log_steps` falls below the other depth's floor.
  - Depths 0, 5, 7, 9, 10, 11, 13, 16, 25 and 48 give `CommittedSize`.
- **Measured values.** Segments, slot bits and least `log_steps` match R1. Streams are 387, 465, 546, 646, 824, 1020,
  1408 and 2568 scalars.

The full crate suite passes with the patch (12/12, rustc 1.100.1, release).

**R5. Size-gate gap.** `KECCAK_MIN_STEPS_LOG = 9` ("at least one block of 512 steps", `layout.rs:83`) and the prover's
`Shape::new` (`keccak_gkr/src/witness.rs:30-43`) both admit three shapes: (12, 9), (24, 9) and (24, 10). For each:

- the verifier returns `CommittedSize` for every proof;
- the stable prover panics (`pcs/src/stack_open.rs:104`, "invalid WHIR shape") instead of returning an error.

This affects only the standalone batch API, which upstream documents as exposed for benchmarks and tests. Execution
proofs stack the Keccak column with the rest of the trace. It is a contract mismatch, not a soundness break. Fix:
state `max(9, 16 - slot_bits)` in `Shape::new`, or return an error.

## Reproduce

1. Check out leanVM at `d3228718` and append the Rust below to `crates/stable_prover/keccak_gkr/src/tests.rs`.
2. Run `cargo test --release -p stable_keccak_gkr research_ -- --nocapture --test-threads=1 > run.log 2>&1`. This
   needs edition 2024 and `is_multiple_of`; tested with 1.100.1.
3. Run `python3 schedule.py run.log`. It prints R1, checks R2, R3 and R5, checks every `RESULT`/`CROSS`/`GAP` line,
   and ends with `ALL CHECKS PASS`.

```rust
fn min_log_steps(d: usize) -> usize {
    let slots = 25 * (24 / d);
    9usize.max(16 - (usize::BITS - (slots - 1).leading_zeros()) as usize)
}

#[test]
fn research_untested_depths_end_to_end() {
    for d in [1, 2, 3, 4] {
        end_to_end(600, d);
    }
}

#[test]
fn research_depth_binding() {
    let (ds, iv) = ([1usize, 2, 3, 4, 6, 8, 12, 24], primitives::hash::hash(LABEL));
    let mut rng = Rng::new(91);
    for &d in &ds {
        let n = 1usize << min_log_steps(d);
        let inputs: Vec<[u64; STATE_LANES]> = (0..n.min(600)).map(|_| std::array::from_fn(|_| rng.next_u64())).collect();
        let shape = Shape::new(n, d);
        let mut committed = vec![F64(0); 1 << shape.stack_log()];
        Witness::generate(shape, &inputs, &mut committed);
        let proof = prove(shape, &inputs, &committed, F128::ZERO);
        verify(shape, &proof).unwrap();
        for &o in ds.iter().filter(|&&o| o != d) {
            let r = verifier::verify_keccak_batch(&iv, shape.n_log(), o, MIN_LOG_INV_RATE, &proof);
            println!("CROSS {d} at {o}: {:?}", r.as_ref().unwrap_err());
            assert!(r == Err(VerifierError::GrindingNonce) || r == Err(VerifierError::CommittedSize));
        }
        for o in [0usize, 5, 7, 9, 10, 11, 13, 16, 25, 48] {
            let r = verifier::verify_keccak_batch(&iv, shape.n_log(), o, MIN_LOG_INV_RATE, &proof);
            assert_eq!(r, Err(VerifierError::CommittedSize));
        }
        println!("RESULT depth {d}: segments {}, slot_log {}, least log_steps {}, stream {}",
            shape.segments(), shape.slot_log(), shape.n_log(), proof.stream.len());
    }
}

#[test]
fn research_size_gate_gap() {
    let iv = primitives::hash::hash(LABEL);
    let empty = Proof { stream: vec![], merkle_openings: vec![] };
    for d in [1usize, 2, 3, 4, 6, 8, 12, 24] {
        for log_steps in 9..min_log_steps(d) {
            let r = verifier::verify_keccak_batch(&iv, log_steps, d, MIN_LOG_INV_RATE, &empty);
            assert_eq!(r, Err(VerifierError::CommittedSize));
            let shape = Shape::new(1 << log_steps, d);
            let inputs = vec![[0u64; STATE_LANES]; 1];
            let mut committed = vec![F64(0); 1 << shape.stack_log()];
            Witness::generate(shape, &inputs, &mut committed);
            let p = std::panic::catch_unwind(|| prove(shape, &inputs, &committed, F128::ZERO));
            assert!(p.is_err());
            println!("GAP depth {d} log_steps {log_steps}: verifier CommittedSize, prover panicked");
        }
    }
}
```

```python
# leanVM@d3228718 verify_keccak_batch depth replay. Usage: python3 schedule.py [run.log]
import sys, re
R, MIN_STEPS, LO, HI = 24, 9, 16, 30
clog2 = lambda n: (n - 1).bit_length()
def rc_bit(t):
    r = 1
    for _ in range(t % 255):
        r <<= 1
        if r & 0x100: r ^= 0x171
    return r & 1
RC = [sum(rc_bit(j + 7*i) << ((1 << j) - 1) for j in range(7)) for i in range(R)]  # FIPS 202
assert RC[1] == 0x8082 and RC[23] == 0x8000000080008008
ROT = [[0,36,3,41,18],[1,44,10,45,2],[62,6,43,15,61],[28,55,25,21,56],[27,20,39,8,14]]
M = (1 << 64) - 1
rol = lambda v, n: ((v << n) | (v >> (64 - n))) & M if n else v
def rnd(a, rc):
    c = [a[x]^a[x+5]^a[x+10]^a[x+15]^a[x+20] for x in range(5)]
    a = [a[i] ^ c[(i-1) % 5] ^ rol(c[(i+1) % 5], 1) for i in range(25)]
    b = [0]*25
    for x in range(5):
        for y in range(5): b[y + 5*((2*x + 3*y) % 5)] = rol(a[x + 5*y], ROT[x][y])
    a = [b[i] ^ (~b[(i+1) % 5 + 5*(i//5)] & b[(i+2) % 5 + 5*(i//5)]) for i in range(25)]
    a[0] ^= rc
    return a
Z = [0]*25
assert rnd(Z, 0) == Z and all(rnd(Z, c) != Z for c in RC)  # R3
rows = {}
print("d segs seg_bits padded slot_bits min_log_steps max_log_steps")
for d in [d for d in range(1, R+1) if R % d == 0]:
    s = R // d; sb = clog2(25*s)
    rows[d] = (s, sb, max(MIN_STEPS, LO - sb))
    print(d, s, clog2(s), 2**clog2(s) - s, sb, rows[d][2], HI - sb)
    idx = {d*(m+1) - k - 1: (m, k) for m in range(s) for k in range(d)}  # keccak.rs:144
    assert sorted(idx) == list(range(R)) and all(d*m <= i < d*(m+1) for i, (m, _) in idx.items())  # R2
gap = sorted((d, l) for d, r in rows.items() for l in range(MIN_STEPS, r[2]))
assert gap == [(12, 9), (24, 9), (24, 10)]; print("gap", gap)  # R5
if len(sys.argv) > 1:
    t = open(sys.argv[1]).read()
    got = re.findall(r"RESULT depth (\d+): segments (\d+), slot_log (\d+), least log_steps (\d+)", t)
    assert len(got) == 8 and all(rows[int(d)] == (int(s), int(b), int(l)) for d, s, b, l in got)
    assert sorted((int(a), int(b)) for a, b in re.findall(r"GAP depth (\d+) log_steps (\d+)", t)) == gap
    x = re.findall(r"CROSS (\d+) at (\d+): (\w+)", t)
    assert len(x) == 56 and all(e == ("CommittedSize" if int(l) < rows[int(o)][2] else "GrindingNonce")
        for d, o, e in x for l in [rows[int(d)][2]])
    assert "test result: ok. 3 passed" in t; print("Rust log matches")
print("ALL CHECKS PASS")
```

## Limits

- Rust execution plus a written argument for R3. No Lean proof, and no refinement theorem between `verify_keccak` and
  `verifyKeccakLayer`.
- Tests use the least admitted batch per depth (600 instances for R4's first part), sampled tampering, and
  `log_inv_rate = 1` only.
- R5 concerns the benchmark API only.
