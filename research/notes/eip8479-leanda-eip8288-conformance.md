# Target #6 Conformance Audit: EIP-8479 (`LeanDA`) Uses `LEANDA_SCHEME = 0x12` (Not `0x11`), Triggers a `get_deps_hash` Scheme-Omission Collision with `0x10`, Mandates Fixed `262,144`-Byte `GF(2^128)` Blobs, and Truncates Byte 0 in `BLOBHASH`

## Summary

Frontier Target #6 in [`verified-ethereum/README.md` (L49–L53)](https://github.com/MuncleUscles/verified-ethereum/blob/97ec315ada9a7c8c9aa84ce5503f3a26ddddfa0c/README.md#L49-L53) asks contributors to formalize **EIP-8479 (`#12604`)**'s *"128-column Keccak-256 Merkle variable-size blobs (`2 KiB..512 KiB`) + `LEANSTARK_SCHEME (0x11)` Reed–Solomon consistency claims"* alongside **EIP-8288** `dependencies(block)` conformance.

A line-by-line conformance audit of pinned **EIP-8479 (`#12604@6884a13b`)** against `verified-ethereum/README.md` (`97ec315a`) and **EIP-8288 (`master@2531ce09` & `#12787@87000095`)** establishes five concrete specification/target divergences and two commitment-binding collisions:

1. **Scheme-ID mismatch & rejection (`0x12` vs. `0x11`):** EIP-8479 (`#12604` L69, L330, L357) defines **`LEANDA_SCHEME = 0x12`** (not `0x11` `LEANSTARK_SCHEME`), with `verification_key_hash == LEANDA_GUEST_VERIFICATION_KEY_HASH`. Meanwhile, EIP-8288 `master@2531ce09` (L75) rejects all schemes except `0x10` (reserving `0x11` and omitting `0x12`), and EIP-8288 `#12787@87000095` (L89, L125) asserts `all(scheme == 0x10 ...)`—rejecting both `0x11` and `0x12`.
2. **`get_deps_hash` scheme-omission collision:** EIP-8479 (L348) extends EIP-8288's `get_deps_hash` to `LEANDA_SCHEME` using EIP-8288's existing `(data_hash, verification_key_hash)` digest encoding (`keccak256(b"".join(msg + key for scheme, msg, key in deps))`, `#12787` L126), which **omits `scheme` from the hashed bytes**. Consequently, `[(0x10, H, V)]` (`LEANSPHINCS`) and `[(0x12, H, V)]` (`LEANDA`) produce the **exact same `block_deps_hash`**, breaking scheme binding at the commitment level unless `scheme` is included in every hashed entry.
3. **Fixed `262,144`-byte blobs vs. variable `2–512 KiB` blobs:** `verified-ethereum/README.md` (L52) specifies variable-size blobs (`2 KiB..512 KiB`), whereas EIP-8479 (`#12604` L63–L66, L86, L96) mandates strictly fixed-width `BLOB_BYTES = 262144` (`SYSTEMATIC_BYTES = 131072`, `PARITY_BYTES = 131072`, `CELL_BYTES = 2048`) and explicitly states: *"Commitments carry no blob-length metadata."*
4. **Additive `GF(2^128)` Reed–Solomon with two domain-separated challenges:** EIP-8479 (`#12604` L180, L206–L253) instantiates its Reed–Solomon check over the binary tower field `K = GF(2)[t]/(t^64 + t^4 + t^3 + t + 1)`, `FieldElement = K[Y]/(Y^2 + tY + 1)` with two 16-byte challenges derived via `LEANDA_CHALLENGE_V1 = 0x15000000` and public-input digest `keccak256(0x16000000 || blob_binding_commitment || challenges)` (L358–L362).
5. **`BLOBHASH` byte-0 truncation gap (`248`-bit vs. `256`-bit binding):** EIP-8479 (L321) sets `blob_commitment_to_versioned_hash(c) = 0x02 || c[1:]`, overwriting byte `0` of the 32-byte Merkle root returned by `BLOBHASH(i)`, while `required_leanda_dependency(tx)` (L355–L364) hashes full 32-byte `tx.blob_commitments`. Distinct commitments differing only in byte `0` collide under EVM `BLOBHASH(i)` while producing distinct `required_leanda_dependency(tx)` hashes.

