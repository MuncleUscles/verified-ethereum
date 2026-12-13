# EIP-8298 ECDSA retirement: the closure invariant, the two-version history, and composition gaps

Track `verified-ethereum`, Target 2 (README on main `d3671c3f`, L26-29). This is a non-formal note. It states the exact invariant behind "irreversible ECDSA retirement", checks it against every code-writing path in the pinned texts, and checks it again with an exhaustive finite model of both recent versions of EIP-8298.

## Pins

- **V1**: `EIPS/eip-8298.md` at `06f4e92e` (2026-12-04). This file is byte-identical at `ethereum/EIPs` master `2531ce09`.
- **V0**: the same file at its parent revision `c00232c6`.
- EIP-7702, EIP-7819, EIP-7851 and EIP-8141 are cited at master `2531ce09`.
- `ethereum/EthLib@212d502f` (paths under `EthLib/Execution/`).
- Line numbers refer to these revisions.

## 1. The invariant (holds in V0 and V1)

Let `R` be the set of codes that are nonempty and do not start with `0xEF`.

- **Sources are in `R`.** A valid `SETCODEFROM` source must hold such code (V1 L42-47; the same rule is in V0).
- **An account with code in `R` cannot originate a transaction.** Inclusion requires `codeHash = EMPTY_CODE_HASH` or `isValidDelegation code` (`Transactions/Inclusion.lean` L258).
- **It cannot be redelegated.** An authorization is accepted only if `code.size = 0 || isValidDelegation code` (`Transactions/Authorization.lean` L87; EIP-7702 L114, L193-194).
- `isValidDelegation` means 23 bytes starting `0xef0100` (`Evm/Delegation.lean` L39-41), so it never holds on `R`.

`R` is closed under every path that writes an account's code:

| Path | Effect on an account with code in `R` |
|---|---|
| EIP-7702 authorization | rejected (L87 above) |
| `SETCODEFROM` (V0, V1) | writes a source hash, which stays in `R` |
| `SETDELEGATE` (EIP-7819 L62, step 6) | halts on regular code |
| `SETSELFDELEGATE` (EIP-7851 L64-66) | halts on regular code |
| `CREATE` at the address | address collision, no write |
| `SELFDESTRUCT` (EIP-6780) | deletes only accounts created in the same transaction, never an EOA |
| EIP-8141 | exempts frame transactions from EIP-3607 (L1175) but writes no code to a sender that has regular code |

So once a write lands in `R`, ECDSA origination and EIP-7702 redelegation are impossible in every later state. EIP-8298 states this at V1 L95 and L250. This holds **whatever** the adopted code contains. The brief's precondition "template whose runtime contains no `SETCODEFROM`" (README L29) is not needed for retirement.

## 2. What the precondition actually buys, and it depends on the version

The precondition gives **immutability**: the account's code never changes again. That is a stronger property than retirement, and it holds in only one of the two versions.

- **V1 (holds).** Only an account's own code can adopt (L51-61). Code reached through `DELEGATECALL` or `CALLCODE` cannot, unless it has the account's own code hash (L61). L61 itself states that code without the instruction is never changed.
- **V0 (fails).** Adoption took effect immediately (V0 L75), and V0 L237 lets "delegated execution update the caller's account code". The model below finds the counterexample: an account adopts template `TL`, which has no `SETCODEFROM` but `DELEGATECALL`s library `LIB`, which does. `LIB` then rewrites the account's code.

The fix landed one day before this note. A Target 2 formalization should pin V1 and state the precondition as "own code has no reachable `0xA7`". "Runtime contains no `SETCODEFROM`" is not enough, because it ignores `DELEGATECALL` under V0.

## 3. Brief-versus-V1 conformance details

1. **`DELEGATECALL` is not categorically rejected.** The brief says "rejection under `DELEGATECALL`/`CALLCODE`" (L28). V1 compares by code hash (L61), so a frame entered by `DELEGATECALL` can adopt if its target holds the account's own code. One such target is a different clone of the same template. The model exhibits this.
2. **Commit point.** The brief says "end-of-transaction commit". Under V1 there are three commit points:
   - each top-level frame, including each EIP-8141 frame, which makes the write per frame within one transaction (L71-73);
   - protocol calls at one block access index (L75);
   - creation completion, for accounts under construction (L77, L85-89).
3. **Delegated EOAs.** The "own code" of a delegated EOA is its delegate's code (L56). Such an EOA adopts only if its delegate contains `SETCODEFROM`. Without the key it cannot change delegate (L173).

## 4. Composition gaps with EIP-7851 (both drafts)

EIP-7851 retires ECDSA differently: it writes an ECDSA-disabled indicator `0xef0101 || d`.

- **(a) Accounts under `0xef0101` can never adopt.** V1's own-code table (L53-57) treats only EIP-7702 indicators as delegations. Under that table, `0xef0101 || d` is "any other code", so it can execute `SETCODEFROM` only if the frame's code hash equals the account's `codeHash`. But such frames run `d`'s code (EIP-7851 L37), whose hash differs, so `SETCODEFROM` always halts.
- **(b) No tie-break for a same-frame double write.** An account under `0xef0100` can execute both `SETSELFDELEGATE` and `SETCODEFROM` in one top-level frame. Each EIP then writes its own pending code at that frame's end (EIP-7851 L75, V1 L71). Neither text orders the two writes, so the final code can be either regular code or `0xef0101 || d`. Retirement holds either way, but clients could diverge. If both EIPs advance, one of them needs a tie-break rule.

## 5. Boundary: retirement is protocol-level only

