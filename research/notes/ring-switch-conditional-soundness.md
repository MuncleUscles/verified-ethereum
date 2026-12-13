# Conditional Soundness of `leanVM` `ring_switch` (`2/|E| - 1/|E|^2`) and Source-Derived Stacked-Claim Count (`d3228718`)

## 1. Claim and Relation to Credited Work

At `leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080` (`crates/verifier/src/{ring_switch.rs,lib.rs,layout.rs,bus.rs,keccak.rs}`, `formal/Statement/Verifier/{RingSwitch.lean,Lib.lean}`), `ring_switch` folds `64` slice claims `s[0..63]` into a single multilinear target via $\Phi(v) = \sum_{p=0}^7 f_p \Psi(v)^{2^{8p}}$ and $\Psi(v) = \sum_{b=0}^7 g_b v^{2^b}$ over $K = \mathbb{F}_2[x]/(x^{64} + x^4 + x^3 + x + 1)$ and $E = K[y]/(y^2 + xy + 1)$ (`|E| = 2^128`), immediately before `verify_stacked_opening` batches all stack claims with `powers(alpha, M)`.

Prior credited records on this track already prove:
- `ring-switch-identities.json`: the exact algebraic expansion `ring_target = sum_i Phi(s_i) GEN^i` when `GEN^(2^64) = GEN` and `Phi` additivity;
- `leanvm-ring-weight-dense-extension.json`: equivalence of `ring_weight` to the dense Boolean extension `Phi(eq(r, u))`;
- `leanvm-stacked-batch-sound.json`: the polynomial batching bound `(n - 1)/|E|` for `powers(r, n)` / `dot` in `verify_stacked_opening`.

Building directly on those credited identities without modifying them, this note establishes:
1. **Conditional `ring_switch` soundness (`2/|E| - 1/|E|^2`) and tightness:** For any fixed nonzero slice discrepancy $\delta = s - s^* \in E^{64} \setminus \{0\}$ and independent uniform $f, g \leftarrow E^8$, $\Pr_{f, g}[\Delta_T(f, g) = 0] \le 2/|E| - 1/|E|^2$, attained with equality at $\delta = (1, 0, \dots, 0)$.
2. **Source-derived stacked-claim count (`M = 137`) and unground interactive union bound:** Auditing `layout.rs`, `bus.rs`, `keccak.rs`, and `lib.rs` (and `Lib.lean`) line by line gives **`M = 137`** claims in `verify_execution` (`<= MAX_STACKED_CLAIMS = 512`), correcting the earlier `135` count in withdrawn PR #213 (whose breakdown omitted `MEMORY_0`/`MEMORY_1` inside `bus.claims` at `bus.rs:176-184`), and `M in {2, 3}` in `verify_keccak_batch`. Combining `ring_switch` (`<= 2/|E|`) with credited `leanvm-stacked-batch-sound.json` (`<= (M - 1)/|E|`) under idealized independent uniform `f, g, alpha` and fixed error gives the unground interactive union bound `(M + 1)/|E|`: `138 / 2^128` for `verify_execution`, `4 / 2^128` (`depth < 24`) or `3 / 2^128` (`depth = 24`) for `verify_keccak_batch`, and `<= 513 / 2^128` up to `MAX_STACKED_CLAIMS = 512`. No Fiat-Shamir PoW grinding reduction or security margin beyond `(M + 1)/2^128` is claimed.

## 2. Proof of the Conditional `ring_switch` Lemma (`2/|E| - 1/|E|^2`)

Let $\delta = s - s^* \in E^{64} \setminus \{0\}$. Since $x = \text{GEN} \in K$ satisfies $\text{GEN}^{2^{64}} = \text{GEN}$ and `ring-switch-identities.json` establishes additivity of $\Phi$ and `ring_target(s, f, g) = sum_{i=0}^{63} GEN^i Phi(s_i)`, the target error $\Delta_T(f, g) = \text{ring\_target}(s, f, g) - \text{ring\_target}(s^*, f, g)$ equals
$$\Delta_T(f, g) = \sum_{p=0}^7 f_p L_p(g), \qquad L_p(g) = \sum_{b=0}^7 g_b^{2^{8p}} S_{8p+b}, \qquad S_k = \sum_{i=0}^{63} \text{GEN}^i \delta_i^{2^k}.$$

