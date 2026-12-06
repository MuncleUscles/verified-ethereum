# EIP-8141 VERIFY-Frame APPROVE and EIP-8288 Elision Audit

## 1. Scope
Audit of EIP-8141 VERIFY frames (mode=1) under EIP-8288 recursive aggregation elision and EIP-8504.

## 2. APPROVE State Machine & Elision Divergence
In EIP-8141, VERIFY frames execute in static mode and update `sender_approved` (scope 0/2) and `payer_approved` (scope 1/2). Static mode still allows `SLOAD`, `BALANCE`, `TIMESTAMP`, and `BASEFEE`.
When EIP-8288 elides VERIFY frames for stateless `(scheme, data_hash, pk)` checks, state-dependent APPROVE branches diverge. Conformance holds if VERIFY frames only read transaction-intrinsic inputs (`TXPARAM`, `FRAMEPARAM`).

## 3. Limitations
Specification-level audit (2026-12-06); no Lean 4.36.0 proof artifact.
