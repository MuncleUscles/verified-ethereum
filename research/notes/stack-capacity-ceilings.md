# The 2^30 stack makes leanVM's documented instance caps unreachable: exact effective ceilings (d3228718)

## 1. Result

At `leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080` the verifier admits an announcement only if the stacked-witness log is in `16..=30` (`crates/verifier/src/lib.rs` L277, after `build_layout`, `layout.rs` L580-631). Every committed column is a block of the stack (`stack`, L558-566; `column_kappas`, L531-544), so the caps announced separately (`MAX_LOG_MEMORY = MAX_TABLE_LOG = MAX_LOG_BYTECODE = 30`, `layout.rs` L86-91) are not reachable. For a run with memory log `m`, bytecode log `b` (instructions) and table heights `t_0..t_5` (KECCAK height `h = max(t_5, 9)`), exactly:

`total = 3*2^m + 2^b + 2^(h+6) + 28*2^h + 13*2^t0 + 13*2^t1 + 7*2^t2 + 14*2^t3 + 14*2^t4`, and `stack_log = max(16, ceil_log2(total))`.

(`28 = 92 - 14 - 25 - 25`: the KECCAK columns that ride q_keccak slots or are uncommitted output lanes have no block of their own.) Consequences, with all other resources at their floors:

| resource | documented cap (log) | largest admissible |
|---|---|---|
| bytecode instructions | 30 | **29** |
| memory cells | 30 | **28** |
| XOR / MUL rows | 30 | **26** |
| SET rows | 30 | **27** |
| DEREF / JUMP rows | 30 | **26** |
| KECCAK rows (steps) | 30 | **23** |

A bytecode of `2^30` instructions is announceable (`build_layout` accepts raw log 34) but its counter column alone is the whole `2^30` stack, so every execution has `stack_log >= 31` and is rejected: `min_execution_stacked_log(30) = 31`, `(29) = 30`. At `b = 29` only memory `<= 2^27` fits. Jointly (largest memory log, largest uniform height of the five small tables): `(28, 22)` for `b <= 27`, `(27, 22)` at `b = 28`, `(27, 21)` at `b = 29`.

Nothing here is a soundness problem: the caps keep read counts below `2^64 - 1` (spec 6.2) and are safe upper bounds. The point is that the numbers an implementer or the Lean `Sizes.Admissible` can actually realise are far lower than the stated `2^30` for every resource, and the largest bytecode is `2^29`, not `2^30`. The prover already refuses a run with `mu > MAX_STACKED_LOG` (`lean_vm_core/src/cpu/mod.rs` L157) and its `MAX_CELLS = 2^(MAX_STACKED_LOG-2) = 2^28` (`cpu/hints.rs` L12) agrees with the memory ceiling; its `MAX_INDEX = 2^MAX_LOG_BYTECODE` (L16) does not reflect the bytecode ceiling 29.

## 2. Evidence (exact integer arithmetic, no floating point)

1. Append the Rust module below to `crates/verifier/src/layout.rs`; run `cargo test --release -p verifier --lib stack_capacity -- --nocapture` (a recent stable Rust; 1.85 fails on unstable library features, 1.100.1 was used). It checks (a) the closed form equals the code's `stack(column_kappas(..))` on 20,000 random `(m, b, t)` and `min_execution_stacked_log` for every `b = 0..=30`; (b) `build_layout` on real XOR programs (`Bytecode::new`, `b = 0..=16`, no rows) returns the same `stack_log`; (c) `b = 30` never fits, `b = 29` fits exactly when `m <= 27`; (d) prints the ceilings.
2. Pipe its output through the Python script (independent re-derivation, pure Python integers): `cargo test ... --nocapture | python3 check_frontier.py` prints `PASS`.

Mutation testing (each applied to `layout.rs`, then the test run): bytecode column `+1` bit: killed; third memory column removed: killed; KECCAK floor 9 to 10: killed; q_keccak slot bits `-1`: killed; SET table gets an extra column: killed; `MIN_LOG_MEMORY` 1 to 2: **survives** (it changes `total` by 6 cells and never crosses a power of two for `b = 0..30`, so the log-valued oracle cannot see it; an equivalent mutant at this granularity).