1. **Non-vanishing syndrome ($S_k \neq 0$):** Because $P(x) = x^{64} + x^4 + x^3 + x + 1$ is irreducible over $\mathbb{F}_2$ (Rabin test verified below), $K = \mathbb{F}_{2^{64}}$ and $\text{GEN} = x$ has $64$ pairwise distinct Galois conjugates $\{\text{GEN}^{2^{-k}} : 0 \le k < 64\}$. Suppose $S_k = 0$ for all $0 \le k < 64$. Applying the automorphism $z \mapsto z^{2^{-k}}$ of $E$ (which fixes $\mathbb{F}_2$ and acts on $K \subset E$) yields
   $$\sum_{i=0}^{63} \bigl(\text{GEN}^{2^{-k}}\bigr)^i \delta_i = 0 \qquad (0 \le k < 64).$$
   Because $\{\text{GEN}^{2^{-k}}\}_{k=0}^{63}$ are $64$ distinct elements of $K \subset E$, this $64 \times 64$ Vandermonde matrix over $K$ (and hence over $E$) is invertible. Thus $\delta = 0$, contradiction. Hence some $p_0 \in \{0, \dots, 7\}$ has $(S_{8p_0}, \dots, S_{8p_0+7}) \neq 0$.
2. **Conditional bound:** Fix $\delta \neq 0$ and draw $g \leftarrow E^8$ uniformly. Since $x \mapsto x^{2^{8p_0}}$ is a bijection on $E$ and some $S_{8p_0+b^*} \neq 0$, conditioning on $\{g_b : b \neq b^*\}$ makes $L_{p_0}(g)$ an affine bijection of $g_{b^*}$ onto $E$, so $\Pr_g[L_{p_0}(g) = 0] = 1/|E|$. Hence $\Pr_g[\forall p,\, L_p(g) = 0] \le 1/|E|$. Whenever $\exists p,\, L_p(g) \neq 0$, drawing $f \leftarrow E^8$ uniformly gives $\Pr_f[\sum_p f_p L_p(g) = 0 \mid g] = 1/|E|$. Combining both cases:
   $$\Pr_{f, g}[\Delta_T(f, g) = 0] \le \frac{1}{|E|} + \left(1 - \frac{1}{|E|}\right)\frac{1}{|E|} = \frac{2}{|E|} - \frac{1}{|E|^2}.$$
3. **Tightness:** At $\delta = (1, 0, \dots, 0)$, $S_k = 1$ for all $k$, so $L_p(g) = (\sum_{b=0}^7 g_b)^{2^{8p}}$ vanishes for all $p$ simultaneously iff $\sum_b g_b = 0$ (probability $1/|E|$), attaining $2/|E| - 1/|E|^2$ with equality. QED.

## 3. Source-Derived Stacked-Claim Count (`M = 137`)

From `crates/verifier/src/{layout.rs,bus.rs,keccak.rs,lib.rs}` (and `formal/Statement/Verifier/Lib.lean`) at `d3228718`:
- **`bus.claims` (`bus.rs:176-184`):** pushes **`4`** `ColumnClaim`s (`MEMORY_0`, `MEMORY_1`, `MEMORY_FINAL_COUNTERS`, `BYTECODE_FINAL_COUNTERS`), all placed (`NUM_GLOBAL_COLUMNS = 5`).
- **`evaluations` (`lib.rs:312-319`, `layout.rs:348-383,429-435`):** `TABLE_WIDTHS = [13, 13, 7, 14, 14, 92]` (`153` total columns across `OP_XOR`, `OP_MUL`, `OP_SET`, `OP_DEREF`, `OP_JUMP`, `OP_KECCAK`). Since `KECCAK` has `KECCAK_HEAD` (`15`), `in` (`25`), `out` (`25`), `cnt` (`26`), `cnt_bc` (`1`) and the `25` `KECCAK_OUT` lanes have `placement = None` (dropped by `filter_map(on_stack)`), placed table claims total `153 - 25 = 128` (`25` in `QKECCAK` slots `0..24`, `14` spare in `QKECCAK` slots `50..63`, and `28` stacked `KECCAK` columns plus `61` from the first five tables).
- **`public_input` (`lib.rs:329-336`):** pushes **`2`** more placed `ColumnClaim`s (`MEMORY_0`, `MEMORY_1` at `public_point`).
- **`openings.outputs` (`lib.rs:348-355`, `keccak.rs:248`):** `ROUNDS / KECCAK_DEPTH = 24 / 12 = 2 > 1`, so `Some(...)` contributes **`1`** claim on `QKECCAK`.
- **`ringswitch` (`lib.rs:360-363`) and `ood` (`lib.rs:365`):** **`1 + 1 = 2`** claims.

