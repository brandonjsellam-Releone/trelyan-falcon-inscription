# Contributing

Contributions are welcome. This is an **open reference** for post-quantum
inscriptions on Algorand, published so any developer can study, reproduce, fork,
and improve the pattern.

## Project status (honest)

- **Reference implementation.** Contract suite 28/28 on LocalNet in CI (run 33836856910,
  2026-09-04); the 20/20 of 2026-06-01 was the earlier contract. TestNet app `770964251`'s approval program is
  byte-for-byte what the committed approval TEAL assembles to (deployed 2026-09-03, closing the `763809096`
  drift; the clear-state program is not compared) — see [`BLOCKERS.md`](BLOCKERS.md). **Not externally audited;
  not on MainNet.**
- **Currently solo-maintained** by Brandon J. Sellam. The project is actively
  **seeking a co-maintainer** (cryptography / Algorand smart-contract review).
  If that's you, open an issue or email **fondation@trelyan.ch**.

## Build & test

The pinned toolchain and full reproduction steps are in the README ("Reproduce")
and `THREAT_MODEL_AND_TRACEABILITY.md` §4. In short: PuyaPy 5.8.1 +
algorand-python on Python 3.13, algokit localnet (Docker), AVM target v12.

```
python contracts/falcon_det1024.py                         # signer self-test
(cd contracts && puyapy inscription.py --out-dir out --target-avm-version 12)
python -m pytest contracts/test_inscription.py -v          # 28 passed
```

The compile step runs **from `contracts/` with the bare filename**, and that is not a style
preference — the invocation is part of the artifact. puya writes the source path exactly as
typed into the emitted TEAL comments, and records it relative to the out-dir in the
`.puya.map`. Compiling from the repository root yields `// contracts/inscription.py:156`
where the committed artifact carries `// inscription.py:156`: 124 differing lines, every one
of them cosmetic. Use the pinned toolchain in `contracts/requirements-compile.txt`;
`contracts/verify_teal_matches_source.py` checks the result in CI and will tell you which
kind of difference you have produced.

## Reporting a defect

For an ordinary defect, search the [issue tracker](https://github.com/brandonjsellam-Releone/trelyan-falcon-inscription/issues)
for an existing report. Open an issue if you do not find one. Include the version
or commit, the relevant operating environment, what you expected, what you
observed and the smallest non-sensitive example that shows the difference.
For suspected security issues, follow the private reporting instructions in
[SECURITY.md](SECURITY.md).

## How to propose changes

1. **Open an issue first** for anything that changes protocol behavior, an
   invariant (I1–I5), or a check (C1–C5) — so the design discussion is public.
2. For fixes, send a PR. **Any behavior change must add or update a test** and
   keep the invariant -> test -> code traceability matrix in
   `THREAT_MODEL_AND_TRACEABILITY.md` accurate.
3. Keep claims precise and non-overstated (this is security/crypto tooling).

## Decision-making

Design decisions are recorded in the spec, threat model, and the review memos in
`contracts/` (`COMPILE_REVIEW`, `RED_TEAM_REVIEW`, `A1_RESOLUTION`). As the
project grows a co-maintainer and a foundation steward, governance will move to a
documented multi-maintainer model.

## Licensing

Inbound = outbound: contributions are accepted under the project's **MIT**
license (see `LICENSE`).

## AI-assistance transparency

Parts of the specification and documentation in this repository were drafted with
AI assistance and then human-reviewed and tested. We disclose this in the spirit
of NLnet's generative-AI policy; the cryptographic design choices and the
test-verified behavior are the human-reviewed source of truth.
