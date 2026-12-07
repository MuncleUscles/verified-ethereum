# EIP-8288 discard-set admissibility: the private `discards` input has no authorization condition, and `discard_hashes` is scheme-blind

**Track:** `verified-ethereum` · **Kind:** research note (not-formal) · **Date:** 2026-12-07
**Author:** @Richarito-777 · **Wallet:** `0x5Bb590707a90E280C5092A456f808A476bd71EdD`
**Scope:** `ethereum/EIPs`, `EIPS/eip-8288.md`, pinned at blob `4478997e2df763c121921fc63f160c948a1b91e1`. Line numbers refer to that revision.

## Prior art and the residual gap

This note is deliberately scoped to one object: the `discards` input of the EIP-8288 recursive STARK. Three open PRs already cover adjacent ground, and none covers this object.

- **PR #153** ("`get_deps_hash` drops the scheme byte: executable scheme-confusion attack and fix") already states that `get_deps_hash` omits the scheme byte, exhibits equal digests for `(LEANSPHINCS,H,P)` and `(LEANSTARK,H,P)`, and notes that `filterDiscards` keyed on `get_deps_hash([d])` removes a dependency of the other scheme. **Finding 2 below restates the second half of that observation only as it bears on `discards`; the scheme-omission finding itself is #153's.**
- **PR #129** proves the same omission formally and adds the `claimBytes` preimage-reversal lemma.
- **PR #270** proves that a *pruning* algorithm preserves the canonical support and that the discard choice is unique on available keys — an algorithmic statement about a supported key catalog, not a statement about what authorizes a discard.

The uncovered object is the authorization of a discard. The circuit admits any `discards`; the spec never says what a discard must be.

## 1. The definitions

- **Recursive STARK (L174–208).** Public inputs `[deps_hash, AGGREGATED_VK]` (L174); private inputs `[deps, witnesses, recursive_proofs, recursive_deps_list, discards]` (L176). `discard_hashes = { get_deps_hash([d]) : d ∈ discards }` (L202); `filtered_deps = deduplicate_and_sort([dep for dep in all_deps if get_deps_hash([dep]) ∉ discard_hashes])` (L203–L205); `assert get_deps_hash(filtered_deps) == deps_hash` (L208).
- **Block validity (L229, L232).** Rule 1: `block_deps_hash == get_deps_hash(dependencies(block))`, where `dependencies(block)` (L102–106) is built only from the transactions' frames and has **no discard input**. Rule 4: the proof verifies against `block_deps_hash`.
- **`get_deps_hash` (L159–165).** `DEPS_HASH(concat([t.data_hash + t.verification_key_hash for t in deps]))`; `DEPS_HASH` is `TBD` (L44).

Combining rule 1, rule 4 and L208 gives the implicit requirement

```
get_deps_hash(filtered_deps) = get_deps_hash(dependencies(block)).
```

Since each dependency contributes a fixed 64-byte chunk, the hash is injective on dependency lists and this is equivalent to `filtered_deps = dependencies(block)`. **The spec never states this invariant**, and `discards` is a private input, so no verifier that holds only the header and the proof can recompute `filtered_deps`.

## 2. Finding — `discards` is an unconstrained private input; "expired or invalid" is unimplemented

The circuit accepts `discards` as an arbitrary list of triples. Nothing in L174–L208 ties a discard to a condition. Three consequences follow from the text as written:

**(a) The stated semantics are not enforced.** Test Case 10 (L553–L555) describes discards as "expired or invalid objects" and asserts that the wrapper's `deps` and the block's `block_deps_hash` reflect the removal. The circuit has no expiration height, no invalidity proof and no mempool expiry root, so it cannot distinguish an expired dependency from a live one that a builder simply wishes to omit. A builder may discard any entry of `all_deps` and still satisfy L208, as long as `deps_hash` is the digest of the remainder.

**(b) The discard is invisible to verifiers.** Because `discards` is private (L176), a light client following the verification path of L460 can check `deps_hash == block_deps_hash` but cannot recompute `filtered_deps` or confirm that the removed entries were genuinely expired or invalid. The mechanism's soundness therefore rests on an unstated hash-equality invariant plus the honest choice of `discards`.

**(c) `discard_hashes` is scheme-blind, and the discard is defined on the digest.** `discard_hashes` is keyed by `get_deps_hash([d])` (L202), which — as PR #153 already notes — omits the scheme byte. Within this note's scope the operative consequence is that the discard set is a set of *digests*, not a set of *dependencies*: the membership test `get_deps_hash([dep]) ∉ discard_hashes` (L203) is invariant under replacing a dependency by another scheme's triple with the same `data_hash` and `verification_key_hash`. A discard intended for one scheme therefore silently removes the other scheme's dependency with the same 64-byte payload, or fails to remove the intended one. PR #153 presents this as an attack on the scheme byte; here it is recorded as a property of the discard mechanism that the spec's Test Case 10 does not account for.

The hash equality of §1 prevents a builder from silently dropping a *declared* dependency without changing `block_deps_hash`, so (a) is not a censorship exploit in the direct sense: the block digest still commits to the surviving set. It is a completeness gap — the spec defines a discard mechanism whose admissibility predicate, provenance and verifier-side recomputation are all undefined, while its own test case claims semantics the circuit does not implement.

## 3. What the spec should state

1. Make `discards` a **public** input, or bind it to a public block-level expiration/invalidity commitment, so any verifier can recompute `filtered_deps` and confirm it equals `dependencies(block)`.
2. Define the admissibility predicate for a discard (expiration height, invalidity proof, or mempool expiry root) and enforce it in the circuit.
3. State explicitly that `discards` may only remove entries not declared by any included transaction, equivalently `filtered_deps = dependencies(block)`.
4. Key the discard set on the full triple `(scheme, data_hash, verification_key_hash)` rather than on `get_deps_hash([d])`, or include `scheme` in `get_deps_hash` (PR #153's fix), so a discard is scheme-specific.

## 4. Limitations

Non-formal note: it proves no new theorem and formalizes nothing in Lean. EIP-8288 is a draft with `DEPS_HASH` and `AGGREGATED_VK` `TBD` (L43–L44), so these are specification-completeness issues, not exploits against a deployed network; the hash-equality invariant already blocks the most direct censorship reading. I did not build the reference implementation or the recursive circuit. I checked all 100 open `verified-ethereum` PR titles on 2026-12-07 and read the claims of #153, #129, #270 and #218; the other four tracks' repositories were not searched exhaustively. Finding 2(c) overlaps #153's scheme-confusion result and is included only to document the discard-set consequence.