Hence `stack_claims.len()` in `verify_execution` is **`M = 1 + 4 + 128 + 2 + 1 + 1 = 137 <= MAX_STACKED_CLAIMS = 512`** (`lib.rs:144`). Combining `ring_switch` (`<= 2/|E|`) with `leanvm-stacked-batch-sound.json` (`<= (M - 1)/|E|`) gives `(M + 1)/|E| = 138 / 2^128` (`verify_keccak_batch` at `lib.rs:240-245` has `M = 3` for `depth < 24` -> `4 / 2^128`, `M = 2` for `depth = 24` -> `3 / 2^128`) under idealized independent uniform challenges.

## 4. Limitations

Non-formal mathematical analysis with Python verification (`not-formal`, no Lean artifact). Soundness is strictly **conditional** on a fixed nonzero slice error $\delta$ and idealized independent uniform verifier challenges $f, g, \alpha$; it does **not** formalize Fiat-Shamir transcript binding, `grindProofOfWork`, nonce trials, or adaptive provers, and makes no RBR or security-margin claim beyond `(M + 1)/2^128`.

## 5. Reproduce

Python 3.10+ stdlib only (<1s): checks Rabin irreducibility of `x^64 + x^4 + x^3 + x + 1`, full rank `64` of the `64 x 64` Vandermonde matrix over `GF(2^64)`, exact `ring_target` identities in `E = GF(2^128)`, exhaustive `65,536`-tuple verification of `2/|E| - 1/|E|^2` (both tight and slack witnesses) on a `GF(2^4)` tower, and programmatic derivation of `M = 137`.

