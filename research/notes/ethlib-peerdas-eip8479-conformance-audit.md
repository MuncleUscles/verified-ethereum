# Line-Cited Conformance Audit of EthLib@212d502f PeerDAS (Blob/Column/Sampling) Against EIP-8479 Variable-Size Blobs

## Summary

Track Target 6 asks to bridge pinned `ethereum/EthLib@212d502f4cdecf59985e427a7c31e5a623be5416` (`EthLib/Consensus/DataAvailability/{Blob,Column,Sampling}.lean`) to **EIP-8479** (`LeanDA`: Post-Quantum PeerDAS and Variable-Size Blobs, `ethereum/EIPs#12604`, mirrored in `PeerDasLeanDaSpec.lean`), which replaces BLS12-381 KZG commitments and 48-byte proofs with 128-column Keccak-256 Merkle commitments over variable power-of-two blobs ($2^{11}$ B to $2^{19}$ B, i.e. 2 KiB to 512 KiB).

We perform a line-cited audit of `Blob.lean`, `Column.lean`, and `Sampling.lean` at commit `212d502f`, separating definitions that transfer verbatim from those that break structurally under EIP-8479, and quantifying the exact sidecar byte-bound divergence across all nine EIP-8479 blob sizes.

## Conformance Matrix (`EthLib@212d502f` vs. EIP-8479)

| `EthLib` symbol & location | Upstream EIP-7594 / Gloas semantics | EIP-8479 (`#12604`) compatibility | Exact divergence / required change |
| --- | --- | --- | --- |
| `Sampling.samplingSize` (`Sampling.lean` L28-29) | `max config.SAMPLES_PER_SLOT custodyGroupCount` | **Transfers verbatim** | Depends only on column/group counts (`NUMBER_OF_COLUMNS = 128`). |
| `Sampling.getSamplingColumns` (`Sampling.lean` L38-41) | Delegates to `getCustodyColumns` with `samplingSize` and `fuel` | **Transfers verbatim** | Custody-group selection is independent of cell size and proof scheme. |
| `Column.computeMaxDataColumnSidecarSize` (`Column.lean` L198-210) | `minSize + largestBlobLimit * (2048 + 48)` (fixed `2,096` B/blob) | **Breaks (up to 4.015x underestimate)** | Variable cell size $2^k/64$ B ($32..8,192$ B) + depth-7 Keccak proof ($7 \times 32 = 224$ B) gives `256..8,416` B/blob (`16/131`x to `526/131`x). |
| `Column.verifyDataColumnSidecar` (`Column.lean` L158-175) | Checks `index < NUMBER_OF_COLUMNS`, `count != 0`, `withinLimit` (dropped for `fork >= .glamsterdam` at L164-168), and equal array lengths | **Breaks (missing byte-budget & variable-cell guard)** | Dropping `withinLimit` from Glamsterdam while allowing variable `2 KiB..512 KiB` blobs removes any per-column byte ceiling unless a total-byte bound is added. |
| `Column.isDataColumnSidecarOfBlock` (`Column.lean` L248-260) | Verifies header root + Merkle inclusion pre-Gloas; returns `true` unconditionally for `fork >= .glamsterdam` (L259) | **Relies on external bid commitment binding** | Must bind each variable-size blob's `(blobByteLength, blobMerkleRoot)` in the execution payload bid rather than fixed 48-byte `BlobKZGCommitments`. |
| `Column.verifyDataColumnSidecarKzgProofs` (`Column.lean` L180-189) | Calls `verifyCellKzgProofBatch setup ...` taking `TrustedSetup` (SRS) | **Incompatible (SRS/KZG-coupled)** | Must be replaced by SRS-free depth-7 Keccak-256 Merkle verification (`7` sibling hashes per cell) + `LEANSTARK_SCHEME (0x11)` proximity claim. |
| `Column.recoverMatrixRow` / `recoverMatrix` (`Column.lean` L292-322) | Takes `setup : TrustedSetup` and invokes KZG cell recovery | **Incompatible (SRS/KZG-coupled)** | Must be replaced by SRS-free Reed-Solomon erasure recovery over the EIP-8479 field. |
| `Blob.verifyBlobSidecarInclusionProof` (`Blob.lean` L85-103) | Fixed-size 48-byte `kzgCommitment` inclusion against `BeaconBlockBody` | **Incompatible (pre-Fulu KZG path)** | Superseded by 32-byte `blobMerkleRoot` + `blobByteLength` commitment layout. |

## Exact Sidecar Per-Blob Byte Divergence Across All 9 EIP-8479 Sizes

