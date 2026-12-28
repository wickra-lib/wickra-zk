# Wickra ZK examples — Java

`Prove.java` takes the path of this `examples` directory as its argument and proves
`specs/momentum.json` over `data/BTCUSDT.csv` with the
[Java binding](../../bindings/java). Build prover and classes first:

```bash
cargo build -p wickra-zk-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

From the repository root; CI does exactly this:

```bash
javac -cp bindings/java/target/classes examples/java/Prove.java -d examples/java/out
RISC0_DEV_MODE=1 java --enable-native-access=ALL-UNNAMED \
     -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Prove examples
```

## The examples

| Example | What it does |
|---------|--------------|
| `Prove.java` | Proves, verifies, and prints the journal a verifier would see: hash, commitment, Sharpe, PnL, trades. |
