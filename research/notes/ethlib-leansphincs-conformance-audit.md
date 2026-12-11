# `EthLib@212d502f` `leanSPHINCS` Conformance Audit: `ADRS` Domain Separation, `7,740`-Byte Canonical Bijection, and `515`-Permutation Early-Exit Schedule

Track `verified-ethereum`, Target 3 (`README.md` on `research`, L31–34). This is a non-formal conformance audit of the pinned `EthLib@212d502f4cdecf59985e427a7c31e5a623be5416` `leanSPHINCS` implementation (`Constants.lean`, `Address.lean`, `Digest.lean`, `Verify.lean`, `Serialization.lean`) against FIPS 205 and the `EIP-8504` (`#12672`) / `EIP-8288` (`0x10`) interface.

## Summary of Findings

1. **Cross-role domain separation holds by `(byte_length, ADRS.type)` across all 8 hash roles:**
   Every addressed hash call (`PREFIX_LEN = 48` + payload) has byte length in `{64, 68, 80, 432, 1072}`. `H_msg` (`Digest.lean` L61–65) has length `84` bytes (`R | PK.seed | PK.root | M | BE_32(i)`) and `PRF_msg` (`Digest.lean` L30–40) has length `93` bytes (`SK.prf | opt_rand | M'`), so neither can collide with any addressed call. Within the two `80`-byte addressed roles (`tree`/`forsTree` internal nodes vs `wotsPrf`/`forsPrf` key generation), `AdrsType.code` (`Address.lean` L74–83) assigns disjoint 4-byte tags `{2, 3}` vs `{5, 6}` at byte offset `32..35` of the `48`-byte prefix.
2. **Signature & public-key byte codecs are canonical fixed-offset bijections:**
   `encodePublicKey`/`decodePublicKey` (`Serialization.lean` L32–80) and `encodeSignature`/`decodeSignature` (`Serialization.lean` L56–146) use exact fixed offsets (`PUB_KEY_SIZE = 32`; `SIG_SIZE = 7740` with offsets `0, 16, 4240, 5396, 6552`), with zero varints or length prefixes. Every `7,740`-byte array decodes uniquely and round-trips (`encodeSignature ∘ decodeSignature = id`), though `decodeSignature` performs **no** `TARGET_SUM = 128` codeword check at decode time (deferred to `otsLeaf` in `Verify.lean`).
3. **Exact `515`-permutation upper bound and early-exit cost schedule:**
   `VERIFY_PERMUTATIONS = 515` (`Constants.lean` L161–174, `Verify.lean` L87–100) is exact for `KECCAK_RATE = 136` (`floor(len / 136) + 1`). When `otsLeaf` rejects a malformed counter at layer `0` (`.bottom`), `1` (`.middle`), or `2` (`.top`), `verifyWith` (`Verify.lean` L103–122) halts early after **`271`**, **`352`**, or **`433`** permutations respectively, saving `244`, `163`, or `82` permutations compared to the full `515`-permutation path.
4. **`PRF_msg` framing vs `H_msg` unframed message:**
   `framedMessage` (`Digest.lean` L30–32) prepends `0x00 | 0x0b | "leanSPHINCS"` (`45` bytes) for `PRF_msg`, whereas `hMsgInput` (`Digest.lean` L61–65) hashes the raw `32`-byte `M` directly so `H_msg` stays `84` bytes (`1` Keccak-f[1600] permutation per call, `2` total). Verification never executes `PRF_msg`.

---

## 1. Exact Constants, Offsets, and Permutation Verification

```python
N = 16
ADRS_LEN = 32
PREFIX_LEN = N + ADRS_LEN  # 48
MESSAGE_LEN = 32
COUNTER_LEN = 4
V = 64
CHAIN_HASHES = 64
TOP_HEIGHT = 10
LOWER_HEIGHT = 8
LAYERS = 3
HEIGHT = TOP_HEIGHT + 2 * LOWER_HEIGHT  # 26
FORS_TREES = 24
FORS_HEIGHT = 10
KECCAK_RATE = 136

def perms(length):
    return length // KECCAK_RATE + 1

# Exact Constants.lean values
PUB_KEY_SIZE = 2 * N  # 32
TREE_OPENING_SIZE = N + FORS_HEIGHT * N  # 176
def layer_sig_size(h):
    return COUNTER_LEN + V * N + h * N  # 4 + 1024 + 16*h

SIG_SIZE = N + FORS_TREES * TREE_OPENING_SIZE + 2 * layer_sig_size(LOWER_HEIGHT) + layer_sig_size(TOP_HEIGHT)
assert PUB_KEY_SIZE == 32
assert SIG_SIZE == 7740
assert (16, 4240, 5396, 6552, 7740) == (
    N,
    N + FORS_TREES * TREE_OPENING_SIZE,
    N + FORS_TREES * TREE_OPENING_SIZE + layer_sig_size(LOWER_HEIGHT),
    N + FORS_TREES * TREE_OPENING_SIZE + 2 * layer_sig_size(LOWER_HEIGHT),
    SIG_SIZE,
)

# Role byte lengths -> collision-free partition
role_lengths = {
    "H_msg": 3 * N + MESSAGE_LEN + COUNTER_LEN,      # 84
    "PRF_msg": 32 + 16 + (2 + 11 + MESSAGE_LEN),     # 93
    "F_step": PREFIX_LEN + N,                        # 64
    "WOTS_ENC": PREFIX_LEN + N + COUNTER_LEN,        # 68
    "H_node": PREFIX_LEN + 2 * N,                    # 80
    "PRF_key": PREFIX_LEN + 32,                      # 80 (disjoint AdrsType {5,6} vs {2,3})
    "T_k_forsRoots": PREFIX_LEN + FORS_TREES * N,    # 432
    "T_v_wotsPk": PREFIX_LEN + V * N,                # 1072
}
assert len(set(role_lengths.values()) - {80}) == len(role_lengths) - 2

# Permutation schedule (Constants.lean L161-174)
p_hmsg = 2 * perms(role_lengths["H_msg"])                               # 2
p_fors = FORS_TREES * (perms(64) + FORS_HEIGHT * perms(80))             # 264
p_tk = perms(role_lengths["T_k_forsRoots"])                             # 4
p_enc = perms(role_lengths["WOTS_ENC"])                                 # 1 per layer
p_chains = CHAIN_HASHES * perms(64)                                     # 64 per layer
p_tv = perms(role_lengths["T_v_wotsPk"])                                # 8 per layer

p_bottom_fail = p_hmsg + p_fors + p_tk + p_enc                          # 271
p_middle_fail = p_bottom_fail + p_chains + p_tv + LOWER_HEIGHT + p_enc  # 352
p_top_fail = p_middle_fail + p_chains + p_tv + LOWER_HEIGHT + p_enc     # 433
p_full = p_top_fail + p_chains + p_tv + TOP_HEIGHT                      # 515

assert (p_bottom_fail, p_middle_fail, p_top_fail, p_full) == (271, 352, 433, 515)
```

---

## 2. Limitations

- Non-formal audit based on line-by-line inspection of `EthLib@212d502f` and Python verification; not a Lean 4 formalization.
- Does not prove cryptographic QROM security reductions for `leanSPHINCS` or formalize `EIP-8504` transaction execution.
