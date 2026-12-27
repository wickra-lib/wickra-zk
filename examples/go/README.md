# Wickra ZK examples — Go

`prove.go` turns `specs/momentum.json` and `data/BTCUSDT.csv` into a proof and
checks it. The example's module points at [`bindings/go`](../../bindings/go) of this
checkout, so the prover you build goes into its `lib/`:

```bash
cargo build -p wickra-zk-c --release
mkdir -p bindings/go/lib/linux_amd64       # or linux_arm64, darwin_amd64, darwin_arm64
cp target/release/libwickra_zk.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && RISC0_DEV_MODE=1 go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `prove.go` | Prints version, guest id, report hash and verdict, then the journal. The hash is the one every other language prints. |
