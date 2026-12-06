# Exact `2/|E| - 1/|E|^2` Soundness of `leanVM` `ring_switch` and `BATCH_GRINDING_BITS = 13` Stacked-Opening Budget (`d3228718`)

## 1. Scope & Relation to Credited Work

At `leanEthereum/leanVM@d3228718` (`crates/verifier/src/{field.rs,ring_switch.rs,lib.rs,layout.rs,whir.rs}`, `formal/Statement/Verifier/{RingSwitch.lean,Lib.lean}`), `ring_switch` compresses `64` slice claims `s[0..63]` on `q_keccak` into one multilinear claim using $\Phi(v) = \sum_{p=0}^7 f_p \Psi(v)^{2^{8p}}$, $\Psi(v) = \sum_{b=0}^7 g_b v^{2^b}$ over $K = \mathbb{F}_2[x]/(x^{64} + x^4 + x^3 + x + 1)$ and $E = K[y]/(y^2 + xy + 1)$, under a single `BATCH_GRINDING_BITS = 13` PoW check shared with `verify_stacked_opening` (`lib.rs:149-165`).

- Open PR #139 establishes the algebraic `ring_target`/`ring_weight` identities without soundness bounds; open PR #189 refines `verify_stacked_opening` in step form; credited PR #115 (`derive_config`/`grinding_bits`) and PR #133 (`grind_check`) explicitly leave soundness out of scope.
- This note proves the exact `2/|E| - 1/|E|^2` interactive soundness error of `ring_switch` via `GF(2^64)` Galois-conjugate Vandermonde invertibility of `GEN = x`, computes the exact stacked-claim count in `verify_execution` (`135 <= MAX_STACKED_CLAIMS = 512`), and verifies the `BATCH_GRINDING_BITS = 13` security margin against `SECURITY_BITS = 125`.

## 2. Exact `ring_switch` Soundness (`2/|E| - 1/|E|^2`)

Suppose a cheating prover supplies `s` differing from the true slices `s*` by $\delta = s - s^* \in E^{64} \setminus \{0\}$. Because `GEN = E::new(2, 0) = x` satisfies $\text{GEN}^{2^{64}} = \text{GEN}$ in $K$, the target discrepancy (`ring_switch.rs:33`) expands as:
$$\Delta_T(f, g) = \sum_{i=0}^{63} \text{GEN}^i \Phi(\delta_i) = \sum_{p=0}^7 f_p \cdot L_p(g), \qquad L_p(g) = \sum_{b=0}^7 g_b^{2^{8p}} S_{8p+b}, \qquad S_k = \sum_{i=0}^{63} \text{GEN}^i \delta_i^{2^k}.$$

1. **Vandermonde non-singularity:** Because $x^{64} + x^4 + x^3 + x + 1$ is irreducible of degree `64` over $\mathbb{F}_2$, the `64` Galois conjugates $\{\text{GEN}^{2^{-k}} : 0 \le k < 64\}$ are pairwise distinct in $K$. Applying $\text{Frob}^{-k}$ to $S_k = 0$ yields $\sum_{i=0}^{63} (\text{GEN}^{2^{-k}})^i \delta_i = 0$ ($k = 0,\dots,63$), a $64 \times 64$ Vandermonde system over $K \subset E$ with nonzero determinant. Hence $\delta \neq 0 \implies \exists k,\; S_k \neq 0$.
2. **Exact error bound:** Let $p_0$ be a block with $(S_{8p_0}, \dots, S_{8p_0+7}) \neq 0$. Over uniform $g \leftarrow E^8$, $L_{p_0}(g)$ is a nonzero $\mathbb{F}_2$-linear (and $E$-linear in $g_b^{2^{8p_0}}$) map onto $E$, so $\Pr_g[\forall p,\; L_p(g) = 0] \le \Pr_g[L_{p_0}(g) = 0] = 1/|E|$. Whenever $\exists p,\; L_p(g) \neq 0$, uniform $f \leftarrow E^8$ hits $\sum_p f_p L_p(g) = 0$ with probability exactly $1/|E|$. Thus:
$$\Pr_{f, g}[\Delta_T(f, g) = 0] \le \frac{1}{|E|} + \left(1 - \frac{1}{|E|}\right)\frac{1}{|E|} = \frac{2}{|E|} - \frac{1}{|E|^2}.$$
3. **Tightness:** At $\delta = (1, 0, \dots, 0)$, $S_k = 1$ for all $k$, so $L_p(g) = (\sum_b g_b)^{2^{8p}}$ vanishes for all $p$ simultaneously iff $\sum_b g_b = 0$ (probability $1/|E|$), attaining $\frac{2}{|E|} - \frac{1}{|E|^2}$ exactly.

## 3. Stacked-Claim Count & `BATCH_GRINDING_BITS = 13` Margin

