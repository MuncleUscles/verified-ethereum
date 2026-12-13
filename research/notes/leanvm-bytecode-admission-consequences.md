# Bytecode Admission in `leanVM@d3228718`: Exact `LeanIsaProgram` Equivalence, Non-`u32` Backward Offsets, and the Rust/Lean CLI Gap

**Pinned commit:** `leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080`
**Foundation:** `pr-103-479ca912806e-e92517d60c53` (`leanvm-bytecode-check`, 500 pts)

## 1. Summary

Credited record `pr-103` proved that `verifier::Bytecode::new` (`crates/verifier/src/bytecode.rs` L35-39, L104-123) accepts every stacked bytecode from `isa::Program::from` (`crates/isa/src/program.rs` L30-44) and also accepts a 1-instruction `XOR(0, 0, 0)` that no `isa::Program` encodes, leaving open whether such non-encodings let a prover prove anything new. Auditing the full `leanVM@d3228718` tree yields four findings:

1. **Three strictly nested bytecode domains:** `S_isa ⊂ S_check = S_LeanIsa ⊂ S_LeanCLI`. `is_valid_encoding_of_a_leanisa_program` is an **exact bijection** with the image of formal `LeanVM.bytecodeWords : LeanIsaProgram -> List K` (`formal/Statement/LeanIsa.lean` L112-145, L383-413). The gap in `pr-103` separates Rust `isa::Op` (`Off = u32`, offsets in `{g^e | e < 2^32}`) from formal `LeanIsaInstruction` (offsets in full `K = GF(2^64)`).
2. **Execution dichotomy in `S_check \ S_isa`:**
   - **Zero address operands (`o = 0`):** Strictly **unexecutable** for all six opcodes under both `LeanIsa.executeWith` and the verifier's `SEP_MEM` bus (memory addresses are `g^i in K*`, excluding `0`). Such instructions can only sit in unexecuted slots (0-step `logSize = 0` or unreachable/halting slots).
   - **Non-zero non-`u32` offsets (`g^e`, `2^32 <= e <= 2^64 - 2`):** **Executable.** Negative exponents `g^(-k)` resolve `fp * g^(-k) = g^(m - k)` for `m >= k`, enabling direct backward frame addressing strictly unreachable by `crates/isa::Program` (Section 3.2, Witness C).
3. **Consumer map:** `crates/aggregation`, both provers, and benchmarks construct `&Bytecode` only via `isa::Program::from` (`S_isa`). Direct raw-slice callers in-tree are `rust-verifier-cli/src/main.rs` (L87) and the unit test `bytecode.rs` (L149); the public `verifier::Bytecode::new` API exposes `S_check = S_LeanIsa`.
4. **Rust vs. Lean CLI gap (`S_check ⊂ S_LeanCLI`):** `leanvm-rust-verify` calls `Bytecode::new`, rejecting words outside `S_check` with `VerifierError::BytecodeShape`. Compiled Lean `leanvm-verify` (`LeanvmVerify.lean` L52-64 -> `Layout.lean` L563-578) checks only `log2Strict bytecode.length` in `[4, 34]`, admitting raw non-programs such as `[0u64; 16]` (Witness B).

## 2. Exact Inclusion Chain: `S_isa ⊂ S_check = S_LeanIsa ⊂ S_LeanCLI`

Both Rust (`crates/verifier/src/field.rs` L1, L42-56, L113) and Lean (`formal/Statement/Field.lean` L18-20, L49-50) fix `K = GF(2)[x]/(x^64 + x^4 + x^3 + x + 1)`, `E = K[y]/(y^2 + x*y + 1)`, and `g = x = K(2)`. Since `2^64 - 1 = 3 * 5 * 17 * 257 * 641 * 65537 * 6700417` and `g^((2^64-1)/q) != 1` for all seven prime factors `q` (checked in Python; `orderOf_g` in `Field.lean` L49), `g` generates `K*` of exact order `2^64 - 1`.

