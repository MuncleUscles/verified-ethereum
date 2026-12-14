# Contributing

## Prospective License (`CC0-1.0 OR MIT OR Apache-2.0`)

All new submissions merged on or after the adoption of `requireLicense: true` (protocol commit `4c80dadc7073df612006e5cb673d9873a8c0d321`) are licensed under **`CC0-1.0 OR MIT OR Apache-2.0`** (at the recipient's choice), enabling clean downstream reuse across `ethereum/EthLib` (`CC0-1.0`), `ZKNoxHQ/*` (`MIT`), and `leanEthereum/*` (`Apache-2.0`):

1. **Submission record (`research/submissions/<slug>.json`)**:
   Must include `"license": "CC0-1.0 OR MIT OR Apache-2.0"` inside `attribution`. (`pnp init` and `pnp ratchet-init` add this field automatically.)
2. **Source artifacts (`SPDX-License-Identifier`)**:
   Carry `SPDX-License-Identifier: CC0-1.0 OR MIT OR Apache-2.0` (or, where an Epoch 3 target pins a single upstream license, either `CC0-1.0 OR MIT OR Apache-2.0` or that upstream identifier).
3. **Developer Certificate of Origin / Grant Representation**:
   By signing and submitting a contribution with `"attribution": {"license": "CC0-1.0 OR MIT OR Apache-2.0", ...}`, you represent that you authored or have full authority to submit the work under `CC0-1.0 OR MIT OR Apache-2.0`, and accurately disclose any third-party or AI-assisted provenance.

## Historical Contributions

Submissions merged prior to this policy change keep their original pre-cutoff licensing terms (`Apache-2.0` unless stated otherwise in the artifact or upstream tracking issue) and remain valid for historical verification and dependency replay. Authors of earlier contributions may explicitly opt in via the repository's licensing confirmation thread.
