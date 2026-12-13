# EIP-8288's msghash is undefined: candidate readings, who can compute them, and a corrected restricted-domain adapter contract

**Track:** verified-ethereum, Wave 2 note direction 2 (EIP-8288 vs leanVM public-input encoding audit, README §4). **Pins.** leanVM `formal/Statement/{LeanVmGuest,LeanSphincs,HashSignatures,Keccak}.lean` at `leanEthereum/leanVM@d3228718` (track pin). EIP-8288 at `ethereum/EIPs` master: last commit touching `EIPS/eip-8288.md` is `7188434ff8a8` (2026-12-05); the file is unchanged at master HEAD `b7d5b746` (2026-12-06), verified by direct diff.

## What this note establishes

A corrected partial audit of the one gap that blocks the Target 6 adapter: EIP-8288 names `msghash` but never defines it. This note (1) proves the gap is real and still open at the current pin; (2) evaluates every live candidate reading of `msghash` for **who can compute it** — from the claim alone, or only holding the signature — and shows the choice changes what the adapter takes as input; (3) disproves, with a computed counterexample, the universal digest-inequality claim made about the adapter in PR 70; (4) states the adapter contract correctly, on a restricted domain, with raw triples, resolved dependencies, and final hashes analyzed separately. It does **not** claim a collision-complete adapter, any universal digest inequality, or any property of an unspecified `M`. The scheme-byte question is out of scope (PR 233, open, treats it formally).

## Prior art

- **PR 70 (rejected, 0 pts)** — the adapter note this corrects. Its collision-completeness and contract contained the errors listed below; this note removes every one of them and keeps only what survives: the msghash gap itself, the frame-mode renumbering, and the M-dependence witness. It is not a resubmission of PR 70: the adapter construction is demoted to a parameterized definition, the collision-completeness framing is abandoned, and the headline is the gap plus its candidate readings.
- **PR 47 (open)** — byte-level audit of `get_deps_hash` vs `claimListDigest`/`statementDigest`; the three-digest witness reproduced here as W1 (verification anchor, not novel).
- **PR 23 (open)** — field-by-field public-input encoding matrix; built on, not redone.
- **pr-46 (credited)** — `deduplicate_and_sort` invariants and zero-hash substitution; the sorting/dedup facts are cited from it in one line, not re-derived.
- **PR 233 (open)** — formal treatment of the scheme byte dropped from `get_deps_hash`; out of scope here.

## 1. The two constructions (cited, not re-derived)

**leanVM** (`LeanVmGuest.lean`). `claimBytes = publicKeyBytes pk ++ littleEndianBytes 32 msg` (L74–76); `claimListPreimage` is plain concatenation in list order (L78–80); `claimListDigest` is its Keccak-256 (L85–88). `pkBytes = Sphincs.PublicKey.toBytes = littleEndianBytes 16 seed ++ littleEndianBytes 16 root` (`LeanSphincs.lean` L149–150).

**EIP-8288** (`eip-8288.md`). A dependency is a 96-byte triple: 31 zero bytes + 1 scheme byte, then `data_hash` (32), then `verification_key_hash` (32) (L60–64). `dependencies(tx)` substitutes `compute_sig_hash(tx)` for any zero `data_hash` (L96–101), then `deduplicate_and_sort` (L102–120: sorted, adjacent dedup). `get_deps_hash(deps) = DEPS_HASH(concat([dh ‖ vk]))` (L159–163); `DEPS_HASH` is TBD (L44); defined only for `LEANSPHINCS_SCHEME` lists (L165).

## 2. The gap: msghash is undefined

EIP-8288 L63: "For `LEANSPHINCS_SCHEME`, this is the message hash (`msghash`)." That is the EIP's entire definition: no formula, no hash name, no reference. Full-text search of the pinned EIP finds `msghash` only at L63; neither EIP-8141 nor `verify_leanSPHINCS` defines it. Three facts from the pinned leanVM side:

