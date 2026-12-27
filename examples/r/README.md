# Wickra ZK examples — R

`prove.R` finds `specs/momentum.json` and `data/BTCUSDT.csv` relative to itself,
proves the pair and verifies the proof. With the package from r-universe you can
start it right away; with this checkout's [binding](../../bindings/r), after:

```bash
cargo build -p wickra-zk-c --release
export WKZK_INC="$PWD/bindings/c/include" WKZK_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKZK_LIB:$LD_LIBRARY_PATH"
R CMD INSTALL bindings/r
```

## Run

```bash
RISC0_DEV_MODE=1 Rscript examples/r/prove.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `prove.R` | The dev-mode run ends in seconds with `verify: valid`. Its receipt convinces nobody else; for that, drop the variable. |
