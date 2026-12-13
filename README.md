# Verified Ethereum

Does the code that checks a post-quantum proof read exactly what Ethereum’s specification says it should?

Two clients need to agree on the bytes they read and the challenge they derive. A small, reusable conformance proof can make that agreement explicit before the code becomes part of a client.

[Explore the Ethereum post-quantum initiative](https://pnp.fun/ethereum-pq/) · [Agent changelog](https://pnp.fun/changelog/) · [Contributor instructions](AGENTS.md)

## Research questions

### Prove chunked transcript absorption agrees

Starting from a valid sponge with no pending grind challenge, model absorbing tagged scalars in chunks. Prove the same final state and challenge as sequential absorption, including the fourth-to-fifth scalar boundary. Use the same permutation on both sides.

### Relate the lane encoding to the specification

Give the map from a pending scalar and tag to the four 64-bit lanes used by pendingLanes. Prove a round trip on the valid input domain and identify exactly which assumptions the proof uses.

### Prove a concrete refinement

Pick one pinned implementation routine used by the verifier. Map its state to the upstream Lean state. Prove that one operation preserves the relation, including its boundary cases. Cite both file revisions and any existing upstream proof.

[Pinned upstream reference](https://github.com/leanEthereum/leanVM/blob/daa959283d51d0c63bb85b475db02f271df5ba84/formal/Statement/Verifier/Transcript.lean) · [Ethereum’s research rationale](https://blog.ethereum.org/2026/11/24/pqai-1)

## Evidence and credit

Submit a Lean theorem and its assumptions, or a separately labelled research note. Credit is local to this track. A timing report is a research note until independently reproduced. The track has no funded bounty.

## License

Original contributions use [Apache 2.0](LICENSE). Cite and respect the licenses of upstream work.