```rust
#[cfg(test)]
mod stack_capacity {
    use super::*;
    use crate::bytecode::Bytecode;

    /// Own-block columns per table: widths 13,13,7,14,14,92 minus KECCAK's 14 spare-slot, 25 input-lane and 25 output-lane columns.
    const OWN: [u64; 6] = [13, 13, 7, 14, 14, 28];
    fn clog(total: u64) -> usize {
        (64 - (total - 1).leading_zeros()) as usize
    }
    /// First principles: 3 memory columns, 1 bytecode-counter column, q_keccak (2^(h+6)), then the own-block table columns.
    fn closed(lm: usize, lb: usize, t: [usize; 6]) -> usize {
        let h = t[5].max(9);
        let total = 3 * (1u64 << lm) + (1 << lb) + (1 << (h + 6)) + 28 * (1 << h)
            + (0..5).map(|i| OWN[i] << t[i]).sum::<u64>();
        MIN_STACKED_LOG.max(clog(total))
    }
    fn code(lm: usize, lb: usize, t: [usize; 6]) -> usize {
        let t = [t[0], t[1], t[2], t[3], t[4], t[5].max(KECCAK_MIN_STEPS_LOG)];
        stack(&column_kappas(&tables(), lm, lb, &t)).1
    }

    #[test]
    fn closed_form_matches_code_and_build_layout() {
        let mut s = 0x9E37_79B9_7F4A_7C15u64;
        let mut next = move |m: u64| { s ^= s << 13; s ^= s >> 7; s ^= s << 17; (s % m) as usize };
        for _ in 0..20_000 {
            let (lm, lb) = (1 + next(30), next(31));
            let t = [next(31), next(31), next(31), next(31), next(31), next(31)];
            assert_eq!(code(lm, lb, t), closed(lm, lb, t), "{lm} {lb} {t:?}");
        }
        for lb in 0..=MAX_LOG_BYTECODE {
            assert_eq!(min_execution_stacked_log(lb), closed(1, lb, [0, 0, 0, 0, 0, 9]));
        }
        // The same numbers through build_layout on real programs (XOR instructions), no row announced.
        for lb in 0..=16usize {
            let n = 1usize << lb;
            let mut words = vec![0u64; n << BUS_BITS];
            words[3 * n..4 * n].fill(1 << OP_XOR);
            let bytecode = Bytecode::new(&words).unwrap();
            let layout = build_layout(&bytecode, MIN_LOG_MEMORY as u64, &[0; 6]).unwrap();
            assert_eq!(layout.stack_log, min_execution_stacked_log(lb), "lb = {lb}");
        }
    }

    /// The cap MAX_LOG_BYTECODE = 30 is unreachable: its counter column alone is the whole 2^30 stack.
    #[test]
    fn largest_bytecode_leaves_no_room() {
        assert_eq!(MAX_LOG_BYTECODE, MAX_STACKED_LOG);
        assert_eq!(min_execution_stacked_log(MAX_LOG_BYTECODE), MAX_STACKED_LOG + 1);
        assert_eq!(min_execution_stacked_log(MAX_LOG_BYTECODE - 1), MAX_STACKED_LOG);
        // build_layout admits it (raw log 34 = 30 + BUS_BITS), then lib.rs rejects stack_log > MAX_STACKED_LOG.
        assert!((BUS_BITS..=MAX_LOG_BYTECODE + BUS_BITS).contains(&(MAX_LOG_BYTECODE + BUS_BITS)));
        for lb in MAX_LOG_BYTECODE - 1..=MAX_LOG_BYTECODE {
            for lm in MIN_LOG_MEMORY..=MAX_LOG_MEMORY {
                let fits = code(lm, lb, TABLE_LOG_FLOORS) <= MAX_STACKED_LOG;
                assert_eq!(fits, lb == MAX_LOG_BYTECODE - 1 && lm <= 27, "lb {lb} lm {lm}");
            }
        }
    }

    /// Effective ceilings under MAX_STACKED_LOG = 30, one resource at a time (everything else at its floor), and the
    /// joint frontier by bytecode size (largest memory log, largest uniform height of the five small tables).
    #[test]
    fn frontier() {
        let fits = |lm, lb, t| code(lm, lb, t) <= MAX_STACKED_LOG;
        let top = |f: &dyn Fn(usize) -> bool| (0..=MAX_TABLE_LOG).rev().find(|&x| f(x)).map_or(-1, |x| x as i32);
        println!("LIMIT memory {}", top(&|m| m >= 1 && fits(m, 0, TABLE_LOG_FLOORS)));
        println!("LIMIT bytecode {}", top(&|b| fits(1, b, TABLE_LOG_FLOORS)));
        for i in 0..6 {
            let at = |x: usize| { let mut t = TABLE_LOG_FLOORS; t[i] = x; t };
            println!("LIMIT table{i} {}", top(&|x| fits(1, 0, at(x))));
        }
        for lb in 0..MAX_LOG_BYTECODE {
            let lm = top(&|m| m >= 1 && fits(m, lb, TABLE_LOG_FLOORS));
            let t = top(&|t| fits(1, lb, [t; 6]));
            println!("FRONTIER {lb} {lm} {t}");
        }
    }
}
```