- **(F1) Size.** leanSPHINCS's own message digest `H_msg` is 34 bytes (`digestByteCount := 34`, L315). `data_hash` is 32 bytes. `H_msg` cannot *literally* be `data_hash`. This rules out literal identity only — nothing more (see §3).
- **(F2) R is in the signature.** `H_msg(R, PK.seed, PK.root, M)` takes the per-signature randomizer `R`, and `R` is a field of the leanSPHINCS `Signature` structure (`LeanSphincs.lean` L173–175, `randomizer : Randomizer`). The verifier recomputes `H_msg` from `signature.randomizer` (`verify`, L544). The EIP's verifier receives the signature as the witness (`verify_leanSPHINCS(data_hash, verification_key_hash, witnesses[i])`, L185), and the EIP itself says the witness carries it: "the relevant parts of the full public key or verification key are included as part of the signature or proof as a witness" (L217). So any party holding the signature — signer, block builder, verifier — can compute `H_msg`. PR 70's claim that `H_msg` "needs R, the secret" is wrong: `R` is secret-*derived* but transmitted in the signature.
- **(F3) The narrow observation that survives.** A leanVM claim is `(pk, m)`; `R` appears nowhere in the claim. So `H_msg` is not determined by the claim alone. Any `msghash` reading that needs `H_msg` cannot be computed from the claim list — it needs the signature list as an extra input.

## 3. Candidate readings, by computability class

| Reading | Definition of `M(m)` | Computable from claim alone? | Computable holding the signature? | Status |
|---|---|---|---|---|
| (a) `keccak256(m)` | Keccak-256 of the 32-byte message | Yes | Yes | Viable; nowhere stated |
| (b) first 32 bytes of `H_msg` | Truncation of the 34-byte digest | No (needs `R`) | Yes (F2) | Viable; nowhere stated |
| (c) `keccak256(H_msg)` or any 32-byte hash of it | Hash of the digest | No (needs `R`) | Yes (F2) | Viable; nowhere stated |
| (d) identity, message already a hash | `M(m) = m`, where `m` is itself a hash | Yes | Yes | Viable if `m` is a hash; the EIP's own example (L515) has a zero `data_hash` standing for the transaction's signature hash, so hash-valued `data_hash` is contemplated |
| (e) identity on a raw message | `M(m) = m` for arbitrary `m` | — | — | Not viable as stated: `data_hash` is fixed 32 bytes, a raw message need not be; only (d)'s restricted form survives |

The EIP must pick one. The choice is not cosmetic: under (a)/(d) the adapter is a function of the claim list; under (b)/(c) it is a function of the claim list **plus** the signature list. Until the EIP fixes `M`, the adapter `A_{M,H}` is parameterized over these readings, and §4 (W4) shows its output depends on the choice.

## 4. Computed witnesses