---

## 1. Line-by-Line Conformance Table

| Dimension | `verified-ethereum/README.md` (`97ec315a` L49–L53) | Pinned EIP-8479 (`#12604@6884a13b`) | Pinned EIP-8288 (`master@2531ce09` / `#12787@87000095`) |
| --- | --- | --- | --- |
| **Scheme ID** | `LEANSTARK_SCHEME (0x11)` (L52). | `LEANDA_SCHEME = 0x12` (L69, L330, L357). | Only `0x10` accepted; `0x11` reserved, `0x12` undefined (`master` L75, `#12787` L89/L125). |
| **`get_deps_hash` binding** | Assumes `dependencies(block)` binds folded blob proofs (L49–L52). | Reuses `(data_hash, verification_key_hash)` digest encoding (L348). | `keccak256(concat(msg + key))` omits `scheme` (`#12787` L126): `(0x10, H, V)` and `(0x12, H, V)` collide. |
| **Blob byte width** | Variable `2 KiB..512 KiB` (L52). | Fixed `BLOB_BYTES = 262144` (`CELL_BYTES = 2048`, `MERKLE_DEPTH = 7`); no length metadata (L63–L67, L96). | N/A (`MAX_AGGREGATED_DEPS = 87381`, `#12787` L40). |
| **RS code field** | Unspecified in Target #6 (L52). | Additive RS over `GF(2^128) = K[Y]/(Y^2 + tY + 1)` with 2 challenges from `0x15000000` (L180–L253). | N/A. |
| **EVM `BLOBHASH`** | Unspecified in Target #6 (L52). | `BLOBHASH(i)` returns `0x02 \|\| commitment[1:]` (L321–L326); `required_leanda_dependency` hashes full 32-byte `commitment` (L355–L364). | N/A. |

---

## 2. Minimal Reproducible Checker (Python 3, Standard Library)

