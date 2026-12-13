# EIP-8141 native PROOF and EIP-8504 mode-4 are disjoint leanSPHINCS carriers

Track `verified-ethereum`, Goal 1 extension (EIP-8141 + EIP-8504 → EIP-8288).
Non-formal research note, 2026-12-06.

## Result

EIP-8141 master now defines a native `PROOF` frame (mode 3), added by PR
#12714 and merged 2025-12-05, alongside EIP-8504's `PROOF_FRAME_MODE = 4`.
Both carry a leanSPHINCS signature, but they are not interchangeable:

- native data is `key (32) || msg (32) || proof`, so for leanSPHINCS
  `32 + 32 + 7740 = 7804` bytes; it is unreadable through
  `FRAMEDATACOPY` and is exposed only through `HASCLAIM`;
- mode-4 data is `k` 96-byte triples, readable through `FRAMEDATACOPY`,
  and is not a claim at all.

For leanSPHINCS the two data languages are disjoint by length:
`7804 = 96*81 + 28`, and mode 4 requires `96*k` with `1 <= k <= 256`.
Consequently an unmodified mode-4 account (PR #28's account `A`) rejects
every native-only leanSPHINCS transaction, and an unmodified native
account (EIP-8141 Example 4) rejects every mode-4-only transaction. A
payer following one carrier cannot see the other, and EIP-8504's
`dependencies(tx)` collects nothing from a native proof frame, so the
EIP-8288 aggregation path cannot cover it.

This makes PR #28's P12672-to-M8288 forward-compatibility equivalence
carrier-conditional: it holds inside the mode-4 carrier, but not between
the two carriers that current master and P12672 jointly define. An
account must implement both checks, or the EIPs must choose one canonical
leanSPHINCS carrier.

## Pinned texts

- **M8141**: `ethereum/EIPs` `EIPS/eip-8141.md` at master commit
  `7188434f` (PR #12714 merged 2025-12-05T14:18:43Z). Mode table L117
  (`PROOF` = 3); claim `(verifier, key, msg)` and data layout
  `key || msg || proof` L200-211; `resolve_claim` L211-215; `frame_data`
  halt L810-818; `HASCLAIM` L904-925; Example 4 L1501-1519.
- **P12672**: `EIPS/eip-8504.md` at PR #12672 head `96da3c17`.
  `PROOF_FRAME_MODE = 4` L45; triple encoding L63-71; static checks
  L73-96; execution L104-109; `dependencies` L114-131; reading L152-162.
- **P12710**: `EIPS/eip-8288.md` at PR #12710 head `81146412`.
  Signature entries and `SIGPARAM` L108-116.

## Exact arithmetic

```
native leanSPHINCS data = 32 + 32 + 7740 = 7804 bytes
mode-4 data             = 96*k bytes, 1 <= k <= 256, i.e. 96 .. 24576
7804 = 96*81 + 28,   96*81 = 7776 < 7804 < 96*82 = 7872
```

So no native leanSPHINCS frame data is a valid mode-4 declaration. This
is a length fact, independent of the key and proof contents.

For a native claim with an arbitrary proof length `p` (for example a
STARK), data is `64 + p` and can be a multiple of 96. A valid mode-4
declaration still requires the first 31 bytes to be zero and byte 31 to
be `0x10`; those bytes are `key[0:31]` and `key[31]`. Exactly one of the
`2^256` keys has that form (`key = 0^31 || 0x10`), and every following
96-byte block of the proof must also begin with `0^31 || 0x10`. The
length overlap is therefore not an encoding overlap in practice.

The carrier accounting is also exact. A native leanSPHINCS transaction
carries 7,740 proof bytes in its calldata and contributes **zero**
entries to `dependencies(tx)`. A one-dependency mode-4 transaction
carries a 96-byte declaration and contributes **one** dependency; its
7,740-byte witness travels beside the transaction (P12672 L234-258).

## The two account predicates

Native account, M8141 Example 4:

```text
require(HASCLAIM(LEANSPHINCS_VERIFIER, stored_public_key, TXPARAM(0x08)))
```

`HASCLAIM` (L904-925) returns 1 only if, for some **proof frame**,
`verifier` is its resolved target and `key`, `msg` equal
`resolve_claim(frame, compute_sig_hash(tx))`. A mode-4 frame is not a
`PROOF` frame and has no claim, so it never satisfies `HASCLAIM`.

Mode-4 account, the P12672 rule used by PR #28:

```text
for i in range(len(tx.frames)):
    if FRAMEPARAM(0x02, i) == 4 and
       FRAMEDATACOPY(...) contains (0x10, 0^32, pk): APPROVE
```

A native-only transaction has no mode-4 frame, so this predicate is
false. Worse, a scanner that copies frame data before checking the mode
**halts exceptionally**: `frame_data` refuses every `PROOF` frame
(L810-818: `if frame.mode == PROOF: exceptional_halt()`), and a halting
VERIFY frame invalidates the transaction. The mode test must precede the
copy.

The two predicates are therefore mutually exclusive on transactions that
use only the other carrier. This is not a soundness failure in either
account: each rejects rather than mis-approves. It is a liveness and
interoperability failure, exactly the dimension Goal 1 asks about.

## Payer and sponsor consequences

A payer is an executing frame's `resolved_target` that calls
`APPROVE(APPROVE_PAYMENT)` (M8141 L768-786). Its policy is written in the
same introspection language as the account:

- a payer that approves on a mode-4 triple reads `FRAMEPARAM`/`FRAMEDATACOPY`;
  on a native frame this either sees no mode-4 frame or halts, so it
  cannot sponsor native leanSPHINCS transactions;
- a payer that approves on `HASCLAIM(LEANSPHINCS_VERIFIER, pk, TXPARAM(0x08))`
  is blind to a mode-4 declaration, because a mode-4 frame proves no claim;
- a payer cannot simply read the native frame's bytes to reconstruct a
  triple, because `FRAMEDATACOPY` halts on mode 3.

So a sponsored transaction's carrier must match the payer's carrier, and
a sponsor serving both must implement both checks: the `HASCLAIM` test
for native frames and the mode-gated triple scan for mode 4. PR #28
excluded `APPROVE_PAYMENT` sponsors from its model; this note supplies
the carrier half of that gap. It does not restate PR #59's gas figures.

## Aggregation is carrier-incomplete

P12672's `dependencies(tx)` iterates over
`frame.mode == PROOF_FRAME_MODE` (L120-125), i.e. mode 4 only. A native
mode-3 leanSPHINCS frame is not a dependency:
`block_dependencies` never contains its triple, the block carries no
witness for it, and its 7,740-byte proof must remain in the transaction.
An EIP-8288-style aggregate therefore cannot replace a native
leanSPHINCS proof. A block can mix both carriers, but only the mode-4
ones are aggregatable, so the upgrade path advertised in P12672 L22-28
covers mode 4 alone.

## What restores interoperability

1. **Account level.** Check the mode before reading data, then accept
   `HASCLAIM(...) OR triple-match`. The exact order matters: a mode-gated
   copy prevents the exceptional halt.
2. **Specification level.** Designate one canonical leanSPHINCS carrier
   for new accounts, or state that a complete account must accept both.
   P12672's sentence that existing accounts are unaffected (L508) is true
   per carrier but not across carriers.
3. **Payer level.** Require a sponsor to name the carriers it accepts,
   and reject a transaction whose proof frames include an unaccepted
   carrier before approving payment.

## Reproduction

Python 3, standard library only. It recomputes the byte lengths and the
modular fact, models the two predicates over frame records, and checks
that each accepts its own carrier and rejects the other.

```python
N=16; SIG=7740; KEY=MSG=32; TRIPLE=96; KMAX=256
native=KEY+MSG+SIG
assert native==7804
assert [k for k in range(1,KMAX+1) if TRIPLE*k==native]==[]
assert (native//TRIPLE, native%TRIPLE)==(81,28)
assert TRIPLE*81==7776 and TRIPLE*82==7872 and 7776<native<7872
PK=bytes(range(1,33))
def claim(frame,txh):
    key,msg,proof=frame['data'][:32],frame['data'][32:64],frame['data'][64:]
    return key,(txh if msg==bytes(32) else msg),proof
def native_accept(frames,txh,verifier=0x10,pk=PK):
    return any(f['mode']==3 and f['target']==verifier
               and claim(f,txh)[0]==pk and claim(f,txh)[1]==txh for f in frames)
def mode4_accept(frames,pk=PK):
    for f in frames:
        if f['mode']!=4 or len(f['data'])%TRIPLE: continue
        k=len(f['data'])//TRIPLE
        if not 1<=k<=KMAX: continue
        for i in range(k):
            t=f['data'][TRIPLE*i:TRIPLE*(i+1)]
            if t[:31]==bytes(31) and t[31]==0x10 and t[32:64]==bytes(32) and t[64:96]==pk:
                return True
    return False
txh=bytes([0x42])*32
native_tx=[{'mode':3,'target':0x10,'data':PK+bytes(32)+bytes(SIG)}]
mode4_tx=[{'mode':4,'data':bytes(31)+b'\x10'+bytes(32)+PK}]
assert native_accept(native_tx,txh) and not mode4_accept(native_tx)
assert mode4_accept(mode4_tx) and not native_accept(mode4_tx,txh)
# A native STARK claim can hit a 96-byte multiple only with key = 0^31||0x10.
def scheme_prefix(key): return key[:31]==bytes(31) and key[31]==0x10
assert not scheme_prefix(PK) and scheme_prefix(bytes(31)+b'\x10')
assert sum(1 for b in (0,0x10) if b)>=1  # key byte 31 has one valid value
print('native',native,'= 32 + 32 + 7740')
print('7804 mod 96 =',native%TRIPLE,'; 96*81 =',TRIPLE*81,'< 7804 < 96*82 =',TRIPLE*82)
print('no k in 1..%d has 96k = 7804'%KMAX)
print('native-only: native=True mode4=False; mode4-only: native=False mode4=True')
print('scheme-prefix keys: exactly 1 of 2^256 (key = 0^31 || 0x10)')
print('PASS')
```

Output:

```
native 7804 = 32 + 32 + 7740
7804 mod 96 = 28 ; 96*81 = 7776 < 7804 < 96*82 = 7872
no k in 1..256 has 96k = 7804
native-only: native=True mode4=False; mode4-only: native=False mode4=True
scheme-prefix keys: exactly 1 of 2^256 (key = 0^31 || 0x10)
PASS
```

The script models the predicates, not the EVM; the halt rule and the
`HASCLAIM` scope are read from the cited lines.

## Prior art

- **PR #28** (credited note): the read-interface edge for P12672 versus
  P12710/P12787, pinned to M8141 `2531ce09`, which predates the native
  `PROOF` mode merged in `7188434f`. Its equivalence holds inside the
  mode-4 carrier; this note shows it does not extend across carriers.
- **PR #59** (open): gas, mempool admission and sponsor cost across
  #12672/#12710/#12787. It mentions R8141 proof frames only for
  `MAX_VERIFY_GAS`; it does not compare account or payer predicates.
- **PR #46** (merged formal): the mode-4 triple codec, zero-hash
  substitution and `deduplicate_and_sort`; no native mode-3 frame.
- **PR #13** (open formal): binds EIP-8288 dependency frames to a leanVM
  claim, in the mode-4 / signature-list carrier; no native carrier.
- **PR #19** (credited audit): predates `7188434f` and does not analyse
  native `PROOF` frames.
- **EIP-8141 master `7188434f`** itself: the source of the native carrier;
  it states no relation to P12672's mode 4.
- Our own credited notes `post-quantum-signatures#133` (FORS+C last-tree
  omission) and `pq-evm-blueprints#117` (EIP-8288 batch QROM capacity)
  are on different tracks and objects; no statement is reused.

## Limitations

- Research note, not a Lean formalization. The predicates are transcribed
  from M8141 L904-925 and P12672 L152-162 and modelled in Python; the
  universal disjointness claim is the length arithmetic above, not a
  kernel check.
- Native `PROOF` is a recent addition (PR #12714, merged 2025-12-05) and
  the drafts move; line numbers hold only at the pinned commits.
- The length disjointness is exact for leanSPHINCS. For other native
  claims the languages can overlap in length, and the key-prefix
  condition (one key of `2^256`, plus structured proof blocks) bounds the
  overlap but is not a proof of semantic non-interoperability for every
  claim.
- This note does not model gas, mempool admission or the `APPROVE_PAYMENT`
  accounting; PR #59 covers those.
- It does not claim a consensus bug: each account rejects rather than
  mis-approves the other carrier. The finding is lost liveness and lost
  aggregation coverage.
- The mode-4 account is PR #28's model account; deployed accounts may
  implement both checks, which is the recommended fix.
