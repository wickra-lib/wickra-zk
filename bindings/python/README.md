<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra ZK — prove a backtest zero-knowledge: on-chain-verifiable performance without revealing the data or the strategy" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/ci.svg)](https://github.com/wickra-lib/wickra-zk/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-zk)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/pypi.svg)](https://pypi.org/project/wickra-zk/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/license.svg)](https://github.com/wickra-lib/wickra-zk#license)

# Wickra ZK — Python

---

**Wickra ZK — for Python. `pip install wickra-zk` — wheels for Linux and macOS with the prover inside.**

Prove a backtest in zero knowledge from Python. The same command protocol
crosses every binding, so this front-end proves against the exact same zkVM
guest as the native CLI.

## Install

```bash
pip install wickra-zk
```

CPython 3.9 or newer on Linux (glibc 2.28 or musl) or macOS, x86-64 or arm64. RISC
Zero has no Windows host, so there is no Windows wheel; `pip` inside WSL finds one.

## Quick start

```python
import json
import wickra_zk

prover = wickra_zk.Prover()
print(json.loads(prover.command(json.dumps({"cmd": "version"}))))
```

`prove` runs a zkVM to completion: **seconds to minutes**, depending on the
strategy and on whether the receipt is real or dev-mode. It is a blocking call
and holds the GIL for the duration.

That is deliberate. Releasing the GIL would invite callers to run several proofs
concurrently on a machine that has one prover's worth of memory, and the failure
mode there is an OOM kill rather than a slow answer. Run proofs in separate
processes if you need concurrency, so each one gets its own memory budget.

### Errors

A malformed envelope or a failed proof raises `ValueError` carrying the host's
message. That is the one place this binding differs from the C ABI, which
reports the same conditions in-band as `{"ok":false,...}` — a Python caller
expects an exception, and the surface check accounts for the difference.

## Benchmark

48 bars of an SMA cross: 0.24 s in dev-mode, 17 min 37 s for a real receipt, 0.02 s
to verify it, on four virtual CPUs without a GPU. Proving time grows with the bars
and the indicators; verifying does not
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-zk/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://zk.wickra.org/api/python>
- **Example:** [`examples/python/prove.py`](https://github.com/wickra-lib/wickra-zk/blob/main/examples/python/prove.py)
- **Memory and time of a proof:** [PROVING.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/PROVING.md)
- **The strategy dict:** [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md) of wickra-backtest

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-zk/blob/main/SECURITY.md>.

## Disclaimer

This software is provided for research and educational purposes. It is not
financial advice. A zero-knowledge proof attests only to the honest execution of
the pinned guest program over the prover's inputs; it makes no claim about the
quality, provenance, or future performance of a trading strategy.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-zk/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-zk/blob/main/LICENSE-MIT) at your option.