Comparing `is_valid_encoding_of_a_leanisa_program` (`bytecode.rs` L104-123) against `LeanIsaProgram` / `busEntry` (`LeanIsa.lean` L42-48, L112-145, L367-413) and `isa::Program::from` (`program.rs` L30-103, `isa/src/lib.rs` L24, L69-119):

| Item | `is_valid_encoding_of_a_leanisa_program` | `LeanIsaProgram` / `bytecodeWords` | Rust `isa::Program::from` |
|---|---|---|---|
| Shape | `n = len >> 4`, `n.is_power_of_two()`, `len == n << 4`, `n <= 2^30` | `n = 2^logSize`, `0 <= logSize <= 30`, `len = 16*n` | `n = prog.len()`, power of 2, `n <= 2^30` |
| Slots `0..2` | All `0` (L109) | `0, 0, 0` (L401) | Zero-initialized (`OPCODE_SLOT = 3`) |
| Slot `3` | `1 << op`, `op in 0..=5` (L110) | `Opcode.busCode`: `g^0..g^5 = 1..32` | `g_pow(op as u32)` |
| `XOR/MUL/JUMP` | `4..6` any `u64`; `7..15 == 0` (L115) | 3 operands `: K`; `7..15 == 0` | 3 `u32` -> `{g^e \| e < 2^32}` |
| `SET` | `4..6` any `u64`; `7..15 == 0` (L115) | `o : K`, `(k.limb 0, k.limb 1) : K^2` | `o : u32` -> `g_pow`; `k.c0, k.c1 : u64` |
| `DEREF` | `4..6` any; `(7,8) in {(0,0),(1,0),(0,1)}`; `9..15 == 0` | `o1..o3 : K`; `derefFlags`; `9..15 == 0` | `o1..o3 : u32`; `mode.f_pc(), f_fp()` |
| `KECCAK` | `4..11` any; `12,13 <= 1`; `(14,15) in {(0,0),(1,0),(1,1)}` | 8 offsets `: K`; `inOdd, outOdd`; `keccakOutputFlags` | 8 `u32` offsets; 4 bool flags |

Because `0usize.is_power_of_two() == false`, `n` spans `{2^k | 0 <= k <= 30}` identically. Every opcode branch matches `busEntry` and `instructionSlots` word-for-word, proving `S_check = S_LeanIsa` under `u64 <-> BF64`. In contrast, every address slot of `S_isa` hits only `2^32` of `2^64` words (missing `0` and all `2^64 - 2^32 - 1` powers `g^e` with `e >= 2^32`). Meanwhile, `Statement/Verifier/Layout.lean` `buildLayout` (L563-578) validates only `log2Strict bytecode.length in [4, 34]`, so `S_check ⊂ S_LeanCLI` strictly.

## 3. Execution Dichotomy in `S_check \ S_isa`

Since `S_check = S_LeanIsa`, `LeanVM.knowledgeSoundness_holds` (`formal/Statement/LeanVm.lean` L41-43, L87-120) already holds for every bytecode in `S_check` with respect to `LeanIsa.ValidExecution`.

### 3.1 Zero Address Operands (`o = 0`) Cannot Execute

In `LeanIsa.lean` (L67-73), a memory of `2^kappa` cells (`1 <= kappa <= 30`) defines addresses `g^i in K*` (`i < 2^kappa`); `MemoryImage.read 0 = none`. In `crates/verifier/src/bus.rs` (L173, L200-203, L210, L214) and `multilinear.rs` (L99-107), the memory framework block seeds (`cnt = 1`) and pulls (`cnt = memory_final`) only `index_mle(memory_low) in {g^0, ..., g^(2^kappa - 1)}`. Checking every opcode's memory flushes in `crates/verifier/src/layout.rs`:
- `XOR` / `MUL` (L226-235): unconditional `fp * o_a`, `fp * o_b`, `fp * o_c`.
- `SET` (L246): unconditional `fp * o`.
- `DEREF` (L268-270): unconditional `fp * o1`, `ptr * o2`, `fp * o3`.
- `JUMP` (L290-292): unconditional `fp * o_c`, `fp * o_d`, `fp * o_f`.
- `KECCAK` (L351-371): unconditional `flushes.memory` on all 13 input cells (`o_m0..o_m3, o_tail, o_b8, o_cap`, L365) and output cell `0` (`fp * o_out`, L366); only output cells `1..12` use `memory_if` (L368-369, L180-183), so `o_out = 0` still emits an address-`0` flush.

