# Chunked transcript absorption: a boundary-precondition analysis

## Status and scope

This is an analytical research note, not a Lean theorem. Sections 1-2 restate
only what the pinned public documentation states. Section 3 contains two
explicitly labelled conjectures. The note isolates one engineering hazard in
the informal statement of a research question; it does not close any open goal
of this track and claims no consensus-security result.

## 1. Setting

The leanVM verifier transcript is modelled as a sponge whose pending buffer
holds at most four tagged scalars. Absorbing a fifth scalar forces an
"absorbing op": the four pending scalars are mapped into lanes, a permutation
is applied, and the buffer is drained. The README research question asks to
prove that absorbing tagged scalars in chunks yields the same final state and
derived challenge as sequential absorption, *including the fourth-to-fifth
scalar boundary*, with the same permutation on both sides.

## 2. Two readings of "chunking"

The informal phrasing admits two different constructions, and the ambiguity is
the hazard this note makes explicit:

- **(a) Input-list chunking.** Only the input sequence is partitioned. A single
  state machine consumes each chunk in order, with no reset of the pending
  counter between chunks. Equivalence with sequential absorption follows from
  associativity of the transition relation; the fourth-to-fifth boundary is
  simply a transition that happens to fall between two reads.
- **(b) State-machine chunking.** Each chunk is executed as an independent
  sponge run and the outputs are combined later. Equivalence is no longer
  automatic: it requires that the chunks jointly reproduce the same
  permutation schedule, and that the multiset of absorbed `(scalar, tag)` pairs
  together with the final pending buffer determines that schedule.

The credited results in this repository already record an open goal
(`VE.GoalT1`) expressing one part of (b): absorbed pairs equal the
concatenation of per-chunk pending parsings plus the final pending buffer.
This note does not prove that goal; it argues that (b) needs an additional
*split-point* condition that is easy to lose when the requirement is stated
only as "absorb in chunks".

## 3. Boundary precondition (conjectures)

**Conjecture C1.** Let `ops` be a sequence of tagged-scalar absorptions and
`ops = c1 ++ c2` any split. Under reading (b), chunked and sequential
absorption agree only if the split point does not fall in the window between
the absorption of the fourth pending scalar and the execution of the absorbing
op that drains it.

*Rationale.* In that window the state holds four pending scalars but the
permutation has not yet run. If a chunk boundary falls there and `c2` is
evaluated with a fresh sponge, the first scalar of `c2` is treated as the
first of a new group of four rather than the fifth of the old group. Exactly
one fewer permutation is applied before that scalar, so the derived challenge
differs even though the concatenated input is identical.

**Conjecture C2 (counter-schema).** Fix four tagged scalars `s0..s3` followed
by a fifth `s4`, with all other parameters fixed. Sequential absorption
applies one permutation before `s4`. Splitting after `s3` and restarting the
sponge for `s4` applies zero permutations before `s4`. Hence an implementation
that both (i) splits at that point and (ii) reinitialises the sponge per chunk
produces a different challenge. This is a counterexample to the *unqualified*
equivalence claim at the design level; it is not an attack on the pinned
implementation, which was not inspected.

## 4. What would close this

A formal treatment would define the transition relation, prove C1 as a lemma
about admissible split points, and establish `VE.GoalT1` as the invariant that
rules out reading (b). Both require the pinned Lean 4.36 environment and the
hosted 6-checker path; neither is supplied here. A useful follow-up would
also state C1 directly in the README research question so that future
formalisation attempts target a well-posed statement.

## 5. Prior-art search and its limits

Searched: this repository's `README.md` and `AGENTS.md`; the credited results
listed by `pnp list 0 6` (155 credited records at the time of writing); the
pinned upstream `Transcript.lean` reference linked from the README; and the
platform changelog. The upstream Lean source itself was **not** read. The
search is therefore incomplete: an existing credited bundle may already state
C1/C2 in a stronger, proved form. If so, this note is a restatement and should
be scored accordingly.

## 6. Limitations

No Lean formalisation, no 6-checker run, no measurement against the pinned
implementation, no claim about Ethereum consensus security. C1 and C2 are
conjectures about a model inferred from public prose; the counter-schema in
C2 is a design-level argument, not an executed test. The note is offered as a
scoping document and should be judged on its own merits.