```python
# usage: cargo test --release -p verifier --lib stack_capacity -- --nocapture | python3 check_frontier.py
import sys
OWN = [13, 13, 7, 14, 14, 28]          # own-block columns per table (KECCAK: 92 - 14 - 25 - 25)
def stack(lm, lb, t):
    t = list(t); t[5] = max(t[5], 9)
    total = 3 * 2**lm + 2**lb + 2**(t[5] + 6) + 28 * 2**t[5] + sum(OWN[i] * 2**t[i] for i in range(5))
    return max(16, (total - 1).bit_length())
fits = lambda lm, lb, t: stack(lm, lb, t) <= 30
top = lambda f: max([x for x in range(31) if f(x)] or [-1])
floors = [0, 0, 0, 0, 0, 9]
want = {"LIMIT memory": top(lambda m: m >= 1 and fits(m, 0, floors)), "LIMIT bytecode": top(lambda b: fits(1, b, floors))}
for i in range(6):
    want[f"LIMIT table{i}"] = top(lambda x: fits(1, 0, [x if j == i else floors[j] for j in range(6)]))
for lb in range(30):
    want[f"FRONTIER {lb}"] = (top(lambda m: m >= 1 and fits(m, lb, floors)), top(lambda t: fits(1, lb, [t] * 6)))
got, seen = {}, 0
for line in sys.stdin:
    p = line.split()
    if line.startswith("LIMIT"): got[f"LIMIT {p[1]}"] = int(p[2])
    elif line.startswith("FRONTIER"): got[f"FRONTIER {p[1]}"] = (int(p[2]), int(p[3]))
assert got == want and len(got) == 38, (got, want)
assert stack(1, 30, floors) == 31 and stack(1, 29, floors) == 30
print("PASS: Rust frontier == independent Python closed form;", "effective ceilings:", {k: v for k, v in got.items() if k.startswith("LIMIT")})
```

## 3. Prior art and novelty

- The pinned Lean statement states the caps and `Sizes.Admissible` including `leanIsaμ <= maxMu = 30` (`formal/lean_vm/LeanVM/Protocol/LeanIsa.lean` L357-358, L598) and a test that the floor announcement is admissible (`formal/lean_vm/tests/LeanVMTests/Parameters/Isa.lean` L220); it does not derive the ceilings that the stack bound imposes on each resource.
- PR searches on 6 Dec 2026 (title and body of every open and closed PR on all four Portal tracks, 907 PRs) for `MAX_STACKED_LOG`, `MAX_LOG_BYTECODE`, `MAX_TABLE_LOG`, `MAX_LOG_MEMORY`, `min_execution_stacked_log`, `stack log`, `instance cap`, `effective ceiling`: no hit. Nearest: verified-ethereum#220 (`build_layout` refinement; notes only that the caller enforces stack log 30), #130 (`qkeccak_slot` slots), #118 (credited, `stack_offsets` alignment). None computes the stack total as a function of the announced sizes or the resulting limits.
- Different from the above: those prove how blocks are placed; this derives what fits.

## 4. Limitations

Hand-derived closed form, validated against the pinned Rust (not extracted into Lean); bus blocks (`bus_layout`) are not part of the stack and are not analysed; ceilings are one-resource-at-a-time with the rest at floors, plus the stated joint frontier; the Rust test is evidence, not a machine-checked proof; the `MIN_LOG_MEMORY` mutant survives. Whether to lower the caps, document the ceilings or leave them loose is the maintainers' call.