In `Column.lean` L208-209, `EthLib` bounds the variable part of a `DataColumnSidecar` per blob as `BYTES_PER_CELL + BYTES_PER_PROOF = 2048 + 48 = 2,096` bytes. Under EIP-8479 (`NUMBER_OF_COLUMNS = 128`, 2x erasure coding, depth-$\log_2(128) = 7$ Keccak-256 Merkle authentication path of $7 \times 32 = 224$ bytes), a blob of size $B = 2^k$ bytes ($11 \le k \le 19$) contributes $c(k) = 2 \cdot 2^k / 128 = 2^{k-6}$ cell bytes plus $224$ proof bytes:

| $k$ | Blob size $2^k$ | Cell bytes $2^{k-6}$ | Merkle proof bytes | EIP-8479 bytes/blob | Exact ratio vs. `EthLib` (2,096 B) | Decimal factor |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 11 | 2 KiB | 32 | 224 | 256 | `16/131` | 0.1221x |
| 12 | 4 KiB | 64 | 224 | 288 | `18/131` | 0.1374x |
| 13 | 8 KiB | 128 | 224 | 352 | `22/131` | 0.1679x |
| 14 | 16 KiB | 256 | 224 | 480 | `30/131` | 0.2290x |
| 15 | 32 KiB | 512 | 224 | 736 | `46/131` | 0.3511x |
| 16 | 64 KiB | 1,024 | 224 | 1,248 | `78/131` | 0.5954x |
| 17 | 128 KiB | 2,048 | 224 | 2,272 | `142/131` | 1.0840x |
| 18 | 256 KiB | 4,096 | 224 | 4,320 | `270/131` | 2.0611x |
| 19 | 512 KiB | 8,192 | 224 | 8,416 | `526/131` | 4.0153x |

Two immediate engineering consequences follow:
1. **Even at the standard 128 KiB blob size ($k=17$)**, replacing a 48-byte KZG proof with a 224-byte Keccak Merkle branch increases per-blob sidecar payload by `+176` bytes (`+8.40%`), so `EthLib`'s `computeMaxDataColumnSidecarSize` already under-allocates gossip/RPC frame limits.
2. **At the 512 KiB maximum ($k=19$)**, `EthLib`'s formula underestimates per-blob sidecar size by **4.0153x (`526/131`)**, and `verifyDataColumnSidecar` (L164-168) drops the `withinLimit` blob-count check for `fork >= .glamsterdam`. A post-quantum `EthLib` port must therefore re-introduce a total column byte-budget check in `verifyDataColumnSidecar` and parameterize `computeMaxDataColumnSidecarSize` by maximum total blob bytes per block rather than blob count alone.

## Limitations

This is a line-cited specification conformance audit and exact arithmetic table, not a 6-checker Lean 4.36 refinement proof. It audits `EthLib@212d502f` against the EIP-8479 parameters pinned in `PeerDasLeanDaSpec.lean` (128 columns, $2^{11}..2^{19}$ B blobs, depth-7 Keccak Merkle paths); it does not model SSZ variable-length offset table overhead (4 bytes per variable cell/proof entry) or p2p Snappy compression limits, and does not prove Reed-Solomon soundness.

## Appendix: Reproducible Checker (Python 3 stdlib)

```python
#!/usr/bin/env python3
from fractions import Fraction

ETHLIB_PER_BLOB = 2048 + 48  # EthLib Column.lean L208-209
NUM_COLS, DEPTH = 128, 7
assert (1 << DEPTH) == NUM_COLS
PROOF_BYTES = DEPTH * 32  # 224 B

expected = {
    11: (32, 256, Fraction(16, 131)),
    12: (64, 288, Fraction(18, 131)),
    13: (128, 352, Fraction(22, 131)),
    14: (256, 480, Fraction(30, 131)),
    15: (512, 736, Fraction(46, 131)),
    16: (1024, 1248, Fraction(78, 131)),
    17: (2048, 2272, Fraction(142, 131)),
    18: (4096, 4320, Fraction(270, 131)),
    19: (8192, 8416, Fraction(526, 131)),
}
for k, (exp_cell, exp_tot, exp_ratio) in expected.items():
    cell = (2 * (1 << k)) // NUM_COLS
    tot = cell + PROOF_BYTES
    ratio = Fraction(tot, ETHLIB_PER_BLOB)
    assert (cell, tot, ratio) == (exp_cell, exp_tot, exp_ratio)
    print(f"k={k} ({(1<<k)//1024:3d} KiB): cell={cell:4d} B, total={tot:4d} B, ratio={ratio} ({float(ratio):.4f}x)")
```
