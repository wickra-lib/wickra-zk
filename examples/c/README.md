# Wickra ZK — C / C++ examples

Prove, print the journal, verify. The C version embeds the proof into the `verify`
command as the string it came in, so it needs no JSON library; the C++ version does
the same through [`wickra_zk.hpp`](../../bindings/c/include/wickra_zk.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-zk-c --release
```

On Linux or macOS. The first build compiles the prover's kernels and takes a while;
`CC=clang CXX=clang++` makes it much shorter than g++.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/prove.c -I bindings/c/include -L target/release -lwickra_zk -lm -o prove
LD_LIBRARY_PATH=target/release ./prove        # macOS: DYLD_LIBRARY_PATH
```

## The examples

| Example | What it does |
|---------|--------------|
| `prove.c` | A minimal C example: prove a (strategy, candles) pair through the wickra-zk |
| `prove.cpp` | A minimal C++ example: prove a (strategy, candles) pair through the wickra-zk C ABI, print the public journal, then verify the proof and assert it holds. |

## Usage shape

Set `RISC0_DEV_MODE=1` before you start one of them. Without it the program makes a
real proof and prints nothing for many minutes. `ctest` runs both this way, and a
golden test beside them. The error codes are listed in
[`bindings/c/README.md`](../../bindings/c/README.md).
