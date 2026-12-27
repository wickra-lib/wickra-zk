<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra ZK — prove a backtest zero-knowledge: on-chain-verifiable performance without revealing the data or the strategy" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/ci.svg)](https://github.com/wickra-lib/wickra-zk/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-zk)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/nuget.svg)](https://www.nuget.org/packages/Wickra.Zk)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-zk/license.svg)](https://github.com/wickra-lib/wickra-zk#license)

# Wickra ZK — C#

---

**Wickra ZK — for C#. `dotnet add package Wickra.Zk` — prebuilt native library, no system dependencies.**

Prove from .NET that a strategy earned what you say it earned, and hand over the
proof instead of the strategy. `Prover.Command` also verifies proofs you are given.

## Install

```bash
dotnet add package Wickra.Zk     # .NET 8; linux-x64, linux-arm64, osx-x64, osx-arm64
```

There is no Windows runtime in the package, because RISC Zero has no Windows host.
The project restores on Windows, but `new Prover()` needs WSL or a Linux container.

### What travels with the package

`Wickra.Zk` itself is the managed assembly alone. The prover is about 90 MB per
platform, and NuGet.org takes no package above 250 MB, so each platform has one of its
own: `Wickra.Zk.runtime.linux-x64`, `.linux-arm64`, `.osx-x64` and `.osx-arm64`.
`Wickra.Zk` depends on all four in the same version. You reference only it; a restore
fetches all four, and .NET loads the one for the machine it runs on. To ship just one,
publish for it: `dotnet publish -r linux-x64`.

The license stands in the package as the expression `MIT OR Apache-2.0`; both texts are
in the [repository](https://github.com/wickra-lib/wickra-zk).

### Building from this repository (contributors)

```sh
cargo build -p wickra-zk-c --release              # the tests load it from target/release
RISC0_DEV_MODE=1 dotnet test bindings/csharp
```

## Quick start

Ask for the pinned guest first: its `guest_id` is what a verifier of your proof
has to have pinned as well.

```csharp
using Wickra.Zk;

using var handle = new Prover();
string response = handle.Command("""{"cmd":"version"}""");
Console.WriteLine(response);
```

A `prove` command blocks the calling thread until the proof is done. In an ASP.NET
service put it on a queue; `verify` is quick enough for a request handler. One
`Prover` can serve both, and `using` frees it.

## Benchmark

`verify` takes about 19 ms whatever the strategy; `prove` took 1 057 seconds for 48
bars on four virtual CPUs. More cores shorten the second, not the first. See
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-zk/blob/main/BENCHMARKS.md).

## Documentation

- **C# API page:** <https://zk.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Prove/Program.cs`](https://github.com/wickra-lib/wickra-zk/blob/main/examples/csharp/Prove/Program.cs) proves and verifies `momentum.json`
- **Development and production proofs:** [PROVING.md](https://github.com/wickra-lib/wickra-zk/blob/main/docs/PROVING.md)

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