```python
import hashlib
from typing import List, Tuple

LEANSPHINCS_SCHEME = 0x10
LEANSTARK_SCHEME = 0x11
LEANDA_SCHEME = 0x12
PQ_VERSION = 0x02

BLOB_BINDING_DOMAIN_V1 = bytes.fromhex("14000000")
LEANDA_CHALLENGE_V1 = bytes.fromhex("15000000")
LEANDA_PUBLIC_INPUT_V1 = bytes.fromhex("16000000")

# Any collision-resistant 32-byte hash reproduces structural preimage equality
# (Keccak-256 and SHA-256 behave identically on equal preimages).
def h32(b: bytes) -> bytes:
    return hashlib.sha256(b).digest()

def get_deps_hash_eip8288_omitting_scheme(deps: List[Tuple[int, bytes, bytes]]) -> bytes:
    # EIP-8288 #12787 L126 + EIP-8479 L348: hashes (data_hash, verification_key_hash) only
    return h32(b"".join(msg + key for _scheme, msg, key in deps))

def get_deps_hash_scheme_bound(deps: List[Tuple[int, bytes, bytes]]) -> bytes:
    # Fix: include 32-byte padded scheme word in every entry
    return h32(b"".join(scheme.to_bytes(32, "big") + msg + key for scheme, msg, key in deps))

def encode_blob_commitments(cs: List[bytes]) -> bytes:
    return len(cs).to_bytes(8, "little") + b"".join(cs)

def required_leanda_data_hash(cs: List[bytes]) -> bytes:
    binding = h32(BLOB_BINDING_DOMAIN_V1 + encode_blob_commitments(cs))
    challenges = h32(LEANDA_CHALLENGE_V1 + encode_blob_commitments(cs))
    return h32(LEANDA_PUBLIC_INPUT_V1 + binding + challenges)

def blobhash_v2(commitment: bytes) -> bytes:
    assert len(commitment) == 32
    return bytes([PQ_VERSION]) + commitment[1:]

# 1. Scheme-ID divergence: Target #6 cites 0x11, EIP-8479 defines 0x12, EIP-8288 accepts only 0x10
assert LEANDA_SCHEME != LEANSTARK_SCHEME
assert LEANDA_SCHEME not in {LEANSPHINCS_SCHEME}

# 2. Concrete get_deps_hash scheme-omission collision between 0x10 and 0x12
H = b"\x11" * 32
V = b"\x22" * 32
dep_sphincs = [(LEANSPHINCS_SCHEME, H, V)]
dep_leanda = [(LEANDA_SCHEME, H, V)]
assert dep_sphincs != dep_leanda
assert get_deps_hash_eip8288_omitting_scheme(dep_sphincs) == get_deps_hash_eip8288_omitting_scheme(dep_leanda)
assert get_deps_hash_scheme_bound(dep_sphincs) != get_deps_hash_scheme_bound(dep_leanda)

# 3. Fixed blob geometry check (EIP-8479 L63-L67)
assert 128 * 2048 == 262144 == 131072 + 131072

# 4. BLOBHASH byte-0 truncation collision vs. full-root LeanDA dependency binding
c1 = b"\x00" + b"\xaa" * 31
c2 = b"\xff" + b"\xaa" * 31
assert c1 != c2
assert blobhash_v2(c1) == blobhash_v2(c2)
assert required_leanda_data_hash([c1]) != required_leanda_data_hash([c2])
print("ALL_CHECKS_PASSED")
```

---

## 3. Proposed Formal Conformance Interface for Target #6

A subsequent Lean 4 artifact targeting Target #6 should:

1. **Pin `LEANDA_SCHEME := 0x12` and fixed `BLOB_BYTES := 262144`** (retiring `2–512 KiB` variable-size blob assumptions for EIP-8479 `#12604` conformance).
2. **Prove `get_deps_hash` scheme-omission non-injectivity** (`∃ d1 d2, d1 ≠ d2 ∧ getDepsHashNoScheme d1 = getDepsHashNoScheme d2`) and prove injectivity modulo Keccak-256 collision for the scheme-bound digest `getDepsHashWithScheme` (hashing `scheme || msg || key` per sorted, deduplicated entry).
3. **Separate `BLOBHASH` (`248`-bit) from `blob_commitments` (`256`-bit) binding** and align the guest specification with EIP-8479's additive `GF(2^128)` dual-challenge check (`verify_reed_solomon_relation`, L223–L253).

---

## 4. Novelty and Limitations

- **Novelty:** Checked against recent merged and open PRs on `MuncleUscles/verified-ethereum` as of 2026-12-06 (PR `#206` covers `leanVM` internal `da::digest`, PR `#161` covers PeerDAS custody acceptance, PR `#140` covers EIP-8141 vs. EIP-8504 carriers, PR `#132` covers `AggregateClaims` sorting). None audits Target #6's EIP-8479 (`#12604`) <-> EIP-8288 conformance or identifies the `0x12` vs. `0x11` scheme mismatch, `get_deps_hash` scheme-omission collision, fixed `262,144`-byte / `GF(2^128)` drift, or `BLOBHASH` byte-0 truncation boundary.
- **Limitations:** Source-audit `research-note` with a standard-library Python checker (using SHA-256 to demonstrate structural preimage equality), not a Lean 4 / six-kernel proof, Rust implementation refinement, or STARK soundness theorem. EIP-8479 (`#12604`) and EIP-8288 (`#12787`) are active drafts and may change after the pinned SHAs (`6884a13b`, `2531ce09`, `87000095`).
