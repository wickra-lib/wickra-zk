<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra ZK — prove a backtest zero-knowledge: on-chain-verifiable performance without revealing the data or the strategy" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/ci.svg)](https://github.com/wickra-lib/wickra-zk/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-zk)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/license.svg)](https://github.com/wickra-lib/wickra-zk#license)

# Wickra ZK — R

---

**Wickra ZK — for R. `install.packages("wickrazk", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

R bindings for the `wickra-zk` deterministic zero-knowledge proof core, over its
C ABI hub (`.Call`). Create a stateless prover, drive it with command JSON
(`prove`, `verify`, `version`), read back the response JSON — the
same protocol as the CLI and every other binding.

## Install

From r-universe:

```r
install.packages("wickrazk", repos = "https://wickra-lib.r-universe.dev")
```

On Linux and macOS this compiles a little C and fetches the prover from the
release. There is no prover for Windows; use R inside WSL.

In the browser (webR, r-universe's WebAssembly build) the package **verifies**: `configure`
builds the C ABI from source without the prover, so `verify` and `commit` work and a `prove`
command answers that this build verifies only. Proving runs the zkVM and needs a native host.

### Building from this repository (contributors)

```bash
cargo build -p wickra-zk-c --release
export WKZK_INC="$PWD/bindings/c/include"
export WKZK_LIB="$PWD/target/release"
# ensure the shared library is on the loader path at run time
export LD_LIBRARY_PATH="$WKZK_LIB:$LD_LIBRARY_PATH"   # Linux
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

On macOS the variable is `DYLD_LIBRARY_PATH`.

## Quick start

```r
library(wickrazk)

prover <- wkzk_new()
cmd <- paste0(
  '{"cmd":"prove","spec":{"strategy":{...}},',
  '"candles":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}'
)
cat(wkzk_command(prover, cmd), "\n")
# {"receipt":…,"journal":{"report_hash":"…","dataset_commitment":"…","guest_id":"…",…},"version":"…"}
cat(wkzk_version(), "\n")
```

### Commands

[docs/ZK.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/ZK.md#the-command-envelope)
specifies the four commands. In webR only `verify`, `commit` and `version` work. An
answer with `"ok": false` carries its reason in `error`; R itself signals nothing.
Write the string `prove` returns to a file and that file is the proof.

## Benchmark

A dev-mode `prove`, which runs the backtest in the guest and proves nothing, takes a
quarter of a second for 48 bars. The real one took over a quarter of an hour on a
CI runner, and R cannot be interrupted meanwhile. Numbers:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-zk/blob/main/BENCHMARKS.md).

## Documentation

- **R API page:** <https://zk.wickra.org/api/r>
- **Example:** [`examples/r/prove.R`](https://github.com/wickra-lib/wickra-zk/blob/main/examples/r/prove.R)
- **Reading a journal:** [ZK.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/ZK.md)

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
