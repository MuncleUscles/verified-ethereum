# Native column claims and compiled guest slots: the exact deduplication boundary

## Scope and pinned sources

This is an integration research note, not a Lean-certified theorem or a security vulnerability report.
All implementation observations refer to leanEthereum/leanVM commit
d3228718029c792de015f75f469624ba2ac8f080 (MIT OR Apache-2.0).
Relevant paths:
- crates/stable_prover/lean_vm_core/src/leaf.rs: prove, decompose, known_claim.
- crates/experimental_prover/lean_vm_core/src/leaf.rs: decompose_prove, known_claim.
- crates/aggregation/src/claim_pool.rs: claim_pool.
- crates/aggregation/src/placeholders.rs: placeholder_map, bus_placeholders, claim_placeholders.
- crates/stable_prover/lean_vm_core/src/cpu/layout.rs: layout_of, block_kappa_sources, col_kappa_sources.
- guests/lean_ethereum.py: framework COORD_KIND_COL/GCOL branches in bus decomposition.

The implementation already documents pooling. The contribution is an explicit refinement argument connecting the two DIFFERENT keys, the compile-time stand-in size obligation, and the guest's read-before-use invariant. No new cryptographic primitive or mathematical priority is claimed.

## The exact relation

Fix one shared GKR point zeta of sufficient length. The stable native prover passes that same point to all three trees, with one shared claims vector. Its semantic key is (column, zeta[..kappa]). The compiled guest pool instead keys a HashMap by (column, kappa).

For any valid k,l, equality of zeta[..k] and zeta[..l] is equivalent to k=l: the forward implication follows from equality of vector lengths, the reverse from taking the same prefix. This remains true for an all-zero point or repeated field elements; no probabilistic assumption, collision resistance, or distinct challenges is needed. Thus the two key relations are identical. Replacing the native key by column alone is NOT valid for general inputs.

Both routines process push, pull, count order and coordinate order, ignoring table-owned blocks here. Native decompose additionally accumulates a block-local fresh vector, preventing a duplicate within one block before appending claims. The guest HashMap inserts immediately. These give the same first-occurrence order: while scanning one block, split the previously seen set into earlier blocks and this block's earlier fresh entries. Membership in their union is exactly immediate HashMap membership. At block end, appending the fresh entries makes the inductive states equal.

The experimental prover delays writes further, using jobs across the side. Its jobs.contains((column,kappa)) supplies the same second component of that union. This is an observation about its scheduling code, not a proof of its parallel evaluator.

Consequences for the framework prefix:
1. Every native streamed value has exactly one COORD_FRESH=1 position.
2. Its slot is its zero-based first-occurrence rank.
3. Every COORD_FRESH=0 Col/GCol reuses a strictly earlier initialized slot.
4. N_BUS_CLAIMS equals the number of distinct framework (column,kappa) keys.
5. COORD_FRESH_POS is the prefix count of fresh flags, so its modulo-four rate position follows the same scalar stream order.

For GCol, the native stream contains the RAW column evaluation. The guest stores rawv, then multiplies it by COORD_CONST for the coordinate value. Consequently a Col and a GCol, or two differently scaled GCols, may correctly share a raw slot. Including the multiplier in the pooling key would add stream reads not emitted by the native prover. This note does not verify fs_next or the field multiplication.

## Why the stand-in memory depth 20 is safe here, not generically

placeholder_map constructs layout_of(kbc,20,[1<<10;N_TABLES]); actual memory and table depths can differ. Equality of the two key relations at one layout is NOT enough to justify this reuse.

Sufficient structural condition: for every framework column c, all its occurrences have the same symbolic size source (source,adjustment), and the coordinate order and framework/table ownership do not change with runtime sizes. Then all occurrences of c have equal depths under every size assignment, while different columns never share a key. Hence the first-occurrence partition, fresh flags and slots are independent of the stand-in values.

The pinned layout_of meets this condition for its framework Col occurrences:
- memory seed emits MEMORY_0 and MEMORY_1; memory finalization emits MEMORY_FINAL_COUNTERS, MEMORY_0 and MEMORY_1; all use log_mem;
- bytecode finalization emits BYTECODE_FINAL_COUNTERS at log_bytecode;
- boundary coordinates and bytecode Public coordinates do not emit framework column claims.
These column constants are distinct in verifier/layout.rs. Table coordinates are handled by table forms, not this prefix. The resulting framework prefix is therefore MEMORY_0, MEMORY_1, MEMORY_FINAL_COUNTERS, BYTECODE_FINAL_COUNTERS, in that order, with four fresh claims, independently of whether log_mem equals log_bytecode.

