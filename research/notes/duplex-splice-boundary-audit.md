# Exhaustive Boundary-State Audit of `normalize 0 false` Splice Ambiguity and Minimal Stage Barriers

## Scope
This research note audits the finite-state boundary behavior of `normalize 0 false` from `leanVM@d3228718` (`formal/Statement/Verifier/Transcript.lean`) across sequential multi-stage verifier composition (`ops1 ++ ops2`), complementing PR #76 (Rust sponge refinement) and open PR #211 (formal Lean barrier proof) with an exhaustive computational boundary-state classification.

## Finite-State Model
We model the 10-state machine `(n, g) in {0..4} x {false, true}` over operations `O` (`.observe`), `S` (`.sample`), and `G` (`.grind`), applying the `GoalT3` deletion rule: drop `S` iff `n = 4`, `g = false`, and the immediately following operation absorbs (`O`).

## Exhaustive Enumeration Results (`|ops1| <= 5`, `|ops2| <= 3`)
- **Total splice non-homomorphisms** (`normalize(ops1 ++ ops2) != normalize(ops1) ++ normalize(ops2)`): **60** pairs.
- **Minimal witness:** `ops1 = "OOO"`, `ops2 = "OSO"`.
  - `normalize(ops1 ++ ops2) = "OOOOO"`
  - `normalize(ops1) ++ normalize(ops2) = "OOOOSO"`
  - Mechanism: `ops1` reaches `(n=4, g=false)` and ends with `S`; in isolation `S` is retained, but when spliced with `ops2` starting with `O`, the lookahead deletes `S`.

## Minimal Stage-Barrier Audit
Testing candidate separators `B` for strict homomorphism `normalize(ops1 ++ B ++ ops2) == normalize(ops1) ++ normalize(B) ++ normalize(ops2)` across all `14157` pairs:
- Single `.sample` (`B = "S"`): **78** violations (fails when `ops1` ends at `n=4, g=false` and `ops2` starts with `O`).
- Single `.grind` (`B = "G"`): **23** violations (does not reset `pending.length` across stage boundaries; e.g., `ops1="OOO"`, `ops2="OSO"`).
- `.grind` + `.sample` (`B = "GS"`): **0** violations (forces `g = true` before `.sample`, preventing lookahead deletion and resetting `(n, g)` to `(0, false)`).

## Limitations
This is a non-formal finite-state research note (`kind: "research-note"`). No Lean 4 theorem is claimed; results are verified over bounded lengths (`|ops1| <= 5`, `|ops2| <= 3`) on the abstract 3-op model of `normalize`.
