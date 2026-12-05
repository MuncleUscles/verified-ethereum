# EIP-8288 ↔ leanVM canonical adapter: construction, collision analysis, and the undefined msghash

**Track:** verified-ethereum, Wave 2 note direction 2, extended to the Target 6 canonical adapter (README §6). **Pins.** leanVM `formal/Statement/{LeanVmGuest,LeanSphincs,HashSignatures,Keccak}.lean` at `leanEthereum/leanVM@d3228718` (track pin). EIP-8288 at `ethereum/EIPs` master, latest commit on `EIPS/eip-8288.md`: `7188434ff8a8` (2026-12-05, EIP-7906 #12714).

## What this note establishes

PR 47 compared the two digest constructions and listed seven obligations a Target 6 adapter must satisfy. This note builds the adapter: a byte-exact, parameterized translation from leanVM leanSPHINCS claim lists to EIP-8288 dependency lists, with its collision-completeness determined. Two findings are new. **(1) The adapter's first step is underdetermined.** EIP-8288 calls `data_hash` "the message hash (`msghash`)" but never defines it. It cannot be leanSPHINCS's message digest: 34 bytes vs `data_hash`'s 32, and it depends on the per-signature randomizer `R`, which is secret-derived, not a function of the claim. Until the EIP (or the circuit spec) fixes `msghash`, the adapter is parameterized, not executable — and different choices give different `deps_hash` values (W5). **(2) The EIP moved since PR 47's pin.** The only change to `eip-8288.md` between PR 47's pin (`c7cc5197`) and the current pin (`7188434ff8a8`) is one line: `DEP_VERIFY_FRAME_MODE` renumbered `4` → `5`. PR 47's matrix still holds, but tooling that hardcodes mode `4` breaks at the new pin. The note also fixes the adapter's scope (leanSPHINCS claims only), its injectivity domain, and the six preconditions (the adapter contract).

## Prior art (scope limits)

- **PR 47 (open)** — EIP-8288 `get_deps_hash` vs leanVM `claimListDigest`/`statementDigest`, byte-level audit. Compared the digest constructions, computed the three-digest witness, listed seven adapter obligations. This note does not re-derive that matrix; it constructs the adapter PR 47's §4 calls for and determines where it is collision-complete.
- **PR 23 (open)** — EIP-8288 vs leanVM public-input encoding audit (field-by-field matrix). Built on, not redone.
- **pr-46 (credited)** — EIP-8141/8504 mode-4 zero-hash substitution, `deduplicate_and_sort` invariants, forward compatibility to EIP-8288. This note uses those invariants as the adapter's steps 2–3 and analyzes their collision consequences.
- **pr-2 / pr-7 / pr-9 / pr-17 / pr-20 / pr-41 (credited)** — duplex transcript and NodeStatement binding. Different component.

## 1. The two constructions (PR 47; cited)

**leanVM** (`LeanVmGuest.lean`). Each digest is Keccak-256 of its preimage (L69). A claim row: `claimBytes = publicKeyBytes pk ++ littleEndianBytes 32 msg` (64 B, L74–76). `claimListPreimage` is plain concatenation in list order, duplicates kept, no length prefix or count (L78–80); `claimListDigest` is its Keccak-256 (L85–88). One level up, `statementPreimage` = IV ‖ xmss digest ‖ sphincs digest ‖ DA digest ‖ deferred words (L102–109), and `statementDigest` is its Keccak-256 (L112–113). Declared claims are a sub-multiset (`List.Subperm`) of held claims — multiplicity is load-bearing (`SignatureClaimsHeld`).

**EIP-8288** (`eip-8288.md`). A dependency is a 96-byte triple: 31 zero bytes + 1 scheme byte, then `data_hash` (32), then `verification_key_hash` (32) (L60–64). `dependencies(tx)` substitutes `compute_sig_hash(tx)` for any zero `data_hash` (L96–101); `dependencies(tx)` and `dependencies(block)` pass through `deduplicate_and_sort` (L102–120: Python `sorted` on triples, adjacent dedup). `get_deps_hash(deps) = DEPS_HASH(concat([t.data_hash + t.verification_key_hash]))` (L159–163); the scheme byte is not hashed; `DEPS_HASH` is TBD (L44; BLAKE2s in current tooling, L577); `get_deps_hash` is defined only for `LEANSPHINCS_SCHEME` lists (L165). Compatible component (PR 47): `Sphincs.PublicKey.toBytes = littleEndianBytes 16 publicSeed ++ littleEndianBytes 16 root` (`LeanSphincs.lean` L149–150) equals the EIP's `verification_key_hash = PK.seed (16) || PK.root (16)` (L64).

## 2. The adapter

**Definition.** Let `M : {0,1}^256 → {0,1}^256` be a msghash function and `H` a hash function. The canonical adapter `A_{M,H}` takes a leanVM leanSPHINCS claim list `S = [(pk_1, m_1), …, (pk_n, m_n)]` (each `pk_i` a leanSPHINCS key, each `m_i` 32 bytes) and returns an EIP-8288 dependency list: (1) for each claim, the triple `(0x10, M(m_i), pkBytes(pk_i))`, `pkBytes = Sphincs.PublicKey.toBytes` (32 B); (2) `deduplicate_and_sort`; (3) the block digest `get_deps_hash = H(concat([dh ‖ vk]))` over the resulting list. Defined only on the leanSPHINCS list. leanVM's leanXMSS claims have no EIP representation: the EIP's only schemes are `LEANSPHINCS_SCHEME (0x10)` and `LEANSTARK_SCHEME (0x11)` (L39–40). A statement adapter would additionally need the IV, the XMSS list digest, the DA digest, and the deferred claim words — none defined by the EIP — so `statementDigest` is out of reach by construction (§5).

## 3. The msghash gap (new)

EIP-8288 L63: "For `LEANSPHINCS_SCHEME`, this is the message hash (`msghash`)." That is the EIP's entire definition of `msghash`: no formula, no hash name, no reference to another document. Three facts from the pinned leanVM side: **(F1) Size.** leanSPHINCS's own message digest `H_msg` is 34 bytes (`digestByteCount := 34`, L315). `data_hash` is 32 bytes. `H_msg` cannot literally be `data_hash`. **(F2) Secret-dependence.** `H_msg(R, PK.seed, PK.root, M)` takes the per-signature randomizer `R` as input, and `R = PRF_msg(SK.prf, PK.seed, M')` is secret-derived. So `H_msg` is not a function of the claim alone. **(F3) No definition.** Full-text search of the pinned EIP finds `msghash` only at L63; neither EIP-8141 nor `verify_leanSPHINCS` defines it.

Candidate readings: **(a) `M = keccak256(m)`** — plausible (32 B, public, computable from the claim) but nowhere stated. **(b) `M = first 32 bytes of H_msg`** — impossible (needs `R`, the secret) and drops 2 bytes the verifier needs. Rejected. **(c) `M = identity`** — contradicts the name and the zero-substitution reading. Rejected; used only in §4. **Conclusion.** `M` must be fixed by the EIP (or the circuit spec) before the adapter can be implemented. Until then `A_{M,H}` is parameterized, and W5 shows its output depends on the choice.

## 4. Computed witnesses

Toy claims (same as PR 47's): `pk1 = 0x00..0x1f` (seed `00..0f`, root `10..1f`), `msg1 = 0x42×32`; `c2`: `pk2 = 0xaa×32`, `msg2 = 0x07×32`. The same 32 bytes are fed as the EIP `data_hash`, isolating encoding from the msghash question. Python 3, pycryptodome Keccak, `hashlib` BLAKE2s:

```python
import hashlib
from Crypto.Hash import keccak
def k256(b):
    h=keccak.new(digest_bits=256); h.update(b); return h.digest()
def b2s(b): return hashlib.blake2s(b, digest_size=32).digest()
def leanvm_digest(claims): return k256(b"".join(p + m for p, m in claims))
def dedup_sort(deps):
    o=[]
    for d in sorted(deps):
        if not o or d!=o[-1]: o.append(d)
    return o
def eip_hash(deps, f): return f(b"".join(dh + vk for _, dh, vk in deps))
```

Output (run 2026-12-05):

```
W0 keccak256(''): c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470 (= EIP empty-proof hash constant)
   leanSPHINCS H_msg bytes (digestByteCount): 34 = 30 + 3 + 1; data_hash bytes (L63): 32
W1 one claim, three digests (msg bytes fed as data_hash)
   leanVM preimage [c1]: pk || msg; EIP preimage [c1]: msg || pk
   leanVM [c1]: 6bdefa3f7d88ea852965c6c1c38e71f82920ff3aef01beb1251a61be504d6660
   EIP K256 [c1]: 01b1e65c5aa24f29467e83ff32ba2100b8fbed055ccb4fc3a109e0e109b8e819
   EIP B2S [c1]: c83819d6e88577a012eed3bd66aee5fff9c42e88c74f312ee595afc0a0ff3ffc
W2 order: leanVM [c1,c2]==[c2,c1]? False; EIP (K256)? True
W3 multiplicity: leanVM [c1]==[c1,c1]? False; EIP (K256)? True
W4 zero substitution (L96-101, L120): frame (0x10, 0^32, pk1) under tx1 -> 0x11*32, tx2 -> 0x22*32; tx-dependent.
W5 output depends on M: [c1] M=identity -> dh 4242...42;
   M=keccak256 -> dh 1874b9acfaca383a76e8f7253bdb183902f36254b1e5e452ac78228db63e93f3
   deps_hash K256: identity 01b1e65c…b8e819 (W1); keccak256 d77582045132fb31da660ebb92558ed033dec28823d96b17639642c15d01d72d; equal? False
```

- **W0.** Keccak self-checks against the EIP's own empty-proof hash constant.
- **W1.** Three distinct digests for one claim, reproducing PR 47's numbers exactly. `get_deps_hash(A(S))` never equals `claimListDigest(S)`: field order is reversed (`pk‖msg` vs `dh‖vk`).
- **W2/W3.** Step 2 (sort + dedup) destroys order and multiplicity by construction; no function of the EIP digest recovers them. (Same invariances as PR 47.)
- **W4.** The zero-substitution is tx-dependent, so a zero `M`-output is unrepresentable as a claim. Reject zero `M`-outputs (P4) or route them through the tx-hash path.
- **W5.** The adapter's output is a genuine function of the undefined `M` — the computed form of the §3 conclusion.

## 5. Collision analysis

Let `A = A_{M,H}` and consider two leanVM sphincs claim lists `S, S'`.

- **Injectivity on triples.** Two distinct claims `(pk,m) ≠ (pk',m')` map to the same EIP triple iff `pk = pk'` and `M(m) = M(m')` (or the zero-substitution collapses them, W4). So `A` is injective on triples iff `M` is injective per fixed `pk` and no `M`-output is zero. The definitional collapses are W2/W3/W4.
- **Necessary collapses.** Sort destroys order; dedup destroys multiplicity — the EIP's canonicalization, which the adapter must apply (step 2), not adapter bugs. `[c]` and `[c, c]` have different `claimListDigest`s but map to the same EIP dependency set and `block_deps_hash` (W3); any consumer that needs multiplicity must record it outside the digest.
- **Statement level.** There is no adapter from statements to block headers. `statementDigest` binds the IV, both list digests, the DA digest, and the deferred claim words; `block_deps_hash` binds only the flat dep list. Even with `H = Keccak-256`, the digests differ (field order, W1) and the outer components have no EIP counterpart.
- **Scheme.** `A` emits only `0x10`. A `0x11` (LEANSTARK) triple has no leanVM claim counterpart, and `get_deps_hash` drops the scheme byte, so `0x10` and `0x11` triples with identical `dh‖vk` hash identically (PR 47).

## 6. The adapter contract

`A_{M,H}` is usable only under these preconditions: **(1)** `M` fixed and published (the §3 gap closed by the EIP). **(2)** `H` fixed. `get_deps_hash(A(S))` can never equal a leanVM digest — if `H ≠ Keccak-256` by the hash, if `H = Keccak-256` by field order (W1). **(3)** Distinct claims or out-of-band multiplicity: duplicate `(pk, m)` pairs, or multiplicities the application needs, must be recorded outside the digest (W3). **(4)** No zero `M`-output unless routed explicitly through the tx-hash path (W4). **(5)** Frame mode read from current constants: `DEP_VERIFY_FRAME_MODE = 5` at the current pin, `4` at PR 47's pin. Do not hardcode `4`. **(6)** leanSPHINCS claims only; leanXMSS claims have no EIP scheme byte and are out of scope.

Open: fixing `M` (§3) and `DEPS_HASH` (TBD); a statement-level binding for the IV/DA/deferred components; the leanXMSS channel; and the Python guest re-audit, which PR 47 left out.

## Limitations

- Audit note, not a proof: no Lean theorem is claimed. The §5 analysis is a written argument over the pinned definitions, not a machine-checked theorem.
- `M` (msghash) is unresolved — the note's central open item.
- `DEPS_HASH` is TBD; §4 evaluates both the current-tooling instantiation (BLAKE2s) and Keccak-256.
- The leanVM side is the pinned Lean formalization; the Python guest was not re-audited.
- Line citations hold only at the stated pins; EIP-8288 is a moving Draft (the mode renumbering in §6 proves it).
