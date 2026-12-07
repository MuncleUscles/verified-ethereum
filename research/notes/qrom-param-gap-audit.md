# Auditing leanVM's "125-bit ROM (62-bit QROM) soundness" claim

## Question

`leanEthereum/leanVM` `README.md` (current `main`, security section) states:

> * 125-bit ROM (62-bit QROM) soundness

while `formal/LIMITATIONS.md` line 12 states:

> - Classical adversaries only, no quantum security.

These two statements appear in the same repository and describe the same codebase.
This note identifies what the QROM number can and cannot be derived from, using
only public first-party material available at the time of writing, and isolates
the concrete bottleneck at the advertised query budget.

## 1. What the repository itself pins down

- The claim appears only as a bullet in `README.md`; no definition of "soundness"
  (which game, which scheme, which adversary model), no formula, and no source
  reference accompanies it.
- `formal/LIMITATIONS.md` explicitly limits the *formal* results to classical
  adversaries. In particular `Statement/SufCma.lean`'s `forgeryGame` is a
  classical game. There is no merged Lean theorem in the repository establishing
  a QROM bound for any deployed scheme.
- `README.md`'s "work in progress" section adds that formal statements remain
  under review and that the Rust implementation has not been proved faithful to
  the specification. So even the classical half is not an end-to-end result.

Conclusion: the "62-bit QROM" bullet is not derivable from any merged artifact
in the repository. It is a design target, not an established theorem.

## 2. The only public first-party derivation

Upstream draft PR [leanEthereum/leanVM#760](https://github.com/leanEthereum/leanVM/pull/760)
("Quantum random-permutation model in Lean, toward post-quantum sponge security
(draft, not for merge)") is the only public first-party document that supplies a
concrete QROM-style number. It states that it is **a draft, not for merge**, and
proves bounds in the *quantum random-permutation model* (QRPM), not in the QROM:

- `qrpm_sponge_collision_le`: for `q` superposition calls and messages of at most
  `l` blocks, with output-map fibers bounded by `F`,
  `Pr ≤ Pr[π not good] + 6T²·rate(T,G,F) + 2(2l/|X| + 4l/|Z|)`, `T = 6q + 6l`.
- At Keccak-256 parameters (rate `2^1088`, capacity `2^512`, 256-bit output), the
  PR quotes collision `≤ 2^-777 + 2^-64 + (read terms)` for `6q + 6l ≤ 2^63`,
  and preimage `≤ 2^-777 + 2^-125 + …` for `6q + 3l ≤ 2^64`.

The `2^-64` collision term at `T ≤ 2^63` is the plausible origin of README's
"62-bit QROM": `T = 6q`, so `q ≈ 2^63/6 ≈ 2^60.6`; with the additional
`rate(T,G,F)` factors the advertised ~62 bits is the same order of magnitude.
The exact derivation is not given in the README, so this identification is a
*reconstruction*, not a quoted equality.

## 3. Which bound is the bottleneck

The scientific basis cited by PR #760 is Alagic–Carolan–Majenz–Tokat, *The
Sponge is Quantum Indifferentiable*, ePrint 2025/731. The abstract states:

> Our indifferentiability bound for the sponge is a loose `O(poly(q) 2^{-min(r,c)/4})`,
> but we also give bounds on preimage and collision resistance that are tighter.

At Keccak-256, `min(r,c)/4 = 512/4 = 128`, so the *general* indifferentiability
bound is only `O(poly(q)·2^-128)` up to unknown constants. Any compositional
security argument that needs full indifferentiability (rather than the
specialised collision/preimage statements) inherits this bound. For a query budget
`Q = 2^62`:

- `2^-128 · poly(2^62)` is not guaranteed small without the hidden constants:
  a polynomial factor of degree ≥ 2 already yields `2^-4` or larger. The paper
  explicitly calls the bound loose.
- The tighter collision bound requires `6q + 6l ≤ 2^63`, i.e. `q ≲ 2^60.6`;
  `Q = 2^62` exceeds this stated regime by roughly a factor of 5. The quoted
  `2^-64` term therefore **does not apply** at `Q = 2^62`.
- The preimage regime `6q + 3l ≤ 2^64` permits `q ≲ 2^62.4`, so the preimage
  statement remains formally applicable at `Q = 2^62`; its `2^-125` term is not
  the limiting factor.

Therefore the bottleneck at the advertised budget is **the collision bound's
query regime**, not the preimage term and not the generic indifferentiability
exponent alone. README's "62-bit QROM soundness" conflates (a) an unstated choice
of cryptographic game, (b) a draft QRPM result restricted to `q ≲ 2^60.6` for
collisions, and (c) a merged formal development that explicitly claims no quantum
security.

## 4. Limits of this note

- This is a literature and repository audit, not a proof. No new quantum bound
  is proved and no Lean code is checked here.
- The `2^-64`/`2^-125` constants are quoted from PR #760's description, which is
  itself a draft; the full derivation in `formal/quantum/` was not independently
  verified here.
- The identification of README's "62-bit" with the draft's collision regime is
  an inference from matching order of magnitude, not an authorial statement.
- `formal/LIMITATIONS.md` and `README.md` may be updated upstream; this note
  records the public text observed at the time of submission and does not claim
  a stable version pin for those two files.

## Recommendation

Either remove the "62-bit QROM" bullet or replace it with a precise citation:
the scheme, the game, the exact query regime (`6q + 6l ≤ 2^63`), and the status
(draft QRPM result, not merged formal verification). Until PR #760 is merged and
its bounds are connected to the deployed statements, the repository's honest
public claim remains "classical adversaries only, no quantum security".