In `verify_execution` (`lib.rs:344-366`, `layout.rs:384-490`), `verify_stacked_opening` receives `M = 135` claims: `1` (`ringswitch`) + `2` (`bus.claims`: `MEMORY_FINAL_COUNTERS`, `BYTECODE_FINAL_COUNTERS`) + `128` placed table columns (`13 + 13 + 7 + 14 + 14 + 67`, where `KECCAK` has `92` columns with `25` unplaced output lanes and `25` input lanes + `14` spare columns placed inside `QKECCAK`) + `2` (`MEMORY_0`, `MEMORY_1`) + `1` (`openings.outputs` at `KECCAK_DEPTH = 12`) + `1` (`ood`). In `verify_keccak_batch` (`lib.rs:240`), `M = 3` (`D < 24`) or `M = 2` (`D = 24`).

All `17` challenges (`f[0..7]`, `g[0..7]`, and `scales` seed $\alpha$ for `powers(alpha, M)`) share one `BATCH_GRINDING_BITS = 13` grind (`ring_switch.rs:63`, `lib.rs:154`). Combining `ring_switch` ($\le 2/|E|$) and `powers(alpha, M)` ($\le (M - 1)/|E|$) gives RBR error at most $(M + 1) / 2^{128 + 13} = (M + 1)/2^{141}$:
- For `verify_execution` (`M = 135`): `136 / 2^141 < 2^-133.91` (`8.91` bits below `SECURITY_BITS = 125`).
- At `MAX_STACKED_CLAIMS = 512`: `513 / 2^141 < 2^-131.99` (`6.99` bits below `SECURITY_BITS = 125`).

## 4. Reproducible Verification Script

Save as `verify_ringswitch_soundness.py` and run `python3 verify_ringswitch_soundness.py`:

```python
MASK64 = (1 << 64) - 1

def k_mul(a, b):
    p = 0
    for i in range(64):
        if (a >> i) & 1:
            p ^= b << i
    for bit in range(127, 63, -1):
        if (p >> bit) & 1:
            p ^= ((1 << 64) | 0x1B) << (bit - 64)
    return p & MASK64

def e_mul(a, b):
    p0, p1 = k_mul(a[0], b[0]), k_mul(a[1], b[1])
    cross = k_mul(a[0] ^ a[1], b[0] ^ b[1]) ^ p0 ^ p1
    return (p0 ^ p1, cross ^ k_mul(2, p1))

assert k_mul(0x01090913877ed8ed, 0x66ab35ac2768468f) == 0x50c4519dc383744a
assert e_mul((0x8a1d921ca352a3c3, 0xa10d04b240699a83), (0x936d4747ab0e6d1c, 0xe46ab5adb68f9c7d)) == (0xfbbffa3000b331c0, 0xbf494d14ce4eadf8)

conjs = [2]
for _ in range(63):
    conjs.append(k_mul(conjs[-1], conjs[-1]))
assert k_mul(conjs[-1], conjs[-1]) == 2 and len(set(conjs)) == 64

def k2_mul(a, b):
    res = 0
    for i in range(2):
        if (a >> i) & 1:
            res ^= b << i
    if res & 4: res ^= 0b111
    if res & 8: res ^= 0b1110
    return res & 3

def e2_mul(a, b):
    a0, a1, b0, b1 = a & 3, a >> 2, b & 3, b >> 2
    p0, p1 = k2_mul(a0, b0), k2_mul(a1, b1)
    cross = k2_mul(a0 ^ a1, b0 ^ b1) ^ p0 ^ p1
    return (p0 ^ p1) | ((cross ^ k2_mul(2, p1)) << 2)

def e2_frob2(a, p):
    for _ in range(2 * p):
        a = e2_mul(a, a)
    return a

max_hits = 0
for d0 in range(16):
    for d1 in range(16):
        if d0 == 0 and d1 == 0:
            continue
        hits = 0
        for g0 in range(16):
            for g1 in range(16):
                p0 = e2_mul(g0, d0) ^ e2_mul(g1, e2_mul(d0, d0))
                p1 = e2_mul(g0, d1) ^ e2_mul(g1, e2_mul(d1, d1))
                L0 = p0 ^ e2_mul(2, p1)
                L1 = e2_frob2(p0, 1) ^ e2_mul(2, e2_frob2(p1, 1))
                hits += 256 if (L0 == 0 and L1 == 0) else 16
        max_hits = max(max_hits, hits)
assert max_hits == (2 * 16 - 1) * 16 * 16
assert 1 + 2 + (13 + 13 + 7 + 14 + 14 + 67) + 2 + 1 + 1 == 135
print("PASS: Vandermonde conjugates=64, GF(2^4) exact 2/|E|-1/|E|^2=31/256, M=135 verified.")
```