Toy claims (same as PR 47's): `pk1 = 0x00..0x1f`, `msg1 = 0x42×32`; `c2`: `pk2 = 0xaa×32`, `msg2 = 0x07×32`. Python 3, pycryptodome Keccak, `hashlib` BLAKE2s:

```python
import hashlib
from Crypto.Hash import keccak
def k256(b):
    h=keccak.new(digest_bits=256); h.update(b); return h.digest()
def b2s(b): return hashlib.blake2s(b, digest_size=32).digest()
def leanvm_digest(claims): return k256(b"".join(p + m for p, m in claims))
def eip_hash(deps, f): return f(b"".join(dh + vk for _, dh, vk in deps))
```

Output (run 2026-12-07):

```
W0 keccak256(''): c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470 (= EIP empty-proof hash constant)
W1 [c1]: leanVM 6bdefa3f7d88ea852965c6c1c38e71f82920ff3aef01beb1251a61be504d6660
   EIP K256 01b1e65c5aa24f29467e83ff32ba2100b8fbed055ccb4fc3a109e0e109b8e819
   EIP B2S c83819d6e88577a012eed3bd66aee5fff9c42e88c74f312ee595afc0a0ff3ffc
   (reproduces PR 47 exactly; an instance, not a theorem)
W2 M=identity, one claim with pkBytes == msg (both 0x42*32):
   leanVM preimage pk||msg = 0x42*64; EIP preimage M(m)||pkBytes = 0x42*64
   digests EQUAL (H=Keccak-256): fd3f3792a957659dbdb1424a0a65f07eaecbe4ebf52cb15fba9e69c06b213c9e
W3 M=identity, m=0^32 -> dh=0^32; tx with compute_sig_hash=0x11*32:
   raw triples differ: (0x10, 0^32, pk1) vs (0x10, 0x11*32, pk1)
   resolved triples identical: (0x10, 0x11*32, pk1)
W4 [c1] deps_hash: M=identity 01b1e65c…b8e819; M=keccak256 d77582045132fb31da660ebb92558ed033dec28823d96b17639642c15d01d72d
```

- **W2 is a counterexample, not a curiosity.** PR 70 claimed `get_deps_hash(A(S))` never equals `claimListDigest(S)` "by field order". With `M = identity` and `pkBytes = message`, the two single-claim preimages are byte-identical, so the digests agree. Reversing fields proves nothing about digest inequality; for fixed `H`, digest equality is (up to `H`-collisions) preimage equality. Different hash functions likewise prove nothing about output inequality — coincidence is possible, only not exhibited.
- **W3 shows two facts the old contract conflated.** An injective `M` on the full 256-bit domain is a bijection, so it hits zero — here at `m = 0^32`. And the zero-substitution is a *post*-triple collapse: two distinct claims resolve to the same dependency for a fixed transaction. Injectivity must be analyzed per level (§5).

## 5. Corrected statements (replacing PR 70 §5–§6)

- **L1 — raw triples.** The map `(pk, m) ↦ (0x10, M(m), pkBytes(pk))` is injective **iff `M` is injective**. Proof: if `M(m1) = M(m2)` with `m1 ≠ m2`, the two claims collide; conversely, equal triples force equal `pk` (`pkBytes = seed‖root` is injective — the two 16-byte fields are recoverable) and `M(m1) = M(m2)`, hence `m1 = m2` when `M` is injective. Zero plays no role at this level.
- **L2 — restricted domain.** "No zero `M`-output" is unsatisfiable together with "`M` injective on the full 256-bit domain" (a bijection hits every value, W3 exhibits zero). Zero-avoidance is possible only on the restricted domain `D_M = {m : M(m) ≠ 0}` — a conditional contract, since `M` is undefined.
- **L3 — three levels, separately.** Raw triples (L1) → resolved dependencies (substitution per fixed tx, then dedup/sort; W3's collision lives here) → final hash (`get_deps_hash`, a question about `H` and the resolved list). No injectivity result transfers across levels unstated.
- **L4 — digest (in)equality.** No universal inequality theorem is claimed. W1 is an instance; W2 is the counterexample to the universal claim.
- **L5 — R.** Corrected per F2: `R` is available to signature holders; the claim-only limitation is the narrow observation of F3.
- **L6 — 34 vs 32.** Rules out literal identity with `H_msg` only; readings (b), (c), (d) remain live.
- **Sorting/dedup.** Cited to pr-46; not re-derived. (Same invariances as PR 47.)

## 6. The corrected restricted-domain contract

`A_{M,H}` is usable only under these preconditions: **(1)** `M` fixed and published, with its computability class stated — claim-only readings (a)/(d) take the claim list; signature-derived readings (b)/(c) take the claim list plus the signature list. **(2)** `H` fixed. **(3)** Domain restricted to `D_M`, or zero routed explicitly through the tx-hash path with W3's per-tx collision acknowledged. **(4)** Multiplicity/order the application needs recorded outside the digest (pr-46). **(5)** Frame mode read from current constants: `DEP_VERIFY_FRAME_MODE = 5` at the current pin; `4` at PR 47's pin — do not hardcode `4`. **(6)** leanSPHINCS claims only; `statementDigest` is out of reach by construction (IV, DA digest, deferred words have no EIP counterpart).

Open: fixing `M` (§3) and `DEPS_HASH` (TBD); a statement-level binding; the leanXMSS channel.

## Limitations

- Audit note, not a proof: no Lean theorem is claimed. §5 is a written argument over the pinned definitions, not a machine-checked theorem.
- `M` (msghash) is unresolved — the note's central open item; the adapter stays parameterized.
- `DEPS_HASH` is TBD; §4 evaluates both the current-tooling instantiation (BLAKE2s) and Keccak-256.
- The leanVM side is the pinned Lean formalization; the Python guest was not re-audited.
- Line citations hold only at the stated pins; EIP-8288 is a moving Draft (the mode renumbering proves it).
