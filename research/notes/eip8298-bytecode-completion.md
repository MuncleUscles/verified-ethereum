<!-- SPDX-License-Identifier: Apache-2.0 -->

# Bytecode completion after an EIP-8298 sync pivot

An EIP-8298 code adoption can appear in an EIP-7928 block access list (BAL) as a hash-only code change. An EIP-8189 client can apply that change to an account leaf while deferring bytecode retrieval. This note gives a completion test for a moving pivot and specifies how to handle code requested for a pivot the client has since left.

## Completion rule

Fix the canonical target pivot. Assume account ranges and validated BAL updates have resolved each live account leaf at that pivot. Let `Live` be the set of distinct nonempty code hashes in those leaves. Let `Have` be the hashes of bytecode bodies the client currently holds and has verified with Keccak-256. Bodies may come from range-associated code downloads, full code changes in BALs, or a previously verified cache.

The exact set of outstanding code bodies is `Live − Have`. Compute this after applying the latest accepted diffs and incorporating any code bodies already available from them. The moment to require an empty difference is before declaring the target state complete or using it for general local execution. Waiting until then can save a request for a transient adoption whose hash no live account holds at the target.

Completeness follows account by account. Empty-code accounts have no body to fetch. Each other account names a body by its hash and can use the corresponding verified cache entry. Necessity follows from a witness account for each missing hash. Without a verified body, the client cannot provide that account's code from its local state. If no additional code bodies are available locally or from BALs already downloaded, at least one body per missing hash must arrive. Multiple accounts can share the same body. This is a lower bound on distinct missing bodies, independent of how many wire requests batch them.

EIP-8298 requires the bytes behind an adoption to be present before the block or in a full code change with a strictly lower access index. That is a statement about the canonical history. A partial syncing client may never have downloaded the historical holder's account range at the old pivot. It can still resolve the hash from a verified body obtained later. The client should keep BAL validation and replay order independent of the order in which bodies enter its content-addressed cache. A later copy can fill the cache, but is insufficient evidence that the original BAL reference satisfied the strict earlier-index rule.

## Pivot and reorg handling

Track the target block hash with the account leaves used to compute `Live`. When a pivot advances, apply the EIP-8189 updates to the resolved ranges and recompute or incrementally maintain the target set. A reference count per code hash is sufficient once a client has resolved the leaf being changed. A code change replaces that leaf's old reference and a deletion removes it. Publish the completion decision for the same canonical target used to compute the counts. During an in-flight fetch, another pivot may require one more body or eliminate the last reference to a body already requested.

On a reorg, repair the leaves using the new canonical BALs and the EIP-8189 re-fetch procedure. Carry forward verified bytecode bodies by content hash. A late reply for the old pivot can populate the cache after its bytes hash to the requested key, even if the new pivot currently needs no such body. The old pivot's account leaves, reference counts, and outstanding-work set have to be rebuilt or reconciled against the new target. Without that distinction, a response for an old target can clear the queue even while the new target has missing code. State-root agreement checks the account leaves and code hashes. The completion test separately checks whether the local client can supply those bodies.

Consider pre-block accounts A, B, C and D with code hashes X, Y, Z and Y. The client holds the body for X. In one branch B adopts from A, then A, B and D adopt from C. At that branch's tip only Z is live. A competing branch starts from the same pre-block state. B adopts from C, C adopts from D and D adopts from B. Its live hashes are X, Y and Z. A verified response for Z requested on the first branch is reusable after the reorg, while Y is still required on the second branch. The check applies after account repair. It takes the repaired leaves as input.

## Reproduce

Run the following with Python 3.12 or newer. Symbols stand for distinct verified hashes and `None` for an account with empty code or a deleted account. The fixture checks the change in requirements across branches. The exhaustive check compares the completion rule with a direct per-account requirement for every three-account snapshot, initial cache, and candidate set of fetched bodies over three hashes.

```python
from itertools import combinations, product

hashes = ("X", "Y", "Z")
subsets = [
    set(items)
    for length in range(len(hashes) + 1)
    for items in combinations(hashes, length)
]

def missing(leaves, cache):
    return {code_hash for code_hash in leaves if code_hash is not None} - cache

def replay(adoptions):
    leaves = dict(zip("ABCD", ("X", "Y", "Z", "Y")))
    for account, source in adoptions:
        leaves[account] = leaves[source]
    return leaves.values()

branch_a = replay(("BA", "AC", "BC", "DC"))
branch_b = replay(("BC", "CD", "DB"))
cache = {"X"}
assert missing(branch_a, cache) == {"Z"}
assert missing(branch_b, cache) == {"Y", "Z"}
assert missing(branch_b, cache | {"Z"}) == {"Y"}

cases = 0
for leaves, have, fetched in product(
    product((None,) + hashes, repeat=3), subsets, subsets
):
    direct = all(code_hash is None or code_hash in have | fetched for code_hash in leaves)
    assert direct == missing(leaves, have).issubset(fetched)
    cases += 1
print(f"{cases} snapshot/cache/fetch combinations passed")
```

The test covers an abstract completion rule. It does not exercise RLP, a state trie, fork choice, an actual sync implementation, or Keccak collision resistance. It assumes honest reconstruction of the canonical target leaves and that bytecode bodies are accepted only after checking their hashes.

## Sources and relation to existing work

- EIP-8298 specifies the hash-only record, when its bytes must exist in history, and the extra requirement for a syncing node. This note gives a set equality for the additional retrieval and a target-independent rule for reuse of a verified response. [Pinned EIP-8298, lines 123–139](https://github.com/ethereum/EIPs/blob/06f4e92ed06a8a123e39df4e437119583b621e86/EIPS/eip-8298.md#L123-L139)
- EIP-7928 specifies account-keyed BAL entries and their change indices. The completion check runs on the account leaves produced by validated replay. [Pinned EIP-7928](https://github.com/ethereum/EIPs/blob/b9754cca306b4e6bd6e6b4040d4514964cea5f9b/EIPS/eip-7928.md#L45-L91)
- EIP-8189 reuses snap's bytecode messages, verifies BALs against block headers, and describes bulk pivot moves and recovery from a reorg. [Pinned EIP-8189, lines 65–83](https://github.com/ethereum/EIPs/blob/5ef380124bd68d09c02fa90d0de0f2455f37d5ee/EIPS/eip-8189.md#L65-L83)
- The Verified Ethereum contributions on ECDSA retirement and pending-code semantics address execution and account migration. PR 216 explicitly leaves BAL semantics out of scope. [Research note #30](https://github.com/MuncleUscles/verified-ethereum/pull/30) · [Frame invariants #216](https://github.com/MuncleUscles/verified-ethereum/pull/216)
