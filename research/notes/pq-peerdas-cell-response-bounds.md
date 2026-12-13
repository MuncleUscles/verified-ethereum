# Exact RLP byte bounds at the post-quantum PeerDAS recovery threshold

The pinned EIP-8479 draft changes the `Cells` response to carry a list of cells and a list of Merkle paths per blob. With 1–63 cells the path list contains one seven-sibling path per cell. With 64–128 cells it is empty, and the receiver uses the complete-blob root check, reconstructing the codeword when needed. This creates a discontinuity in the encoded response length. The following size formulas cover canonical, uncompressed RLP bodies in both the shared-mask and indexed-mask forms. [Pinned EIP-8479 response schema and path rule](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L379-L436)

## Per-blob size

Define R(x) as the encoded length of an RLP list with x payload bytes. For x ≤ 55, R(x) = x + 1. For x > 55, R(x) = x + 1 + lenBE(x), where lenBE is the number of bytes of the minimal big-endian encoding of x. This also gives the encoded byte-string length except for a one-byte string whose value is below 0x80. These are lengths of already encoded child items when used for a list payload. [Ethereum RLP rules](https://ethereum.org/en/developers/docs/data-structures-and-encoding/rlp/)

A 2,048-byte cell costs 2,051 bytes in RLP. A 32-byte sibling costs 33 bytes. A path of seven siblings costs R(7 × 33) = 233 bytes. For n > 0 returned cells in one blob,

```text
Cells(n) = R(2051 n)
Paths(n) = R(233 n)  if n < 64
           1        if n ≥ 64
B(n)     = R(Cells(n) + Paths(n))
```

The second branch of Paths(n) is the encoding of an empty list. Its one byte must still be included in the two-field `BlobCells` list. The cell and sibling contents do not change their lengths. [Draft constants and field widths](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L56-L73)

| n | Encoded BlobCells bytes |
| ---: | ---: |
| 57 | 130,199 |
| 58 | 132,483 |
| 63 | 143,903 |
| 64 | 131,273 |
| 70 | 143,579 |
| 71 | 145,630 |
| 128 | 262,537 |

Each branch strictly increases with n. The jump from 63 to 64 saves **12,630 bytes per blob**. At the draft's six-blob transaction limit it saves **75,780 bytes** in the encoded `TransactionCells` list. Both transaction payload lengths in that example have four-byte list prefixes, so its difference is exactly six times the per-blob difference.

## Shared and indexed outer lengths

Let q be the encoded byte length of the request ID, t be the number of returned transaction hashes, and b_i and n_i be the blob count and returned mask popcount for transaction i. Let

```text
H = R(33 t)
T = R(sum_i R(b_i B(n_i)))
```

Only the returned transactions enter the sum. For a shared response every n_i is the shared mask popcount. Its full RLP body length is R(q + H + T + 17), including the encoded 16-byte mask. For an indexed response let u be the number of distinct returned masks. The canonical body length is R(q + H + T + R(17 u) + I(t)), where

```text
I(t) = 1      if t = 1
       R(t)   otherwise
```

The one-transaction case uses the single literal byte 0x00 for the identifier of the first mask. Empty indexed responses have t = u = 0, so I(0) = 1 encodes the empty byte string. Empty shared responses still include the all-zero 16-byte mask, which also takes 17 bytes. In a nonempty response the table contains only referenced nonzero masks, ordered by first reference. The formula preserves the request's response form. [EIP-8479 indexed forms](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L403-L432) · [EIP-8408 canonical table and response rules](https://github.com/ethereum/EIPs/blob/13cf588471edc93dd7a6b88cbac937843535eb4c/EIPS/eip-8408.md#L42-L103)

## Two bounds useful to clients

**Pre-allocation bound for a partial response.** For a request mask of popcount m, the largest allowed `BlobCells` body length among nonempty subset responses is B(m) when m ≤ 63 or m ≥ 71, and B(63) when 64 ≤ m ≤ 70. Strict monotonicity on both branches proves this by comparing B(63) with the largest available dense count. In particular, using the exact length for the *requested* mask as an upper bound can undercount before the response mask is known. For a selected response mask already validated as a subset, the exact length is B(n_i). An outer indexed allocation bound may substitute u = t until the actual canonical table is checked. Global response and peer resource limits still apply.

**Size-minimal choice across the threshold.** Fix the returned transaction set, blob ordering and required cell indices, and consider a responder choosing optional indices that are both requested and available for every corresponding blob. Within either sparse or dense branch the fewest allowed cells minimize the per-blob size. For a required popcount n ≤ 57, carrying exactly those cells is smaller than any dense choice. For n in 58–63, if there are enough optional cells, a response with exactly 64 cells is smaller than carrying only the required cells. When the shared mask is used, the required indices for this comparison are the union across the fixed returned transactions, and all added cells must be available for every blob they cover.

In the indexed case, replacing one transaction's mask changes the distinct-table size by at most one entry. Each entry adds 17 payload bytes, and R(17 u) can add at most one extra length-prefix byte for a one-entry increase within the draft's 64-mask limit. The `mask_ids` size stays fixed. The smallest data saving from replacing a 58–63-cell sparse response by 64 cells is 1,210 bytes per blob. Thus even a new mask entry and its prefix cost cannot reverse the preference. The same reasoning protects the other direction: B(64) exceeds B(57) by 1,074 bytes, so removing an entry cannot make optional padding a byte saving when n ≤ 57. Within a branch, optional cells cost more than the maximum 18-byte table change as well. The list-length function R is strictly increasing, so nesting preserves these comparisons. Equal-count choices of optional indices may still differ in table reuse.

These are byte comparisons under the draft's availability, subset and proof rules. Reconstructing and checking the root can cost more computation than verifying a few separate paths. Serving capacity, receiver work and message framing remain outside the size-minimization claim. The Engine API uses a different boundary for omitting paths, requiring all 128 cells. [Pinned Engine API rules](https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md#L438-L463)

## Executable size check

This uses the RLP widths directly and also encodes synthetic fields to cross-check the formulas. The field contents are length witnesses.

```python
def encode_length(n, short):
    if n <= 55:
        return bytes([short + n])
    raw = n.to_bytes((n.bit_length() + 7) // 8, "big")
    return bytes([short + 55 + len(raw)]) + raw


def rlp(value):
    if isinstance(value, bytes):
        if len(value) == 1 and value[0] < 128:
            return value
        return encode_length(len(value), 0x80) + value
    payload = b"".join(rlp(item) for item in value)
    return encode_length(len(payload), 0xC0) + payload


def size(n):
    return n + 1 + ((n.bit_length() + 7) // 8 if n > 55 else 0)


def blob_size(n):
    paths = size(233 * n) if n < 64 else 1
    return size(size(2051 * n) + paths)


def synthetic_blob(n):
    cell = bytes(2048)
    path = [bytes(32)] * 7
    return [[cell] * n, [path] * n if n < 64 else []]


sizes = {n: blob_size(n) for n in range(1, 129)}
assert len(rlp([synthetic_blob(63)] * 6)) - len(rlp([synthetic_blob(64)] * 6)) == 75780
for n, expected in sizes.items():
    assert len(rlp(synthetic_blob(n))) == expected
    maximum = sizes[63] if 64 <= n <= 70 else expected
    assert max(sizes[i] for i in range(1, n + 1)) == maximum
assert {n for n in range(1, 64) if sizes[n] > sizes[64]} == set(range(58, 64))

hashes = [bytes(32), bytes([1]) * 32]
mask63 = ((1 << 63) - 1).to_bytes(16, "little")
mask64 = ((1 << 64) - 1).to_bytes(16, "little")
request_id = bytes([7])
old = [request_id, hashes, [[synthetic_blob(63)], [synthetic_blob(63)]],
       [mask63], bytes([0, 0])]
new = [request_id, hashes, [[synthetic_blob(63)], [synthetic_blob(64)]],
       [mask63, mask64], bytes([0, 1])]
assert len(rlp(old)) - len(rlp(new)) == 12613
assert rlp(bytes([0])) == bytes([0])
```

## Scope and provenance

The pinned draft already specifies the threshold and the authentication behavior. Verified Ethereum PR #24 studies authenticated openings and reconstruction, and PR #32 studies the guest's shared Reed–Solomon challenges. This contribution derives the separate transport cost exactly, including nested RLP lengths, worst-case partial responses and the threshold decision with indexed-table overhead. The analysis concerns uncompressed bodies and a fixed set of returned transactions. It does not establish production-client codec conformance or compute reconstruction latency. [PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24) · [PR #32](https://github.com/MuncleUscles/verified-ethereum/pull/32)
