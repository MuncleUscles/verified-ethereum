# Exact Multi-Phase WHIR Unpruning, Carried-Sibling, and Work-to-Byte Bounds in leanVM and EIP-8479

## Summary

PR #60 derived the syntactic Keccak-$f[1600]$ budget for a single `leanVM` wire phase of height $h$, width $w$, $d$ distinct queried leaves, and $S$ carried siblings:
$P(d, w, S) = S + d \cdot c_w - 1$ with $c_w = 2 + \lfloor 8w/136 \rfloor$, and $B(q, d, w, r, S) = 16 + 4q + 8rd + 32S$.
On unconstrained syntax ($S = 6{,}144$, $r = 0$, $q = d$), PR #60 gave a single-phase maximum of $7{,}423$ calls ($59{,}384$ for $8$ syntactic phases) and $P/B = 1{,}279/1{,}040$ at $(h,q,d,r,S) = (8,256,256,0,0)$.

Evaluating PR #60 across all $60$ production WHIR schedules in `leanVM@d3228718` (`crates/verifier/src/whir.rs`, $\log n \in [16,30]$, $\text{rate} \in \{1..4\}$) alongside PR #39's sharp `EIP-8479` multiproof frontier proves four exact bounds:

1. **Multi-phase WHIR unpruning ceiling (`P_max = 7,775`)**: Across all $60$ schedules ($3 \le L \le 6$, $9 \le h_i \le 28$, $w_0 = 64$, $w_{i \ge 1} = 32$), the single-phase maximum is **$4{,}833$** ($-34.9\%$ vs PR #60's $7{,}423$), while the $L$-phase global maximum is **$P_{\max} = 7{,}775$** ($S_{\max} = 6{,}262$ carried siblings = $200{,}384$ B) at $(\log n=30, \text{rate}=1, L=6, q=361)$, where $P \in [1{,}626, 7{,}775]$ ($4.78\times$ spread). Combined with PR #34's verifier Merkle cost $M = 9{,}848$, total Merkle hashing is **$P + M = 17{,}623$** ($-86.9\%$ below PR #60's $8$-phase $59{,}384$).
2. **Sharp `[S_min, S_max]` interval and contiguity**: For any $h \ge 1$ and $1 \le d \le 2^h$, $S_{\min}(h,d) = \operatorname{popcount}(2^h - d)$ (consecutive prefix) and $S_{\max}(h,d) = 2 - d + \sum_{j=1}^{h-1} \min(d, 2^j)$ ($h$-bit-reversed prefix). Exhaustive tree DP for $1 \le h \le 7$ proves zero interior gaps (`S` attains every integer in `[S_min, S_max]`).
3. **`P/B` slope reversal and `d < q` optima**: $\partial(P/B)/\partial S = (48 + 4q + (8r - 32c_w)d) / B^2$. At $d = q$, the sign flips unconditionally positive once $r \ge 20$ ($w = 64$) or $r \ge 12$ ($w = 32$). Across all $60$ WHIR schedules (`1 <= d <= q_i`), $S = 0$ is impossible ($q_i \le 230 < 512 \le 2^{h_i}$) and duplicate queries (`d < q_i`) strictly win in all three row regimes: **$1{,}123/1{,}064$** ($r=0$, $d=224<230$, $S=4$), **$1{,}123/2{,}856$** ($r=1$, $d=224<230$, $S=4$), and **$415/16{,}016$** ($r=w$, $d=16<32$, $S=368$).
4. **EIP-8479 LeanDA unpruning (`h=7, w=256`)**: Applying PR #60 ($c_{256}=17$) to PR #39 gives $P = S + 17k - 1$: at $k = 63$, $P \in [1{,}072, 1{,}134]$ vs $1{,}449$ for separate paths ($-315..-377$ calls); at $k = 64$, $P \in [1{,}088, 1{,}151]$ ($-47.1\%..-50.0\%$ vs $2{,}175$ dense full-tree unpruning).

## `leanVM@d3228718` WHIR Schedules and Empirical Check

In `whir.rs` (`derive_config` / `verify_whir`), `INITIAL_FOLDING_FACTOR = 6` (`w_0 = 64`, `c_64 = 5`), `SUBSEQUENT_FOLDING_FACTOR = 4` (`w_i = 32`, `c_32 = 3`), `RESIDUAL_MAX_LOG = 5`, `RS_DOMAIN_INITIAL_REDUCTION_FACTOR = 3`, and `RS_DOMAIN_SUBSEQUENT_REDUCTION_FACTOR = 1`. At each level $i$, with remaining degree $\mu_i$ and `level_rate` $r_i$, tree height is $h_i = \mu_i + r_i$. Reconstructing all schedules checks $12/12$ exact matches with PR #34's $M = \sum q_i(1 + \lfloor 8w_i/136 \rfloor + h_i)$ in `leanvm-rust-permutation-measurement.md`:
- `kec 8` ($\log n = 16$): $M = 4{,}632, 2{,}823, 2{,}194, 1{,}881$ (rates $1..4$)
- `fib 1000` ($\log n = 17$): $M = 4{,}810, 2{,}947, 2{,}294, 1{,}932$
- `fib 1000000` ($\log n = 25$): $M = 7{,}806, 5{,}024, 4{,}018, 3{,}493$

## Multi-Phase Unpruning Bounds (`[P_min, P_max]`)

Since PR #39's $H(M) = 2 - d + \sum_{j=1}^{h-1} \operatorname{occ}_j(M)$ equals carried siblings $S(h,M) = \sum_{j=1}^h (2\operatorname{occ}_j - \operatorname{occ}_{j-1})$ (using $\operatorname{occ}_0 = d$, $\operatorname{occ}_h = 1$), minimizing $\operatorname{occ}_j \ge \lceil d/2^j \rceil$ gives $S_{\min}(h,d) = \operatorname{popcount}(2^h - d)$ and maximizing $\operatorname{occ}_j \le \min(d, 2^{h-j})$ gives $S_{\max}(h,d) = 2 - d + \sum_{j=1}^{h-1} \min(d, 2^j)$. Representative boundary rows at $d_i = q_i$:

| $(\log n, \text{rate})$ | $L$ | $\sum q_i$ | $S_{\min}$ | $S_{\max}$ | $P_{\min}$ | $P_{\max}$ | $M$ | $P_{\max}+M$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| $(16, 1)$ | $3$ | $332$ | $17$ | $1{,}108$ | $1{,}470$ | $2{,}561$ | $4{,}632$ | $7{,}193$ |
| $(16, 4)$ | $3$ | $116$ | $30$ | $912$ | $487$ | $1{,}369$ | $1{,}881$ | $3{,}250$ |
| $(20, 1)$ | $4$ | $334$ | $41$ | $2{,}475$ | $1{,}477$ | $3{,}911$ | $5{,}914$ | $9{,}825$ |
| $(23, 1)$ | $4$ | $328$ | $49$ | $3{,}423$ | $1{,}465$ | $4{,}839$ | $6{,}808$ | $11{,}647$ |
| $(24, 1)$ | $5$ | $348$ | $65$ | $3{,}963$ | $1{,}540$ | $5{,}438$ | $7{,}476$ | $12{,}914$ |
| $(27, 1)$ | $5$ | $346$ | $81$ | $4{,}983$ | $1{,}550$ | $6{,}452$ | $8{,}480$ | $14{,}932$ |
| $(28, 1)$ | $6$ | $362$ | $100$ | $5{,}553$ | $1{,}616$ | $7{,}069$ | $9{,}146$ | $16{,}215$ |
| $(30, 1)$ | $6$ | $361$ | $113$ | $6{,}262$ | $1{,}626$ | **$7{,}775$** | **$9{,}848$** | **$17{,}623$** |
| $(30, 4)$ | $6$ | $158$ | $132$ | $3{,}377$ | $710$ | $3{,}955$ | $4{,}584$ | $8{,}539$ |

Peak $(30, 1)$ has $(h_i, w_i, q_i) = [(25,64,218), (24,32,55), (23,32,32), (22,32,23), (21,32,18), (20,32,15)]$, where level $0$ hits the single-phase peak $3{,}744 + 5\cdot 218 - 1 = 4{,}833$ ($-34.9\%$ vs $7{,}423$).

## Exact `P/B` Reversal and EIP-8479 Bridge

From $\partial(P/B)/\partial S = (48 + 4q + (8r - 32c_w)d)/B^2$, $P/B$ peaks at $S_{\min}$ when the numerator is negative and flips strictly positive to peak at $S_{\max}$ for all $d = q \ge 1$ when $r \ge 20$ ($w = 64$) or $r \ge 12$ ($w = 32$). Over all $60$ schedules (`1 <= d <= q_i`, `S in [S_min, S_max]`):
- $r = 0$: **$1{,}123/1{,}064$** ($1.055451$) at $(16,1,\text{lvl }0: h=11,w=64,q=230)$, $d=224 < q$, $S_{\min}=4$ (vs $d=q$: $1{,}155/1{,}128$).
- $r = 1$: **$1{,}123/2{,}856$** ($0.393207$) at $(16,1,\text{lvl }0)$, $d=224 < q$, $S_{\min}=4$ (vs $d=q$: $1{,}155/2{,}968$).
- $r = w$: **$415/16{,}016$** ($0.025912$) at $(30,4,\text{lvl }1: h=27,w=32,q=32)$, $d=16 < q$, $S_{\max}=368$ (vs $d=q$: $799/30{,}864$).

For `EIP-8479@6884a13b` ($h=7$, $w=256$, $c_{256}=17$), shared unpruning costs $P = S + 17k - 1$ vs $23k$ separate openings ($2{,}175$ for dense $k=128$):

| $k$ | $[S_{\min}, S_{\max}]$ | Shared $[P_{\min}, P_{\max}]$ | Separate ($23k$) |
| ---: | --- | --- | ---: |
| $1$ | $[7, 7]$ | $[23, 23]$ | $23$ |
| $8$ | $[4, 32]$ | $[139, 167]$ | $184$ |
| $16$ | $[3, 48]$ | $[274, 319]$ | $368$ |
| $32$ | $[2, 64]$ | $[545, 607]$ | $736$ |
| $57$ | $[4, 64]$ | $[972, 1{,}032]$ | $1{,}311$ |
| $58$ | $[3, 64]$ | $[988, 1{,}049]$ | $1{,}334$ |
| $63$ | $[2, 64]$ | $[1{,}072, 1{,}134]$ | $1{,}449$ |
| $64$ | $[1, 64]$ | $[1{,}088, 1{,}151]$ | $1{,}472$ (dense $2{,}175$) |
| $128$ | $[0, 0]$ | $[2{,}175, 2{,}175]$ | $2{,}944$ |

**Limitations**: Combinatorial bounds over `leanVM@d3228718` and `EIP-8479@6884a13b` under PR #60 and PR #34 Keccak-$f$ models; DP contiguity is exhaustive for $h \le 7$; duplicate `d < q` optima measure decoder syntax, not honest prover traces; no Lean kernel proof or Rust timing benchmark is claimed.

## Appendix A: Independent Python 3 Verifier

```python
from fractions import Fraction

# Exact WHIR_QUERIES from leanVM@d3228718 crates/verifier/src/whir.rs (rates 1..4, log_n 16..30)
WHIR_QUERIES = {
    1: [[230,60,42],[225,58,38],[222,57,35],[220,56,34],[219,55,33,27],[218,55,32,25],[218,55,32,24],[218,55,32,23],[218,55,32,23,20],[218,55,32,23,19],[218,55,32,23,18],[218,55,32,23,18],[218,55,32,23,18,16],[218,55,32,23,18,15],[218,55,32,23,18,15]],
    2: [[112,47,35],[111,46,32],[110,45,31],[110,45,29],[109,44,29,24],[109,44,28,23],[109,44,28,22],[109,44,28,21],[109,44,28,21,18],[109,44,28,21,17],[109,44,28,21,17],[109,44,28,21,17],[109,44,28,21,17,15],[109,44,28,21,17,15],[109,44,28,21,17,15]],
    3: [[74,39,30],[74,38,28],[73,37,27],[73,37,26],[73,37,25,22],[73,37,25,20],[73,37,25,20],[73,37,25,19],[73,37,25,19,17],[73,37,25,19,16],[73,37,25,19,16],[73,37,25,19,16],[73,37,25,19,16,15],[73,37,25,19,16,14],[73,37,25,19,16,15]],
    4: [[56,33,27],[55,32,25],[55,32,24],[55,32,23],[55,32,23,20],[55,32,23,19],[55,32,23,18],[55,32,23,18],[55,32,23,18,16],[55,32,23,18,15],[55,32,23,18,15],[55,32,23,18,15],[55,32,23,18,15,14],[55,32,23,18,16,14],[55,32,23,18,16,14]],
}

def derive_phases(log_n, rate):
    qs = WHIR_QUERIES[rate][log_n - 16]
    folds, rates, rem = [6], [rate], log_n - 6
    while rem > 5:
        red = 3 if len(folds) == 1 else 1
        rates.append(rates[-1] + folds[-1] - red)
        f = min(4, rem)
        rem -= f
        folds.append(f)
    assert len(qs) == len(folds)
    phases, acc = [], 0
    for lv, (f, lv_rate, q) in enumerate(zip(folds, rates, qs)):
        acc += f
        mu = log_n - acc
        w = (1 << f) if lv == 0 else 2 * (1 << f)
        phases.append((mu + lv_rate, w, q))
    return phases

def smin(h, d): return ((1 << h) - d).bit_count()
def smax(h, d): return 2 - d + sum(min(d, 1 << j) for j in range(1, h))
def cw(w): return 2 + (8 * w) // 136

for ln, vals in {16:[4632,2823,2194,1881], 17:[4810,2947,2294,1932], 25:[7806,5024,4018,3493]}.items():
    for rt, exp in enumerate(vals, 1):
        assert sum(q*(1+(8*w)//136+h) for h,w,q in derive_phases(ln, rt)) == exp

rows = {}
for ln in range(16, 31):
    for rt in range(1, 5):
        ph = derive_phases(ln, rt)
        m = sum(q*(1+(8*w)//136+h) for h,w,q in ph)
        pm = sum(smax(h,q)+cw(w)*q-1 for h,w,q in ph)
        rows[(ln, rt)] = (len(ph), sum(q for _,_,q in ph), sum(smin(h,q) for h,_,q in ph), sum(smax(h,q) for h,_,q in ph), sum(smin(h,q)+cw(w)*q-1 for h,w,q in ph), pm, m, pm+m)

for k, exp in [((16,1),(3,332,17,1108,1470,2561,4632,7193)),((16,4),(3,116,30,912,487,1369,1881,3250)),((20,1),(4,334,41,2475,1477,3911,5914,9825)),((23,1),(4,328,49,3423,1465,4839,6808,11647)),((24,1),(5,348,65,3963,1540,5438,7476,12914)),((27,1),(5,346,81,4983,1550,6452,8480,14932)),((28,1),(6,362,100,5553,1616,7069,9146,16215)),((30,1),(6,361,113,6262,1626,7775,9848,17623)),((30,4),(6,158,132,3377,710,3955,4584,8539))]:
    assert rows[k] == exp
assert max(v[5] for v in rows.values()) == 7775
assert max(smax(h,q)+cw(w)*q-1 for ln in range(16,31) for rt in range(1,5) for h,w,q in derive_phases(ln,rt)) == 4833

dp = {0: {(0,0),(1,0)}}
for h in range(1, 8):
    cur = {(d1+d2, s1+s2+((d1>0)^(d2>0))) for d1,s1 in dp[h-1] for d2,s2 in dp[h-1]}
    dp[h] = cur
    for d in range(1, (1<<h)+1):
        assert {s for dd,s in cur if dd==d} == set(range(smin(h,d), smax(h,d)+1))

for mode, er, ek in [("0",Fraction(1123,1064),(16,1,0,224,4)),("1",Fraction(1123,2856),(16,1,0,224,4)),("w",Fraction(415,16016),(30,4,1,16,368))]:
    br, bk = Fraction(-1), None
    for ln in range(16, 31):
        for rt in range(1, 5):
            for lv, (h, w, q) in enumerate(derive_phases(ln, rt)):
                rv = w if mode == "w" else int(mode)
                for d in range(1, q+1):
                    for s in (smin(h,d), smax(h,d)):
                        v = Fraction(s+cw(w)*d-1, 16+4*q+8*rv*d+32*s)
                        if v > br: br, bk = v, (ln, rt, lv, d, s)
    assert br == er and bk == ek

for k, lo, hi in [(1,23,23),(8,139,167),(16,274,319),(32,545,607),(57,972,1032),(58,988,1049),(63,1072,1134),(64,1088,1151),(128,2175,2175)]:
    assert (smin(7,k)+cw(256)*k-1, smax(7,k)+cw(256)*k-1) == (lo, hi)

print("PASS: 12 empirical M, 60 WHIR schedules (P_max=7775, P+M=17623), DP contiguity (h<=7), 3 P/B optima, EIP-8479 table.")
```