Any executed row with an address operand `0` pulls `(SEP_MEM, 0, cnt, v)` and pushes `(SEP_MEM, 0, g*cnt, v)` with `cnt != 0` (`count_root != ZERO`, `bus.rs` L153). With no framework seed at `0`, the memory channel cannot balance within `MAX_TABLE_LOG = 30` (`2^30 < 2^64 - 1`). Thus `o = 0` answers `pr-103`'s question negatively: it can never execute and only survives in unexecuted slots (e.g., `logSize = 0` where `pcInitial = 1 = pcFinal` halts in 0 steps, `LeanIsa.lean` L312-318, or unreachable/halting slots).

### 3.2 Non-Zero Non-`u32` Offsets (`2^32 <= e <= 2^64 - 2`) Enable Backward Frame Addressing

In `S_isa`, every offset is `g^e` with `0 <= e < 2^32` (`program.rs` L73, L107-123). For `kappa <= 30` and `fp = g^m` (`0 <= m < 2^30`), `m + e < 2^30 + 2^32 < 2^64 - 1`, so `fp * g^e` can never wrap modulo `2^64 - 1` to address an index `< m`. In `S_check \ S_isa`, setting `o = g^(-k) = g^(2^64 - 1 - k)` resolves `fp * o = g^(m - k)` for `m >= k`, enabling valid multi-step executions that read cells strictly below `fp` via direct frame offsets without `DEREF` or returning to `fp = 1`.

## 4. Concrete Witnesses and Fiat-Shamir IVs

Computed over `GF(2)[x]/(x^64 + x^4 + x^3 + x + 1)` with `fiat_shamir_iv = Keccak256(b"leanvm-v1" || le_u64_words)` (`bytecode.rs` L40-47, `layout.rs` L68): `g^(-1) = 0x800000000000000d`, `g^(-2) = 0xc00000000000000b`, `g^(2^32 - 1) = 0xae3111b3bb81428f`, `g^(2^32) = 0x5c62236777028505`.

| Witness | Size | Domain | `Bytecode::new` | Lean `buildLayout` | Realizability | `fiat_shamir_iv` (hex) |
|---|---|---|---|---|---|---|
| **A**: 1-inst `XOR(0,0,0)` (`pr-103`) | `n=1` (128 B) | `S_check \ S_isa` | Accept | Accept | 0-step only (`pcInitial=pcFinal=1`) | `9f4a60bfb9081e0006c5f1953d80f93ca8b4b5b11a549941f24badf860b663d9` |
| **B**: 1-inst `[0u64; 16]` | `n=1` (128 B) | `S_LeanCLI \ S_check` | Reject (`BytecodeShape`) | Accept (`logBytecode=0`) | Not a `LeanIsaProgram`; 0-step bus balances | `d68d50ab090d754fde8598988cd4e7803e5ee4e2f860fe62c27c3699b37cb949` |
| **C**: 4-inst backward-offset | `n=4` (512 B) | `S_check \ S_isa` | Accept | Accept | 3-step `ValidExecution` reading below `fp` | `ed0acd288f1fb18a674ea1da283efcbd423c21ebe6f7ef5421840a73ed7de500` |

