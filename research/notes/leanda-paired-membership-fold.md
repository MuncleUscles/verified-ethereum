# Paired contractions for EIP-8479 LeanDA membership residuals

## Result

For draft EIP-8479's full-size profile, a fold returns the two exact LeanDA membership residuals without materializing the two weight vectors. After shared setup it uses **32,764 extension products and 24,547 base-scalar products per blob**, equivalent to **147,386 general base-field products** in the stated model.

## Pinned model and relation

The [pinned EIP-8479 draft, lines 180 and 218–253](https://github.com/ethereum/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L180) uses `K = GF(2)[t]/(t^64+t^4+t^3+t+1)` and `F = K[Y]/(Y²+tY+1)`. The domain has `N=16384` symbols at `x_i=K(i)` in byte order, with `k=8192` and `d=log2(k)=13`. Define `s_0(X)=X`, `c_j=s_j(t^j)`, `s_(j+1)=s_j(s_j+c_j)`, and `h_j(X)=s_j(X)/c_j`.

For a challenge `q` let `Q_j=q^(2^j)`. The residual is `sum_i v_i * product_(0<=j<d)(1+Q_j h_j(x_i))`. Preserve the guest's two **independent** zero tests per blob, with challenges derived by the host from the signed commitment list. [Pinned guest checks](https://github.com/ethereum/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L256)

## Derivation

In characteristic two `s_(j+1)=s_j²+c_j s_j` is additive if `s_j` is additive. Inductively `s_j` vanishes on the span of the lowest `j` basis bits. The polynomial has degree `2^j`, so this span is its entire kernel and `c_j` is nonzero. The normalized `h_j` is constant on an aligned block of `2^j` indices and satisfies `h_j(x+t^j)=h_j(x)+1`.

At level `j`, each entry is the sum of symbols within its aligned `2^j` block already weighted by the factors with index below `j`. Pair consecutive entries `u,v`. Their common base index is `i=(2m)2^j`, for pair index `m`. The next factor on the left child is `1+Q_j a` where `a=h_j(x_i)`. The right child has factor `1+Q_j(a+1)`. Accordingly the new weighted entry for the union block is exactly

```
u*(1+Q_j*a) + v*(1+Q_j*(a+1)) = (u+v) + Q_j*(a*(u+v)+v).
```

The identity holds even for zero factors or challenges. Induction establishes the invariant through `j=d-1`. Adding the last two entries gives the residual. At level zero both challenges share raw `u,v` and can share `a*(u+v)+v`. Higher levels keep separate states. By the kernel characterization `a=0` only for pair zero at each level. The fold uses no challenge-dependent division.

## Auditable cost comparison

There are `8192+4096+...+2=16382` pairs per challenge. Skipping `a=0` leaves `8192-1` shared scalar products at level zero and `(4096+...+2)-12=8178` per challenge above it. Total: `2*16382=32764` extension products plus `8191+2*8178=24547` base-scalar products.

Count general `K` multiplications only, excluding challenge powers, fixed normalization, factor generation, addition, memory, and hashing. Karatsuba uses three `K` products per `F` product plus one fixed `t` map (shift/XOR). Base-scalar scaling uses two. For `B` blobs sharing the challenge pair, [PR #260](https://github.com/MuncleUscles/verified-ethereum/pull/260)'s `32760` prefix products per challenge plus `16384` products per dot product give `196560+98304 B`. The fold costs `147386 B`. In this model the fold wins through `B=4`, and table reuse wins from `B=5`. At one blob the totals are 147,386 and 294,864. These are schedule counts, with no runtime, gas, or optimality claim.

## Scope and prior work

[PR #260](https://github.com/MuncleUscles/verified-ethereum/pull/260) constructs weights top-down. This schedule contracts payloads bottom-up, replacing the two extension products in a pair with one through the normalized coefficient difference. [PR #32](https://github.com/MuncleUscles/verified-ethereum/pull/32) analyzes shared accepting roots. [PR #243](https://github.com/MuncleUscles/verified-ethereum/pull/243) evaluates a polynomial opening from authenticated cells. The new result is an application of established algebra to the exact pair of guest residuals and its cost crossover.

The theorem concerns decoded field symbols and the pinned residuals. The induction covers arbitrary inputs, including invalid codewords. The replay compares the fold with literal weight enumeration, using independently reduced polynomial products. Hashing, transport, binding, and implementation adoption are outside the result.

## Self-contained replay

Save the block as replay.cpp. Run `c++ -O2 -std=c++17 replay.cpp -o replay && ./replay` with Clang or GCC. It checks 24 exact residuals on the full profile and meters both cost classes.

```cpp
#include <array>
#include <cstdint>
#include <iostream>
#include <stdexcept>
#include <vector>

using U = std::uint64_t;
using Wide = __uint128_t;
struct F {
    U lo, hi;
    bool operator==(const F& other) const { return lo == other.lo && hi == other.hi; }
};
using Pair = std::array<F, 2>;
constexpr F zero{0, 0}, one{1, 0};
constexpr unsigned depth = 13, n = 1u << (depth + 1);

void check(bool condition) {
    if (!condition) throw std::runtime_error("replay mismatch");
}

U xtime(U x) { return (x << 1) ^ ((x >> 63) ? 0x1b : 0); }
U base_mul(U x, U y) {
    U acc = 0;
    for (; y; y >>= 1, x = xtime(x)) if (y & 1) acc ^= x;
    return acc;
}

U base_ref(U x, U y) {
    Wide product = 0;
    for (unsigned i = 0; i < 64; ++i) if ((y >> i) & 1) product ^= Wide{x} << i;
    constexpr Wide modulus = (Wide{1} << 64) | 0x1b;
    for (int i = 126; i >= 64; --i) if ((product >> i) & 1) product ^= modulus << (i - 64);
    return static_cast<U>(product);
}

F add(F a, F b) { return {a.lo ^ b.lo, a.hi ^ b.hi}; }
F times(F a, F b) {
    U ac = base_mul(a.lo, b.lo), bd = base_mul(a.hi, b.hi);
    U both = base_mul(a.lo ^ a.hi, b.lo ^ b.hi);
    return {ac ^ bd, both ^ ac ^ bd ^ xtime(bd)};
}
F times_ref(F a, F b) {
    U bd = base_ref(a.hi, b.hi);
    return {base_ref(a.lo, b.lo) ^ bd,
            base_ref(a.lo, b.hi) ^ base_ref(a.hi, b.lo) ^ base_ref(bd, 2)};
}

U inverse(U a) {
    check(a != 0);
    U acc = 1;
    for (U e = UINT64_MAX - 1; e; e >>= 1, a = base_mul(a, a))
        if (e & 1) acc = base_mul(acc, a);
    return acc;
}

struct Domain {
    std::array<U, depth> c{}, inv{};
    std::array<std::vector<U>, depth> left_coefficient;
    Domain() {
        for (unsigned j = 0; j < depth; ++j) {
            U x = U{1} << j, independent = x;
            for (unsigned i = 0; i < j; ++i) {
                x = base_mul(x, x ^ c[i]);
                independent = base_ref(independent, independent ^ c[i]);
            }
            check(x == independent);
            c[j] = x;
            inv[j] = inverse(x);
            check(base_ref(x, inv[j]) == 1);
            for (unsigned start = 0; start < n; start += 1u << (j + 1)) {
                U a = start;
                for (unsigned i = 0; i < j; ++i) a = base_mul(a, a ^ c[i]);
                a = base_mul(a, inv[j]);
                check((a == 0) == (start == 0));
                left_coefficient[j].push_back(a);
            }
        }
    }
};

F reference(const Domain& dom, const std::vector<F>& blob, F q) {
    std::array<F, depth> powers{};
    powers[0] = q;
    for (unsigned j = 1; j < depth; ++j) powers[j] = times_ref(powers[j-1], powers[j-1]);
    F residual = zero;
    for (unsigned i = 0; i < n; ++i) {
        U value = i;
        F weight = one;
        for (unsigned j = 0; j < depth; ++j) {
            const F normalized{base_ref(value, dom.inv[j]), 0};
            weight = times_ref(weight, add(one, times_ref(powers[j], normalized)));
            value = base_ref(value, value ^ dom.c[j]);
        }
        residual = add(residual, times_ref(blob[i], weight));
    }
    return residual;
}

struct Meter {
    unsigned full = 0, scalar = 0;
    F contract(F sum, F right, U a) {
        if (a == 0) return right;
        ++scalar;
        return add(right, {base_mul(a, sum.lo), base_mul(a, sum.hi)});
    }
    F apply(F sum, F contraction, F power) {
        ++full;
        return add(sum, times(power, contraction));
    }
};

Pair fold(const Domain& dom, const std::vector<F>& blob, Pair power, Meter& meter) {
    std::vector<Pair> state(n/2);
    for (unsigned i = 0; i < n/2; ++i) {
        F right = blob[2*i+1], sum = add(blob[2*i], right);
        F contracted = meter.contract(sum, right, dom.left_coefficient[0][i]);
        for (unsigned h = 0; h < 2; ++h) state[i][h] = meter.apply(sum, contracted, power[h]);
    }
    unsigned size = n/2;
    for (unsigned j = 1; j < depth; ++j) {
        for (auto& q : power) q = times(q, q);
        size /= 2;
        for (unsigned i = 0; i < size; ++i) {
            Pair left = state[2*i], right = state[2*i+1];
            for (unsigned h = 0; h < 2; ++h) {
                F sum = add(left[h], right[h]);
                F contracted = meter.contract(sum, right[h], dom.left_coefficient[j][i]);
                state[i][h] = meter.apply(sum, contracted, power[h]);
            }
        }
    }
    check(size == 2);
    return {add(state[0][0], state[1][0]), add(state[0][1], state[1][1])};
}

U next(U& seed) {
    seed += 0x9e3779b97f4a7c15ULL;
    U x = seed;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

int main() {
    Domain dom;
    U seed = 8479;
    unsigned cases = 0, nonzero = 0;
    for (unsigned sample = 0; sample < 4; ++sample) {
        std::vector<F> blob(n);
        for (unsigned i = 0; i < n; ++i) {
            if (sample == 0) blob[i] = add({42, 18}, times_ref({3, 71}, {i, 0}));
            else if (sample == 1) blob[i] = i == 8191 ? F{1, 1} : zero;
            else blob[i] = {next(seed), next(seed)};
        }
        const std::array<Pair, 3> challenges{{
            Pair{{zero, one}},
            Pair{{F{next(seed), next(seed)}, F{next(seed), next(seed)}}},
            Pair{{F{0, 1}, F{9, 0}}},
        }};
        for (const auto& q : challenges) {
            Meter meter;
            const Pair result = fold(dom, blob, q, meter);
            const Pair expected{reference(dom, blob, q[0]), reference(dom, blob, q[1])};
            check(result == expected);
            if (sample == 0) check(result == (Pair{zero, zero}));
            for (F element : result) if (!(element == zero)) ++nonzero;
            check(meter.full == 32764 && meter.scalar == 24547);
            ++cases;
        }
    }
    check(nonzero != 0);
    check(3*32764 + 2*24547 == 147386);
    for (unsigned blobs = 1; blobs <= 6; ++blobs)
        check((147386*blobs < 196560 + 98304*blobs) == (blobs <= 4));
    std::cout << "PASS: " << cases << " full-size blob/challenge-pair replays, "
              << 2*cases << " residuals, " << nonzero << " nonzero\n"
              << "Per pair: 32764 extension, 24547 base-scalar, 147386 equivalent general base products\n"
              << "Counted-cost crossover: B=4 favors folds; B=5 favors reused tables\n";
}
```
