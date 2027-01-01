<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra ZK — prove a backtest zero-knowledge: on-chain-verifiable performance without revealing the data or the strategy" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/ci.svg)](https://github.com/wickra-lib/wickra-zk/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-zk)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-zk)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/license.svg)](https://github.com/wickra-lib/wickra-zk#license)

# Wickra ZK — Java

---

**Wickra ZK — for Java. `org.wickra:wickra-zk` — prebuilt native library inside the jar, no JNI, no system dependencies.**

JVM bindings for the `wickra-zk` deterministic zero-knowledge proof core over its
C ABI hub (FFM / Panama, `java.lang.foreign`). Create a stateless `Prover`, drive
it with command JSON (`prove`, `verify`, `version`) and read back
the response JSON — the same protocol as every other binding.

## Requirements

- Java 22+ on Linux or macOS, with `--enable-native-access=ALL-UNNAMED`. The jar has
  no Windows prover: RISC Zero cannot run there.
- Enough patience or cores for real proofs; `RISC0_DEV_MODE=1` in the environment
  of the JVM replaces them by quick placeholders for tests.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-zk</artifactId>
  <version>0.2.5</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-zk:0.2.5")
```

### Building from this repository (contributors)

```bash
cargo build -p wickra-zk-c
mvn -f bindings/java/pom.xml test
```

## Quick start

```java
import org.wickra.zk.Prover;

try (Prover prover = new Prover()) {
    String cmd = """
        {"cmd":"prove","spec":{"strategy":{...}},
        "candles":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}""";
    System.out.println(prover.command(cmd));
    // {"receipt":…,"journal":{"report_hash":"…","dataset_commitment":"…","guest_id":"…",…},"version":"…"}
}
System.out.println(Prover.version());
```

### API

`Prover` has `command(String)`, a static `version()` and `close()`. It is stateless,
so one instance may prove today and verify somebody else's proof tomorrow.

### Commands

The JSON of `prove`, `verify`, `commit` and `version` is specified in
[docs/ZK.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/ZK.md#the-command-envelope).
Whoever verifies should compare `dataset_commitment` with a `commit` over their own
candles: only that ties the proof to the data. A proof that does not hold comes
back as `{"ok":false,"error":"…"}`, without a Java exception.

## Benchmark

Neither the JVM nor the call into it shows in these figures: 1 056.6 s to prove 48
bars, 19.09 ms to verify, measured nightly with the Rust host
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-zk/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://zk.wickra.org/api/java>
- **Example:** [`examples/java/Prove.java`](https://github.com/wickra-lib/wickra-zk/blob/main/examples/java/Prove.java)
- **Why the proved report is the native one:** [DETERMINISM.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/DETERMINISM.md)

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
