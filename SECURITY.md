# Security Policy

## Supported versions

Security fixes are applied to the latest release, `0.2.4`.

| Version | Supported |
|---------|-----------|
| `0.2.4` (latest) | ✅ |

## Reporting a vulnerability

Please report security issues privately through GitHub's
[private vulnerability reporting](https://github.com/wickra-lib/wickra-zk/security/advisories/new).
Do not open a public issue for a suspected vulnerability.

We acknowledge a report within 5 working days and aim to provide a remediation
timeline after triage.

## Where the `GUEST_ID` you pin should come from

Each release carries the guest program, `wickra-zk-guest.bin`, and its image id,
`guest-image-id.json`. Both are attested, as are the crates, wheels, sdist, NuGet
packages, jar and C ABI archives:

```bash
gh attestation verify guest-image-id.json --repo wickra-lib/wickra-zk
```

How to read the answer, the npm provenance, the signed tag and the rules for
dependencies are on
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).

## Trust model — what a proof does and does not attest

A wickra-zk receipt proves that the pinned guest program (identified by its
`GUEST_ID`) executed honestly over the prover's inputs and committed the
resulting journal. Two consequences matter for security:

- **A proof reveals only the journal** — the public `report_hash` and metrics.
  The private OHLCV data and strategy internals are guest inputs and are never
  exposed by the receipt.
- **Report soundness relies on the pinned `GUEST_ID`.** A verifier must check the
  receipt against the *expected* image ID. Verifying against an attacker-supplied
  image ID proves nothing about the honest engine — it only proves that *some*
  program ran. Always pin and check the `GUEST_ID` you trust.

A receipt produced in **dev-mode** (`RISC0_DEV_MODE=1`) is a fast fake and is
**not** cryptographically sound; never treat a dev-mode receipt as a real proof.