"Even for a quantum adversary holding the key" (README L29) covers origination and EIP-7702 only. EIP-8298 itself says that `ecRecover` users such as `permit` still recover the address (V1 L250). Pinned library code shows which common patterns are exposed:

| Library code | Accepts the retired key after adoption? |
|---|---|
| OZ `ERC20Permit.permit` (`b93ba9f5`, L58): `ECDSA.recover` only | yes |
| OZ `SignatureChecker.isValidSignatureNow` v4.9.6 (`dc44c9f1`, L24-29) and v5.0.0 (`932fddf6`, L22-26): ECDSA first, then ERC-1271 | yes |
| OZ `SignatureChecker` master (`b93ba9f5`, L32-38) and Uniswap Permit2 `SignatureVerification.verify` (`cc56ad0f`, L21-44): ECDSA only if `code.length == 0` | no |

So tokens with EIP-2612 `permit`, and any verifier built on OZ `SignatureChecker` up to v5.0.0, remain forgeable by a holder of the retired key. Permit2-style checks are not.

## Self-check

- **Invariant.** I re-derived it by reading each code-writing path listed above, and confirmed independently with the model's exhaustive reachability check for both versions.
- **V0 vs V1.** Diffing `c00232c6..06f4e92e` shows the deferred write and the own-code rule arrive together in `06f4e92e` ("Defer code change, adopt only from own code").
- **Library classification.** I re-read each cited function at its pinned commit.

## Limitations and counter-arguments

- The model abstracts code into classes and transactions into single actions. It is evidence, not a proof. The table in section 1 is the argument.
- Drafts move. EIP-7851 and EIP-7819 may never ship. Section 4 applies only if both drafts activate as written.
- Address-collision attacks on contract addresses are out of scope, and no client was run.
- The library table covers the cited code paths, not deployed bytecode.

## Reproduction

Run `python3 -I m.py` (standard library). It prints `TL` as immutable under `new` and changing under `old`, shows an accepted `DELEGATECALL`-frame adoption in V1, and ends with `PASS`. Fetch the texts with `git fetch https://github.com/ethereum/EIPs 06f4e92ed06a8a123e39df4e437119583b621e86 c00232c6` and run `git diff c00232c6 06f4e92e -- EIPS/eip-8298.md`.

```python
# Finite model of every code-writing path for one EOA E (EIP-8298 at 06f4e92e "new", at c00232c6 "old").
# Code classes: 'E' empty, ('D',t) delegation indicator to t, or a regular code name.
A7 = {'T1', 'MIG', 'LIB'}             # regular codes containing a reachable SETCODEFROM
DC = {'TL': 'LIB', 'T1': 'C1'}        # regular code -> account it DELEGATECALLs
CODE = {'T0': 'T0', 'T1': 'T1', 'TL': 'TL', 'LIB': 'LIB', 'MIG': 'MIG', 'C1': 'T1', 'Z': 'E', 'X': ('D', 'MIG')}
SRC = list(CODE)                      # candidate source / delegate accounts
reg = lambda c: c != 'E' and not isinstance(c, tuple)      # nonempty, not 0xEF-prefixed
def own(c):                           # E's "own code" (06f4e92e L53-57)
    return CODE[c[1]] if isinstance(c, tuple) else c
def steps(c, v):
    if c == 'E' or isinstance(c, tuple):  # 7702 auth (EthLib Authorization.lean L87) and 7819 SETDELEGATE step 6
        for t in SRC: yield f'auth->{t}', ('D', t)
        yield 'auth->0', 'E'
    o = own(c)
    for s in SRC:                      # SETCODEFROM(s) executed by E's own code
        if reg(o) and o in A7 and reg(CODE[s]): yield f'own SETCODEFROM {s}', CODE[s]
    lib = DC.get(o)                    # SETCODEFROM inside a DELEGATECALL frame
    if lib:
        allowed = (CODE[lib] == o) if v == 'new' else (CODE[lib] in A7)
        for s in SRC:
            if allowed and reg(CODE[s]): yield f'DELEGATECALL {lib} -> SETCODEFROM {s}', CODE[s]
    # SELFDESTRUCT (EIP-6780) and CREATE-at-E are no-ops: E is never created in the transaction.
def reach(c0, v):
    seen, todo, trace = {c0}, [c0], {c0: []}
    while todo:
        c = todo.pop()
        for lab, d in steps(c, v):
            if d not in seen: seen.add(d); trace[d] = trace[c] + [lab]; todo.append(d)
    return seen, trace
ecdsa_ok = lambda c: not reg(c)       # EIP-3607 as amended by 7702 (EthLib Inclusion.lean L258)
for v in ('new', 'old'):
    allc, _ = reach('E', v)
    adopted = [c for c in allc if reg(c)]
    # P1 retirement: from any adopted regular code, every reachable state is regular -> no ECDSA, no 7702.
    assert all(all(reg(d) and not ecdsa_ok(d) for d in reach(c, v)[0]) for c in adopted), v
    # P2 immutability of codes without SETCODEFROM.
    for c in adopted:
        if c not in A7:
            moved = reach(c, v)[0] - {c}
            print(v, c, 'immutable' if not moved else f'CHANGES via {reach(c, v)[1][sorted(moved)[0]]}')
    # P4 a delegated EOA adopts only if its delegate's code contains SETCODEFROM
    for t in SRC:
        can = any(reg(d) for _, d in steps(('D', t), v))
        exp = CODE[t] in A7 or (v == 'old' and CODE[t] in DC and CODE[DC[CODE[t]]] in A7)
        assert can == exp, (v, t)
print('new: adoption inside a DELEGATECALL frame:', [l for l, d in steps('T1', 'new') if 'DELEGATECALL' in l][:1])
print('PASS')
```
