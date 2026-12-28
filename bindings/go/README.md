<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra ZK — prove a backtest zero-knowledge: on-chain-verifiable performance without revealing the data or the strategy" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/ci.svg)](https://github.com/wickra-lib/wickra-zk/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-zk)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-zk-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/license.svg)](https://github.com/wickra-lib/wickra-zk#license)

# Wickra ZK — Go

---

**Wickra ZK — for Go. `go get github.com/wickra-lib/wickra-zk-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

[Wickra ZK](https://github.com/wickra-lib/wickra-zk) runs the deterministic `wickra-backtest` engine inside a RISC Zero zkVM guest and turns the receipt into a proof of the report's hash and headline metrics that reveals neither the candles nor the strategy. This package is the Go binding: it consumes the C ABI hub through cgo and exposes the `Prover` handle with the same JSON command envelope as every other binding.

## Install

```bash
go get github.com/wickra-lib/wickra-zk-go
# linux and darwin, amd64 and arm64; cgo, so with a C compiler.
# GOOS=windows does not link: the prover does not exist there.
```

### Building from this repository (contributors)

```bash
cargo build -p wickra-zk-c --release                 # the prover, about half an hour the first time on four cores
mkdir -p bindings/go/lib/linux_amd64                 # your GOOS_GOARCH
cp target/release/libwickra_zk.so    bindings/go/lib/linux_amd64/   # Linux
cp target/release/libwickra_zk.dylib bindings/go/lib/darwin_arm64/  # macOS (arm64)
cd bindings/go && RISC0_DEV_MODE=1 go test ./...
```

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-zk-go"
)

func main() {
	p := wickra.New()
	defer p.Close()

	cmd := `{"cmd":"prove","spec":{"strategy":{...}},` +
		`"candles":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}`

	proof, err := p.Command(cmd)
	if err != nil {
		panic(err)
	}
	fmt.Println(proof) // {"receipt":…,"journal":{"report_hash":"…","dataset_commitment":"…","guest_id":"…",…},"version":"…"}
	fmt.Println(wickra.Version())
}
```

### Commands

`prove`, `verify`, `commit` and `version`; what each one takes and answers is
specified in
[docs/ZK.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/ZK.md#the-command-envelope).
Store the answer of `prove` as it is: that string is the `proof` a `verify` wants.
`Command` returns when the zkVM is done, so give a proof its own goroutine.

Domain errors are reported in-band as `{"ok":false,"error":"…"}`; the Go
`error` is reserved for ABI-level failures (a null argument, a caught panic).

## Benchmark

With `RISC0_DEV_MODE=1` the guest runs without being proved, 237 ms for 48 bars:
that is what your tests should use. The real proof of the same bars is a matter of
17 minutes on a small machine
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-zk/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://zk.wickra.org/api/go>
- **Example:** [`examples/go/prove.go`](https://github.com/wickra-lib/wickra-zk/blob/main/examples/go/prove.go)
- **Recipes:** [Cookbook.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/Cookbook.md)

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