A future generalization that uses the SAME column at two independent symbolic depths cannot assume this invariance: at stand-in depths (1,1) its flags are [1,0], but at (1,2) they become [1,1]. This is a counterexample to that generalization, NOT a reachable bug in the pinned layout. A regression test should preserve the symbolic-source condition or derive deduplication from symbolic sources before compiling.

## The pool suffix is deliberately separate

claim_pool appends all table columns, then two MemoryLimb entries. These are not extra framework stream reads. claim_placeholders assigns framework entries POINT_BUF_ZETA, table entries rho/chi-related buffers, and MemoryLimb entries POINT_BUF_PI. Deduplicating the whole pool just by column would conflate different evaluation points. This explains why MEMORY_0/1 may occur again without violating the framework first-occurrence invariant.

## Reproduction and evidence limits

The Python code below is a small executable transcription of the two key/order algorithms; it does NOT execute Rust, zkDSL, or a cryptographic verifier. It checks every event sequence of length 0 through 5 over an eight-event alphabet, using three shared-point patterns (including all zero), verifies write-before-reuse, checks 16 symbolic size assignments, and tests the generalization counterexample. It ran successfully under Python 3.12.3. It is supplementary bounded evidence; the all-length argument is the induction above.

Extract the python fenced block into check_pool.py and run python3 check_pool.py.
Expected: PASS 37449 event sequences, 3 shared-point patterns each; 16 size assignments; boundary witness

## Prior art and limitations

The upstream comments already state intended deduplication and raw coordinate scaling; they deserve attribution for the algorithm. Verified-Ethereum PR 121 addresses coord_difference's algebra, not claim-pool stream scheduling. PRs 95 and 132 concern serialized AggregateClaims (public signature claims), not this internal column-evaluation pool. I searched all 158 track PR titles available on 2026-12-06 and read the pinned implementation above; I did not exhaustively inspect all PR artifacts, unpublished work, or other tracks. This is not a global novelty claim.

No Lean proof, Rust compiler execution, generated guest execution, PCS soundness proof, formal FFI refinement, or full post-quantum security result is provided. The argument assumes valid coordinate/source alignment, source ownership matching native table ownership, sufficient shared-point length, and the pinned static framework layout. bus_placeholders checks block/source count alignment; this note does not verify the compiler. The evidence supports the stated local integration boundary only.

```python
from itertools import product
# Events: (kind, column, kappa, table_owned). Executable transcriptions,
# not execution/verification of the Rust or zkDSL implementation.
events = [('Col',0,0,False),('GCol',0,0,False),
          ('Col',0,1,False),('Col',1,1,False),
          ('GCol',1,1,False),('Const',0,0,False),
          ('Col',0,0,True),('Col',0,2,False)]
def native(xs,z):
    claims=[]; fresh=[]
    for kind,col,k,table in xs:
        if table or kind not in ('Col','GCol'): continue
        key=(col,z[:k])
        if key not in claims:
            claims.append(key); fresh.append((col,k))
    return fresh
def compiled(xs):
    slots={}; pool=[]; flags=[]
    for kind,col,k,table in xs:
        if table or kind not in ('Col','GCol'):
            flags.append((0,0)); continue
        key=(col,k); f=int(key not in slots)
        if f: slots[key]=len(pool); pool.append(key)
        flags.append((f,slots[key]))
    return pool,flags
checked=0
for n in range(6):
    for xs in product(events,repeat=n):
        pool,flags=compiled(xs)
        for z in [(0,0),(1,1),(1,0)]:
            assert native(xs,z)==pool
        writes={}
        for event,(f,slot) in zip(xs,flags):
            kind,col,k,table=event
            if table or kind not in ('Col','GCol'):continue
            key=(col,k)
            if f: assert slot not in writes; writes[slot]=key
            else: assert writes[slot]==key
        assert len(writes)==len(pool)==sum(f for f,_ in flags)
        checked+=1
# Layout invariance: each column has a single symbolic size source.
for sizes in product(range(4),repeat=2):
    xs=[('Col',0,sizes[0],False),('GCol',0,sizes[0],False),
        ('Col',1,sizes[1],False),('Col',0,sizes[0],False)]
    assert compiled(xs)[1]==[(1,0),(0,0),(1,1),(0,0)]
# Generalization boundary: same column with two independent symbolic sources.
a=[('Col',0,1,False),('Col',0,1,False)]
b=[('Col',0,1,False),('Col',0,2,False)]
assert compiled(a)[1]!=compiled(b)[1]
print(f"PASS {checked} event sequences, 3 shared-point patterns each; 16 size assignments; boundary witness")

```