**Witness C (`n = 4`, `logSize = 2`, `pcFinal = g^3 = 8`, `fpFinal = 1`):** `pc=0`: `JUMP(1, 8, 16)`; `pc=1`: `XOR(g^(-2), g^(-1), 1)`; `pc=2`: `JUMP(g^(-2), 8, 16)`; `pc=3`: `XOR(1, 1, 1)`. With `kappa = 3`, `publicInput = (E(1,0), E(0x42,0))`, and `mem[g^0..g^6] = [E(1,0), E(0x42,0), E(0x43,0), E(2,0), E(4,0), E(8,0), E(1,0)]`:
1. `(g^0, g^0)` -> `JUMP` (`c=1!=0`, `d=g^1`, `f=g^2`) -> `(g^1, g^2)`.
2. `(g^1, g^2)` -> `XOR` reads `mem[g^2*g^(-2)]=mem[g^0]=E(1,0)`, `mem[g^2*g^(-1)]=mem[g^1]=E(0x42,0)`, verifies `mem[g^2]=E(0x43,0)` -> `(g^2, g^2)`.
3. `(g^2, g^2)` -> `JUMP` reads `c=mem[g^0]=E(1,0)`, `d=mem[g^5]=E(g^3,0)`, `f=mem[g^6]=E(g^0,0)` -> `(g^3, g^0) = Registers.final`.

## 5. Consumer Map and Rust vs. Lean CLI Divergence

| Call site | Location | Bytecode source | Enforced domain |
|---|---|---|---|
| `Program::from` | `crates/isa/src/program.rs` L41 | `encode(&Op)` -> `Bytecode::new` | `S_isa` |
| `AggregateProof::verify`, `DeferredBytecodeClaim::recompute` | `crates/aggregation/src/{proof.rs:69, deferred.rs:52-58}` | `unified_guest().bytecode()` | `S_isa` |
| Stable & experimental provers, benches, portable tests | `crates/{stable,experimental}_prover/.../cpu/mod.rs` L273, L389; `bench/` | `program.bytecode()` | `S_isa` |
| Unit test `evaluate_matches_the_fold` | `crates/verifier/src/bytecode.rs` L149 | Raw xorshift `Vec<u64>` (`0xdc1b77ae0bf34dad`, ...) | `S_check` |
| `leanvm-rust-verify` | `formal/lean_vm/scripts/rust-verifier-cli/src/main.rs` L87-88 | Raw file bytes -> `Bytecode::new` | `S_check` |
| `leanvm-verify` | `formal/lean_vm/cli/LeanvmVerify.lean` L52-64 -> `Layout.lean` L563-578 | Raw file bytes -> `decodeWords` -> `Verifier.verify` | `S_LeanCLI` |
| Public crate API | `crates/verifier/src/lib.rs` L25, L192 | Caller-supplied `&[u64]` -> `Bytecode::new` | `S_check` |

**Differential CLI gap:** `leanvm-rust-verify` rejects Witness B (`[0u64; 16]`) at `Bytecode::new` (`VerifierError::BytecodeShape`), whereas `leanvm-verify` has no slot-validity check and accepts `buildLayout` (`logBytecode = 0`). On a 0-step proof (`table_rows = [0; 6]`), no instruction table row executes, `SEP_BYTECODE` cancels with `bytecode_final_counters = [1]`, and the bytecode sumcheck evaluates the all-zero multilinear to `0`, yielding an accepted 0-step proof in Lean on a bytecode Rust rejects. (`scripts/fuzz-verifier.py` mutates proof streams on `Program::from` fixtures, so it does not trigger this bytecode-file divergence.)

## 6. Scope and Limitations

This note claims no soundness break in `leanVM`, no bug in `crates/aggregation` (which pins `unified_guest()` via `Program::from`), and no defect in `pr-103`. Upstream can tighten conformance by (1) noting in `bytecode.rs` L34 that `Bytecode::new` admits full `LeanIsaProgram` (`K` operands) rather than only `isa::Program` (`u32` `g_pow`), and (2) adding an `isValidEncoding` check to `LeanvmVerify` if raw bytecode parity with `leanvm-rust-verify` is desired. Audit is by source inspection at `d3228718` plus Python GF(2^64)/Keccak-256 checks; neither the Rust crates nor Lean executables were compiled here.
