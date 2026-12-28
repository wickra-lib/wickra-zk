# Wickra ZK examples — C#

`Prove/Program.cs` proves the strategy in [`specs/momentum.json`](../specs) over
[`data/BTCUSDT.csv`](../data) with the [C# binding](../../bindings/csharp),
verifies the result and prints the public journal. Linux or macOS:

```bash
cargo build -p wickra-zk-c --release
```

## Run

```bash
RISC0_DEV_MODE=1 dotnet run --project examples/csharp/Prove
```

CI runs it the same way and compares the report hash. Leave the variable out for a
real proof, and plan for the time it takes.

## The examples

| Example | What it does |
|---------|--------------|
| `Prove/Program.cs` | `prove`, then `verify` on the answer, then `verify: valid` or `INVALID`. |