```python
import hashlib, json
from itertools import product

MASK64 = (1 << 64) - 1
def k_mul(a, b):
    p = 0
    for i in range(64):
        if (a >> i) & 1: p ^= b << i
    for bit in range(127, 63, -1):
        if (p >> bit) & 1: p ^= ((1 << 64) | 0x1B) << (bit - 64)
    return p & MASK64

def k_inv(a):
    r, e = 1, (1 << 64) - 2
    while e:
        if e & 1: r = k_mul(r, a)
        a = k_mul(a, a); e >>= 1
    return r

def e_mul(a, b):
    p0, p1, p2 = k_mul(a[0], b[0]), k_mul(a[0], b[1]) ^ k_mul(a[1], b[0]), k_mul(a[1], b[1])
    return (p0 ^ p2, p1 ^ k_mul(2, p2))

e_add = lambda a, b: (a[0] ^ b[0], a[1] ^ b[1])
def frob8(v, p):
    for _ in range(8 * p): v = e_mul(v, v)
    return v

def ring_target(s, f, g):
    imgs = []
    for v in s:
        acc, p = (0, 0), v
        for gb in g: acc = e_add(acc, e_mul(gb, p)); p = e_mul(p, p)
        imgs.append(acc)
    tgt, z = (0, 0), (2, 0)
    for p in range(7, -1, -1):
        z = frob8(z, 1)
        val = (0, 0)
        for c in reversed(imgs): val = e_add(e_mul(val, z), c)
        tgt = e_add(tgt, e_mul(f[p], frob8(val, p)))
    return tgt

def gf2_gcd(u, v):
    while v:
        while u and u.bit_length() >= v.bit_length(): u ^= v << (u.bit_length() - v.bit_length())
        u, v = v, u
    return u

def pow2_x(d):
    c = 2
    for _ in range(d): c = k_mul(c, c)
    return c

assert pow2_x(64) == 2 and all(gf2_gcd((1 << 64) | 0x1B, pow2_x(d) ^ 2) == 1 for d in (1, 2, 4, 8, 16, 32))
roots = [2]
for _ in range(63): roots.append(k_mul(roots[-1], roots[-1]))
inv_roots = [roots[(64 - k) % 64] for k in range(64)]
assert len(set(inv_roots)) == 64
mat = [[k_mul(pow_i := (1 if i == 0 else k_mul(mat_r, r)), 1) if False else 0 for i in range(64)] for r in inv_roots]
mat = []
for r in inv_roots:
    row = [1]
    for _ in range(63): row.append(k_mul(row[-1], r))
    mat.append(row)
for col in range(64):
    piv = next(r for r in range(col, 64) if mat[r][col] != 0)
    mat[col], mat[piv] = mat[piv], mat[col]
    iv = k_inv(mat[col][col]); mat[col] = [k_mul(v, iv) for v in mat[col]]
    for r in range(64):
        if r != col and mat[r][col] != 0:
            fc = mat[r][col]; mat[r] = [mat[r][c] ^ k_mul(fc, mat[col][c]) for c in range(64)]

# Exhaustive GF(2^4) small-tower check (|E|=16, 2/|E|-1/|E|^2 = 31/256 = 7936/65536)
def tk(a, b):
    p = 0
    for i in range(2):
        if (a >> i) & 1: p ^= b << i
    for bit in (3, 2):
        if (p >> bit) & 1: p ^= 0b111 << (bit - 2)
    return p & 3
def te(a, b):
    p0, p1, p2 = tk(a[0], b[0]), tk(a[0], b[1]) ^ tk(a[1], b[0]), tk(a[1], b[1])
    return (p0 ^ p2, p1 ^ tk(2, p2))
elems = [(a, b) for a in range(4) for b in range(4)]
hit_tight = sum(1 for f0, f1, g0, g1 in product(elems, repeat=4)
    if (l0 := (g0[0]^g1[0], g0[1]^g1[1])) is not None
    and (l1 := te(te(l0, l0), te(l0, l0))) is not None
    and (te(f0, l0)[0]^te(f1, l1)[0], te(f0, l0)[1]^te(f1, l1)[1]) == (0, 0))
hit_slack = sum(1 for f0, f1, g0, g1 in product(elems, repeat=4)
    if (l1 := te(te(g1, g1), te(g1, g1))) is not None
    and (te(f0, g0)[0]^te(f1, l1)[0], te(f0, g0)[1]^te(f1, l1)[1]) == (0, 0))
assert hit_tight == 7936 and hit_slack == 4336 < hit_tight

ARITH = ["pc","fp","o_a","o_b","o_c","va_0","va_1","vb_0","vb_1","cnt_a","cnt_b","cnt_c","cnt_bc"]
SET, DEREF = ["pc","fp","o","k_0","k_1","cnt","cnt_bc"], ["pc","fp","o1","o2","o3","f_pc","f_fp","ptr","v3_0","v3_1","cnt_ptr","cnt_target","cnt_local","cnt_bc"]
JUMP = ["pc","fp","o_c","o_d","o_f","v_cond","v_pc","v_fp","cnt_c","cnt_d","cnt_f","cnt_bc","w","b"]
K_HEAD = ["pc","fp","o_m0","o_m1","o_m2","o_m3","o_tail","o_b8","o_cap","o_out","odd_in","odd_out","out_two","out_all","free"]
widths = [len(ARITH), len(ARITH), len(SET), len(DEREF), len(JUMP), len(K_HEAD) + 2*25 + 2*13 + 1]
placed = sum(widths) - 25
m_exec = 1 + (4 + placed + 2 + 1) + 1
assert widths == [13, 13, 7, 14, 14, 92] and placed == 128 and m_exec == 137
s_d = [(1, 0)] + [(0, 0)] * 63
f_ex = [(i+1, i+2) for i in range(8)]
g_ex = [(i+3, i+4) for i in range(7)]
g_ex.append((eval("^".join(str(x[0]) for x in g_ex)), eval("^".join(str(x[1]) for x in g_ex))))
assert ring_target(s_d, f_ex, g_ex) == (0, 0)
out = {"rank": 64, "tight": [hit_tight, 65536], "slack": [hit_slack, 65536], "m_exec": m_exec}
print("PASS", hashlib.sha256(json.dumps(out, sort_keys=True).encode()).hexdigest())
```
