<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra ZK — prove a backtest zero-knowledge: on-chain-verifiable performance without revealing the data or the strategy" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/ci.svg)](https://github.com/wickra-lib/wickra-zk/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-zk)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/npm.svg)](https://www.npmjs.com/package/wickra-zk)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/license.svg)](https://github.com/wickra-lib/wickra-zk#license)

# Wickra ZK — Node.js

---

**Wickra ZK — for Node.js. `npm install wickra-zk` — prebuilt native binary, no system dependencies.**

Prove a backtest in zero knowledge from Node. The same command protocol crosses
every binding, so this front-end proves against the exact same zkVM guest as the
native CLI.

## Install

```bash
npm install wickra-zk     # Node.js 22+; linux-x64, linux-arm64, darwin-x64, darwin-arm64
```

On Windows npm installs the package without an addon and `require` fails; use WSL.
To verify only, on any system, take
[`wickra-zk-wasm`](https://github.com/wickra-lib/wickra-zk/tree/main/bindings/wasm).

## Quick start

```js
const { Prover } = require("wickra-zk");

const prover = new Prover();
console.log(JSON.parse(prover.command(JSON.stringify({ cmd: "version" }))));
```

### `command` is synchronous, and that is on purpose

For `prove` it blocks the event loop for **seconds to minutes**. Moving it to
the thread pool would not help: a zkVM proof is not IO, so it would occupy a
libuv worker for the same duration and starve everything else that needs one.

Run proofs in a worker thread or a separate process if the calling process has
to stay responsive.

### Errors

A malformed envelope or a failed proof throws, carrying the host's message.

## Benchmark

Verifying takes some 19 ms and may stay on the event loop. Proving is five orders of
magnitude away from that, 17.6 minutes for 48 bars on a four-core CI runner; the
bench and the hardware are described in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-zk/blob/main/BENCHMARKS.md).

## Documentation

- **API page:** <https://zk.wickra.org/api/node>
- **Example:** [`examples/node/prove.js`](https://github.com/wickra-lib/wickra-zk/blob/main/examples/node/prove.js)
- **Never accept a development proof:** [PROVING.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/PROVING.md)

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
