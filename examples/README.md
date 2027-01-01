# Wickra ZK examples

One runnable example per language, all proving the same inputs: the strategy
in `specs/momentum.json` over the candles in `data/BTCUSDT.csv`.

## What every example prints

These four lines, then the journal. The hash is the same in every language, and CI
compares it:

```text
wickra-zk 0.2.5
guest_id: <the image id the host pins -- see the release notes>
report_hash: 1ec948078c8a02f92a0e7d28f9845a84f89aa1e1d0f87449c01389dd16dd6a53
verify: valid
```

## Run (dev-mode)

Dev-mode produces a fast, **unsound** receipt -- right for a demo, never for a
real attestation. Without `RISC0_DEV_MODE=1` every example runs the real
prover, in-process, and takes minutes. All commands are for the repository root,
on Linux or macOS:

```bash
export RISC0_DEV_MODE=1
```

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | In-process: build a `ZkSpec`, `prove`, `verify`, print the journal. |

## C / C++ — `examples/c/`

```bash
cargo build --release -p wickra-zk-c
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `prove.c` | Proves an EMA cross over twelve candles written into the source, then verifies it. |
| `prove.cpp` | The same through the C++ wrapper. |

## C# — `examples/csharp/`

```bash
cargo build --release -p wickra-zk-c
dotnet run --project examples/csharp/Prove
```

| Example | What it does |
| --- | --- |
| `Prove/Program.cs` | One `Prover`, two commands, the journal as indented JSON. |

## Go — `examples/go/`

```bash
cd examples/go && go run .      # the C ABI library in bindings/go/lib/, see its README
```

| Example | What it does |
| --- | --- |
| `prove.go` | Reads both files, leaves the dataset commitment to the host, proves and verifies. |

## R — `examples/r/`

```bash
Rscript examples/r/prove.R      # with wickrazk installed
```

| Example | What it does |
| --- | --- |
| `prove.R` | The same in R, on the strings the package takes and returns. |

## Java — `examples/java/`

[`java/README.md`](java/README.md) has the three commands it takes.

| Example | What it does |
| --- | --- |
| `Prove.java` | The same in Java, a single class without a build file. |

## Python — `examples/python/`

```bash
pip install wickra-zk
python examples/python/prove.py
```

| Example | What it does |
| --- | --- |
| `prove.py` | Loads spec and candles into dicts, proves, verifies, prints the journal. |

## Node.js — `examples/node/`

```bash
( cd examples/node && npm install )
node examples/node/prove.js
```

| Example | What it does |
| --- | --- |
| `prove.js` | Compares the journal `verify` decodes with the one that came with the proof. |

## WASM — `examples/wasm/`

A browser verifies, it does not prove; dev-mode plays no part here.

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # http://localhost:8000/examples/wasm/verify.html
```

| Example | What it does |
| --- | --- |
| `verify.html` | Fetches a real golden receipt and decodes its journal -- see [`wasm/README.md`](wasm/README.md). |

## Example datasets

| Path | Contents |
|------|----------|
| `specs/` | Valid `StrategySpec`s (`momentum`, `mean_reversion`, `crossover`). |
| `data/` | Deterministic OHLCV series (`BTCUSDT.csv`, `ETHUSDT.csv`), `ts,open,high,low,close,volume`. |

The proofs the tests check, one of them a real one, are in [`../golden/`](../golden).

## From the CLI

Equivalently, with the `wickra-zk` binary:

```bash
wickra-zk prove --spec examples/specs/momentum.json --data examples/data/BTCUSDT.csv --out proof.json --dev
wickra-zk verify --proof proof.json
```

> Dev-mode (`--dev` / `RISC0_DEV_MODE=1`) is for demos only. Verifiers must
> reject dev-mode receipts in production -- see [`../SECURITY.md`](../SECURITY.md).
