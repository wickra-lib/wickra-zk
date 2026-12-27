# Fuzzing Wickra ZK

A verifier opens files from people it has no reason to trust. Both
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets go for the
parsers that see such a file first; the proof system behind them is RISC Zero's to
fuzz.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01   # pinned in ci.yml too
```

## Targets

| Target | What it exercises |
| --- | --- |
| `zkspec_parse` | `ZkSpec::from_json` must never panic on arbitrary input. |
| `journal_parse` | `ZkProof::from_json` must never panic on arbitrary input. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu zkspec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu journal_parse

# 30 seconds and out, the CI job's form:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu journal_parse -- -max_total_time=30
```

A file that is no proof has to come back as an `Err`. That it parses says nothing
yet: whether the receipt holds is decided by `verify`, which has its own tests.
