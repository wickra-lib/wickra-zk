# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.5] - 2027-01-01

Every wickra-zk before this release accepts forged proofs. Update, and make every
proof you rely on anew: a proof made by an earlier version does not verify here.

### Security

- **RISC Zero 3.2.0, for RUSTSEC-2026-0743, RUSTSEC-2026-0744, RUSTSEC-2026-0745 and
  RUSTSEC-2026-0746.** In RISC Zero up to 3.1.0 a prover can make a receipt that
  verifies for a false statement: any journal, under any image id. Here that means a
  proof of a Sharpe ratio, a PnL or a trade count that no backtest ever produced, and
  `verify` accepts it.
  - **Affected:** every published version, 0.1.0 to 0.2.4, in every language. What is
    affected is the verifier, so checking an old proof again with an old version says
    nothing about it.
  - **What to do:** update the verifying side first, then the proving side, and
    prove again whatever you still rely on. There is no workaround in the old versions.
  - **Old proofs are refused.** RISC Zero's circuits changed, so a receipt made by
    0.2.4 or earlier does not verify here, honest or not, and a receipt made here does
    not verify in an earlier version. The format of the proof file is the same.

### Changed

- **`risc0-zkvm` 3.1 -> 3.2 is the floor** in the workspace and the guest manifest, so
  no build can resolve a version that accepts forged receipts. `risc0-groth16` moves
  to 3.0.7, the rv32im, recursion and keccak circuits to 4.2.0, `risc0-build` to
  3.0.8, and the pinned toolchain in CI to 3.2.0.
- **The guest is rebuilt on RISC Zero 3.2.0** from the `guest-build` job's
  reproducible artefact, and the image id moves from `60d7f142…` to
  **`fec692e62c5859791d4550597f09fb0885fbbca6f3707520a92f662b2660b1dd`**. Whoever pins
  the image id pins this one. The committed real receipt
  (`golden/proofs/momentum.json`) is proved anew for it; its journal is unchanged
  apart from the `guest_id` it carries.

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.3 ->
  =0.2.4, `wickra-proof-core` =0.2.3 -> =0.2.4 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **The guest follows them too.** Its manifest pins and lock take the same
  releases, so the guest is rebuilt from the `guest-build` job's reproducible
  artefact and the image id moves from `5ad278be…` to
  **`60d7f14277ebc17628e3df7cb6a27884d4cea7001cf06067f5f7c50a7ab3eba8`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest; its journal is unchanged apart from the `guest_id` it carries.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say where the packages run.** Several promised Windows binaries;
  RISC Zero's prover has no Windows host, and every native package is for Linux and
  macOS. Node.js 22 is required, not 20, and the benchmark section has figures. The
  C# README names the four runtime packages that carry the prover.
- **Dependency updates from Dependabot (#121-#124):** `@napi-rs/cli` 3.11.1 and
  `es-toolkit` 1.54.0 in the Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0
  and thirteen GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229. The guest and its builder take `serde_json` 1.0.157 as well:
  the guest parses the strategy a prover hands it.
- **`ark-crypto-primitives` 0.5.1 in every lock file that has it
  (RUSTSEC-2026-0664).** 0.5.0 accepted a Merkle multi-proof in which only the
  first opening was valid. It reaches this repository through risc0's Groth16 path.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.2 ->
  =0.2.3, `wickra-proof-core` =0.2.2 -> =0.2.3 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **The guest follows them too.** Its manifest pins and lock take the same
  releases, so the guest is rebuilt from the `guest-build` job's reproducible
  artefact and the image id moves from `fef4cbda…` to
  **`5ad278bee6b82dae94185172b19ea8b578027662fd1c9bce6ad8dd5cc6e70b7b`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest; its journal is unchanged apart from the `guest_id` it carries.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.1 ->
  =0.2.2, `wickra-proof-core` =0.2.1 -> =0.2.2 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 161 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; correct the action version comments Dependabot
  left behind; run every entry on the family's schedule and cooldown; gate the
  native library size wickra-zk-go ships in git; use setup-java's *-env-var
  inputs.
- **The locks follow wickra-core 2.2.0, wickra-backtest and wickra-proof-core
  0.2.2 and the risc0 3.1 line.** The guest manifest and lock move with them,
  so the guest is rebuilt from the `guest-build` job's reproducible artefact and
  the image id moves from `5ec10864…` to
  **`fef4cbda4a98ab162d6c2c0b155938cf897c2d7fada46b7f653095c15f1687c9`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest; its journal is unchanged apart from the `guest_id` it carries.
- **The Python extension module function has a plain Rust name** with
  `#[pyo3(name = "_wickra_zk")]`, since clippy on Rust 1.100 denies
  `used_underscore_items` on the code `#[pymodule]` generates. The module is
  still `wickra_zk._wickra_zk`.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **quinn-proto 0.11.19** in the lockfile, for RUSTSEC-2026-0523 and
  RUSTSEC-2026-0524: a `MAX_STREAM_DATA` frame could open streams beyond the
  limit, and a long Retry token could panic or exhaust memory in a QUIC client.
- **quinn-udp 0.5.16** in the lockfile, for RUSTSEC-2026-0538: the receive loop
  could spin after a truncated datagram.
- **Assessed as not affecting this project:** RUSTSEC-2026-0574,
  RUSTSEC-2026-0575, RUSTSEC-2026-0576, RUSTSEC-2026-0577, RUSTSEC-2026-0578,
  RUSTSEC-2026-0579, RUSTSEC-2026-0580, RUSTSEC-2026-0581, RUSTSEC-2026-0582.
  heapless < 0.9.4 reaches this graph only through postcard 1.1 (risc0-binfmt);
  it uses heapless::Vec/String of u8, and none of the affected APIs
  (SortedLinkedList, Spsc, IndexMap, Deque, HistoryBuf, the pools, vec::IntoIter
  dropping a panicking element) is used. postcard 1.x has no release on heapless
  0.9; remove when it does.
- **Exceptions withdrawn:** RUSTSEC-2026-0367, RUSTSEC-2026-0368,
  RUSTSEC-2026-0369, GHSA-qwgh-2vcv-g2f7 -- no lockfile carries an affected
  version any more.
- **zip leaves the graph, and with it every zip waiver.** risc0-zkvm 3.0.6,
  risc0-groth16 3.0.5 and risc0-circuit-recursion 4.0.5 were yanked;
  risc0-zkvm 3.1.0 with the 4.1 circuits ships the recursion kernels as crates
  instead of downloading and unpacking them, so zip 2.4.2 (RUSTSEC-2026-0367,
  -0368, -0369, -0429, -0545, -0548, GHSA-m665-v7pm-7grj, GHSA-8hxf-qr8p-62x4)
  and the build-script download that panicked on the MSRV floor are gone. The
  zip entries are removed from `deny.toml` and `osv-scanner.toml`.
- **url 2.5.9, rustix 1.1.6, quinn-proto 0.11.19 and quinn-udp 0.5.16** close
  RUSTSEC-2026-0592, -0486, -0523, -0524 and -0538.
- **heapless 0.7 and chrono are waived with reasons.** heapless < 0.9.4
  (RUSTSEC-2026-0574 to -0582) arrives only through postcard 1.1 in
  risc0-binfmt, which uses `heapless::Vec<u8>` and none of the affected APIs,
  and postcard 1.x has no heapless 0.9 release; chrono (RUSTSEC-2026-0543) is
  flagged unmaintained, not vulnerable. Both are in `osv-scanner.toml`;
  `cargo deny` does not report them.
- **The GHSA-qwgh-2vcv-g2f7 entry is gone from `osv-scanner.toml`.** The
  advisory now names block-buffer 0.11.0 up to 0.12.1 as affected, so the
  0.10.4 in all four lockfiles is outside it and osv-scanner reported the
  entry as unused.

## [0.2.1] - 2026-10-28

A maintenance release on the wickra 2.1 family. It ships the security fixes in
the dependency tree.

### Changed

- **Built on wickra-backtest 0.2.1 and wickra-proof-core 0.2.1.** The exact pins
  move from =0.2.0 to =0.2.1 in the host and the guest; every tracked lockfile
  follows and takes wickra-core 2.1.0, which adds `RunningDrawdown` and updates
  `MaxDrawdown` in amortised O(1) with the same values.
- **The guest is rebuilt on this train's family releases.** Its lock -- bound to
  the committed artefact -- takes wickra-core 2.1.0, wickra-backtest 0.2.1 and
  wickra-proof-core 0.2.1, and a different build is a different program: the
  artefact is the one risc0's container builds reproducibly (the `guest-build`
  job), and the image id moves from `8efa8f7f…` to
  **`5ec10864cc57cf40b6a2af428fa761a10cb9d4daa7136bfefc5fcaa5caa9c0fe`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest, by the 0.2.1 prover it records; its journal is the blessed one,
  byte for byte, only the `guest_id` it carries moves.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, rather than the core's 514.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

### Security

- **rustls 0.23.46** in the lockfile, for RUSTSEC-2026-0346 to RUSTSEC-2026-0349:
  TLS secrets in the `Debug` output of client session values, application data
  sent to the outer server after an ECH rejection, Brotli certificate
  decompression allocating before authentication, and a ServerHello downgrade to
  classical key exchange.
- **rustls-webpki 0.103.16 and webpki-roots 1.0.10** in the lockfile, for
  RUSTSEC-2026-0382 and RUSTSEC-2026-0381: certificates chaining through the
  distrusted emSign intermediates are refused.
- **tokio 1.53.3** in the lockfile, for RUSTSEC-2026-0386.
- **The ruzstd, zip and block-buffer advisories are assessed as unreachable**
  (RUSTSEC-2026-0344, -0367 to -0369, GHSA-qwgh-2vcv-g2f7). risc0 pins the
  affected lines: ruzstd runs only in risc0's profiler over the committed guest
  ELF, zip only reads risc0's embedded archive into memory, and no compression
  function on the digest 0.10 path panics. `deny.toml` and `osv-scanner.toml`
  carry the reasoning per advisory; they go when risc0 moves.

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` 2.0, the
  formula-audit release of the indicator core, arrives through wickra-backtest;
  the exact pin on `wickra-backtest` moves from =0.1.9 to =0.2.0 (root and
  `guest/methods/guest/`); every tracked lockfile follows. Indicators the audit
  corrected return the values of their published definitions; wickra's
  changelog lists them, with the warmup changes and the new defaults.
- **Built on wickra-proof-core 0.2.0.** The exact pin moves from =0.1.5 to
  =0.2.0 in the host and the guest; every tracked lockfile follows.
- **The guest is rebuilt on this train's family releases.** Its lock -- bound to
  the committed artefact -- takes wickra-core 2.0.0, wickra-backtest 0.2.0 and
  wickra-proof-core 0.2.0, and a different build is a different program: the
  artefact is the one risc0's container builds reproducibly (the `guest-build`
  job), and the image id moves from `b96faeeb…` to
  **`8efa8f7f19f20ebd96515b450a09f52b60e071f4219c4e7d8b5d6a88d90d4aac`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest, by the 0.2.0 prover it records; its journal is the blessed one,
  byte for byte, only the `guest_id` it carries moves.

## [0.1.4] - 2026-09-27

The guest is rebuilt on wickra-backtest 0.1.9 and wickra-proof-core 0.1.5,
whose strategy-spec schema is now generated by schemars 1.x, so the image id a
verifier pins moves; what the guest computes does not. schemars 0.8 leaves every
lock.

### Changed

- **The guest is built on this train's family releases.** The guest pins its
  engine exactly, like the host: `wickra-backtest` =0.1.8 -> =0.1.9 and
  `wickra-proof-core` =0.1.4 -> =0.1.5, and its lock -- bound to the committed
  artefact -- takes schemars 1.2.2 with them. Neither release changes what a
  report is, so the guest computes what it computed; but a different build is a
  different program. The artefact is the one risc0's container builds
  reproducibly (the `guest-build` job), and the image id moves from `1e4c18a4…`
  to **`beaf117bfc83fa052c3e981a0d5785f9a0c3753a1b4294e61465a5ba17a3bd6b`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest, by the 0.1.4 prover it records; its journal is the blessed one,
  byte for byte, only the `guest_id` it carries moves.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.1.8 ->
  =0.1.9, `wickra-proof-core` =0.1.4 -> =0.1.5 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows. Besides the family crates the
  locks move `schemars` 0.8.22 -> 1.2.2 (0.9.0, which risc0 brings through
  `serde_with`, stays), `schemars_derive` 0.8.22 -> 1.2.2 and
  `serde_derive_internals` 0.29.1 -> 0.30.0, and the WebAssembly binding and the
  guest add `ref-cast` 1.0.27 and `ref-cast-impl` 1.0.27.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.3] - 2026-09-23

The guest is rebuilt on the family's releases of this train -- wickra-core
1.0.6, wickra-backtest 0.1.8, wickra-proof-core 0.1.4 -- so the image id a
verifier pins moves; what the guest computes does not. The R package now builds
for WebAssembly, verify-only. Everything else is maintenance: the refreshed
dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **The guest is built on this train's family releases.** The guest pins its
  engine exactly, like the host: `wickra-backtest` =0.1.7 -> =0.1.8 and
  `wickra-proof-core` =0.1.3 -> =0.1.4, and its lock -- bound to the committed
  artefact -- takes wickra-core 1.0.6 with them. None of the three changes crate
  code, so the guest computes what it computed; but a different build is a
  different program. The artefact is the one risc0's container builds
  reproducibly (the `guest-build` job), and the image id moves from `cbdd1019…`
  to **`1e4c18a4247ddb9b59b643909053c077f0228bebfb13b5dc4ff32f31fbf6e1a7`**. The
  committed real receipt (`golden/proofs/momentum.json`) is re-proved for the
  new guest, by the 0.1.3 prover it records; its journal is the blessed one,
  byte for byte, only the `guest_id` it carries moves.
- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release, reached through `wickra-backtest`; nothing here names it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.1.7 ->
  =0.1.8, `wickra-proof-core` =0.1.3 -> =0.1.4 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 140 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock needed no version the floor cannot build.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The R package builds for WebAssembly, verify-only.** r-universe's webR build
  compiles the C ABI from source for `wasm32-unknown-emscripten` with
  `--no-default-features`, but the C ABI took `wickra-zk-host` with its default
  `prove` feature regardless, so the prover's `nvtx` and `ring` went into the
  build and it failed. `bindings/c` now forwards a `prove` feature (on by
  default, so every native build is unchanged), and without it the C ABI
  verifies, commits and hashes -- the `prove` command answers that this build
  verifies only. Built in r-universe's toolchain (Rust nightly 2026-09-17, emcc
  5.0.7) before release.

## [0.1.2] - 2026-09-18

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Family pins follow the owners' releases:** wickra-backtest =0.1.4 -> =0.1.7, wickra-proof-core =0.1.2 -> =0.1.3, in the host
  and in the guest. A different guest source is a different program: the docker rebuild produced a new artefact, and the image id
  moves from `542491b0…` to **`cbdd10199ba8c50e3923c2d3be331e63f464293c5db5335335a35c9e59ef29c1`** — a verifier that pins the
  old id rejects receipts from this release, which is the point of pinning. The committed real receipt (`golden/proofs/momentum.json`)
  is re-proved for the new guest; its journal is the blessed one, byte for byte. No code of this repository changes.
- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **The wasm binding's lock says what its manifests say.** `bindings/wasm/Cargo.lock`
  was committed with the crates at 0.1.0 and `wickra-proof-core` from a git rev
  the workspace had long replaced with crates.io -- a detached workspace that
  nothing in the bump refreshes. It is re-resolved (0.1.1, registry sources);
  Dependabot now covers that directory so its own dependencies move too.
  `examples/rust` named `wickra-zk-host` at 0.1.0 for the same reason and says
  0.1.1.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `napi = "3"` / `napi-derive = "3"` where the family writes `3.9` / `3.5`,
  `engines.node >= 20` in the Node packages where every sibling requires 22,
  the C example's `CMAKE_CXX_STANDARD` 14 where the family builds with 17,
  `dotnet-version: "8.0.x"` in the example job, the fuzz job on a rolling
  nightly rather than the family's pinned `nightly-2026-07-01`, and
  `examples/node` absent from Dependabot. The Node lock gains the four platform
  packages, published since v0.1.1.

  `wickra-backtest` stays at `=0.1.4` for now: `wickra-proof-core` 0.1.2 pins
  `wickra-backtest-core` to that exact version, so the move to 0.1.6 comes with
  wickra-proof 0.1.3, together with the guest rebuild it implies.

### Changed

- **The link check covers NuGet and pkg.go.dev.** Both time-boxed `lychee`
  excludes written before the first release are gone: `Wickra.Zk` and its
  four runtime packages answer on nuget.org, and pkg.go.dev indexes
  `wickra-zk-go` since v0.1.1 (verified: 200 each), so the README badges
  are checked like every other published link.

- **`BENCHMARKS.md` carries measurements.** The first nightly bench that
  finished (2026-09-15) replaces the placeholder: execution 237 ms, a real
  proof 17 min 37 s, verification 19 ms on the `momentum` case, on a
  GitHub-hosted runner, with what each number depends on and how to
  reproduce it.

### Fixed

- **The nightly benchmark finishes.** `bench.yml` measured real proving with
  Criterion's minimum of ten samples at roughly fourteen minutes a proof under
  a two-hour budget, so every nightly run was cancelled and `BENCHMARKS.md`
  never received a number. The job has the runner's six-hour budget, and the
  suite gains `verify/<case>`, the third measurement the document promised:
  one real receipt produced outside the timed loop, checked against the
  pinned guest id.

- **The pinned `uv` bootstrap could not verify its download.**
  `scripts/update-lockfiles.sh` named uv 0.12.14 but kept the release
  checksums of 0.12.13, so `WICKRA_BOOTSTRAP_UV=1` fetched the
  archive and then refused it. The pin and all four checksums now name
  0.12.15, taken from the release's `.sha256` files.

## [0.1.1] - 2026-09-15

### Fixed

- **The NuGet package publishes.** NuGet.org caps a package at 250 MB and the
  prover library is about 90 MB per platform, so `Wickra.Zk` with all four
  runtimes inside was refused at upload (413). The native libraries now ship as
  `Wickra.Zk.runtime.<rid>`, one package per runtime identifier, and
  `Wickra.Zk` depends on all four: one `dotnet add package` still brings every
  platform, and `dotnet run` without a `RuntimeIdentifier` still finds the
  library through `deps.json`. The release pipeline packs the runtime packages
  first and pushes them ahead of the main package.

### Changed

- **`float_roundtrip` is stated, not inherited.** The workspace and the guest
  now declare serde_json's correctly rounded float parser themselves.
  `wickra-proof-core` already requires it and cargo unifies the feature across
  the graph, so nothing in the built binaries or the guest ELF changes; the
  decision just no longer lives in the engine's manifest.

## [0.1.0] - 2026-09-14

### Changed

- **The Python 3.9 CI row installs no pytest.** pytest 9.x requires 3.10, so
  the 3.9 row could only pin 8.4.2, which is below the fix for
  GHSA-6w46-j5rx-g56g and has no backport. The dev requirements are locked
  twice now (`ci-dev-py3.txt`, `ci-dev-py39.txt`, both hash-pinned), the 3.9
  lock carries maturin alone, and the row runs the suite through
  `run_without_pytest.py` -- the same modules, rewritten as plain functions
  with plain asserts, which 3.10 and up still run under pytest.

- **The compiled guest is committed, and the prover runs in-process.** The
  methods crate built the guest in its `build.rs`, so every crate above it --
  and every wheel, npm package and C ABI archive built from them -- needed the
  risc0 toolchain, docs.rs could never build the host, and the crate's
  `publish = false` made the host unpublishable in turn. `guest/builder`, the
  one crate that needs risc0, now writes `guest/methods/elf/wickra-zk-guest.bin`
  and the image id in `guest/methods/src/guest_id.rs`; the `guest-build` job
  rebuilds the guest with `RISC0_USE_DOCKER=1` and fails on a diff. risc0's
  default prover runs `r0vm` as a subprocess even for dev-mode receipts; with
  risc0-zkvm's `prove` feature the prover is in-process, so a `pip install` or
  a `cargo install` is the whole prover. The in-process prover links
  `malachite` (LGPL-3.0-only); the README's License section says how that is
  met.

- **The command envelope is usable from a binding.** `dataset_commitment` was
  required in every `prove` spec and only the host can compute it, so no
  binding could prove. It is optional now -- the host computes it, a stated one
  is held to -- and a `commit` command hashes candles for the verifying side;
  `version` names the guest id. `verify` compared only the persisted
  `guest_id` with the receipt, so a proof file whose journal copy lied about
  `report_hash` verified; the whole persisted journal is checked now.

- **Linux and macOS only.** risc0 has no Windows host and the host crate does
  not link on MSVC; no CI matrix, release matrix or package targets Windows.
  The R package is `OS_type: unix`. MSRV is Rust 1.90.

- **The C# package is `Wickra.Zk`.** It was `Wickra.Proof` -- wickra-proof's
  package id, namespace and assembly name -- by copy.

### Added

- **Every binding tests both operating modes of `prove`.** The caller can
  leave the dataset commitment to the host or state it up front -- the value
  `commit` returns. The journal must not depend on which, and both proofs must
  verify to it. Python, Node, C#, Go, Java, R and the C ABI test now re-prove
  every golden case with the stated commitment and compare; the WASM verifier
  checks the other pair of modes it has -- the committed proof bytes and the
  proof as the host's JSON library re-emits it decode to one journal.
- **A browser demo joins the examples.** `examples/wasm/verify.html` fetches a
  real golden receipt and decodes its journal through the WebAssembly
  verifier; the Examples job parse-checks its module.

- Golden tests in every binding: each of Python, Node, Go, C#, Java, R and C
  proves the three golden cases through the envelope in dev-mode and holds the
  journal to the blessed `report_hash` and metrics, verifies the proof, refuses
  a proof whose journal lies, and refuses a false commitment. `golden/cases.json`
  is the one case-to-dataset mapping every test reads. `examples/c` is the C
  ABI's first test.
- One runnable example per language under `examples/`, all proving the same
  inputs to the same `report_hash`, which the Examples job holds them to.
- The release front of the family: guard, gate, crates.io (methods, host,
  CLI), PyPI wheels and sdist, npm with per-platform packages, NuGet, Maven
  Central, the Go mirror (`wickra-lib/wickra-zk-go`), C ABI archives, CLI
  binaries, the guest ELF and image id, SBOMs and build provenance.
- CI builds risc0's C++ kernels with clang. One of them,
  `risc0-circuit-keccak-sys`, is a single generated file that g++ 13 spends
  25 minutes optimising on a runner core and clang 18 compiles in seconds;
  every runner job that built the prover cold took over half an hour because
  of it. The Examples job builds the prover once for every language (the napi
  CLI's explicit `--target` used to send it into a second cold build), the
  container wheel smoke covers the four Linux wheels the release ships, and
  the macOS wheel builds get the Metal toolchain risc0-sys needs.

### Fixed

- The strategy crosses the host/guest boundary as JSON text. risc0's serde is
  a word stream, and `StrategySpec` relies on JSON semantics
  (`skip_serializing_if` on an `Option`, an `untagged` enum), so written as a
  value it never read back: every dev-mode prove died in the guest with
  `DeserializeBadOption`.
- The node binding did not compile: cargo passes the workspace
  `unsafe_code = "forbid"` on the command line and napi-derive's `allow`
  cannot overrule it (E0453). The crate declares its own lints now.
- The R `configure` read `WKPROOF_INC` / `WKPROOF_LIB`; CI sets `WKZK_*`.
- The Node tests were ESM syntax over a CommonJS `require` and could not run.
- cargo-deny: `ruint` 1.20.0 fixes RUSTSEC-2026-0220; `rsa`, `derivative` and
  `paste` have no fixed release and are ignored with their chain and reason.
- Code scanning: every action pinned at patch level, the risc0 setup action
  without template expansion or `GITHUB_PATH`, Dependabot cooldowns on every
  ecosystem, the Python CI tools installed from the hash-locked requirements.

- **Follows wickra-proof's core crate rename.** `proof-core` became
  `wickra-proof-core` upstream because the old name was taken on crates.io by
  an unrelated project before wickra-proof had released -- so its first publish
  would have failed with a permission error after the tag. The guest and the
  host now call `wickra_proof_core::`, and the pin moves to the commit that
  carries the rename.

- **`serde_with` 3.17.0 -> 3.22.0**, clearing GHSA-7gcf-g7xr-8hxj: `KeyValueMap`
  serialisation panicked on empty sequence or map entries. Fixed from 3.21.0.

- **The remaining advisory is suppressed with its reason, because it cannot be
  fixed here.** `tracing-subscriber` 0.2.25 carries CVE-2025-58160 -- ANSI
  escape sequences can poison log output when untrusted input reaches a log
  line -- and the fix is 0.3.20. That version is unreachable: `ark-relations`
  declares the 0.2 line, and the chain to us runs ark-relations <-
  ark-crypto-primitives <- ark-groth16 <- risc0-groth16 <- risc0-zkvm. A pin
  that blocks an update raises no PR and reports nothing; recording why is the
  only honest thing to do with it. Nothing here logs untrusted input through
  that subscriber either -- it arrives with risc0's groth16 path, which this
  crate does not drive.

- **The guest and the host rounded differently, and the golden test's tolerance
  hid it.** `round_to(x, 1e-8)` divided by the precision and multiplied back,
  while the guest's `round8` scaled up and back down. Those are the same
  arithmetic on paper and a different `f64` in practice: for a pnl of
  `1483.61984049` the host produced `1483.6198404900001`. The guest commits its
  figures into the journal and the host recomputes its own, so the two have to
  agree bit-for-bit -- and `model.rs` already documented the guest's expression
  as the contract, so the implementation contradicted its own doc comment. The
  implementation now matches it. The golden test compares with `< 1e-8`, which
  is why this survived.

- **The guest ran on a zkVM it was not built for.** It pinned `risc0-zkvm 1.2`
  while the host executes with 3.0, so every proof aborted at runtime:
  `Invalid trap address: 0x00000000, cause: IllegalInstruction(0xc0001073, 287)`.
  The guest is on 3.0 with the workspace. This also clears the **critical**
  advisory against risc0-zkvm 1.x (arbitrary code execution in the guest via a
  memory-safety failure in `sys_read`, patched in 2.3.2).

- **`taiki-e/install-action` was pinned to a commit that does not exist**, so
  Coverage and Fuzz never got past `Set up job`:
  `Unable to resolve action ... unable to find version 6f1af7f8`. Repinned to
  the v2.87.9 commit, which is a real object.

- **Three internal path dependencies carried no version**, which `cargo-deny`
  reads as wildcards and denies. They now declare `version = "0.1.0"` beside
  the path.

- **`Clippy (host)` could not compile the guest.** `cargo clippy` exports
  `RUSTC_WORKSPACE_WRAPPER`; the child cargo that `risc0-build` spawns inherits
  it, and clippy-driver then builds the guest against a stable sysroot with no
  `std` for the zkVM target. The job sets `RISC0_SKIP_BUILD`, which is what that
  variable is for -- the guest is still compiled for real by `guest-build` and
  linted by `clippy-guest`.

- **Golden re-bless.** Only `report_hash` moves: `pnl`, `sharpe` and `n_trades`
  are byte-identical to the previous fixtures. The hash covers the whole report,
  and the engine bump added `symbol` and `timeframe` to it.

- **Neither the guest nor the host had ever compiled.** Both called
  `wickra_proof_core::hash_candles` and `wickra_proof_core::hash_report`, two functions that
  did not exist in `wickra-proof` and never had; the host's own doc comments
  called them *"provisional"* and the guest's module doc called itself
  *"blind-authored"*. CI has 30 runs and no successful one. wickra-proof now
  exports those entry points, and both sides call them.

  The guest also read `report.sharpe`, `report.pnl` and `report.n_trades`
  directly off `BacktestReport`. Those figures live on `report.metrics`, and the
  trade count is `num_trades: usize`, so the journal now reads them from there
  and converts with `u64::try_from`.

- **The git dependencies floated.** `wickra-backtest` and `wickra-proof-core` were
  taken from a branch with no `rev`, so they tracked whatever upstream had last
  pushed. That is how the guest came to call functions that no longer existed:
  an unpinned git dependency never goes red, it only gets older, and then one
  day the API underneath has moved and the failure looks like your own. Both are
  pinned to exact published releases now, `wickra-backtest =0.1.4` and
  `wickra-proof-core =0.1.2`, in the host and the guest alike (the two must
  agree: proof-core 0.1.2 requires `wickra-backtest-core =0.1.4`, and two
  copies of the engine in one graph do not share a `BacktestReport`), and
  `deny.toml` no longer allows git sources at all.

- **A dependency pointed at a repository that does not exist.** The workspace
  declared `wickra-data = { git = ".../wickra-lib/wickra-data" }`, which 404s --
  `wickra-data` is a crate inside the `wickra` repository. No member referenced
  it, so it never resolved and never appeared in `Cargo.lock`; it would have
  failed the build the day someone wrote `wickra-data.workspace = true`.
  Removed.

- **`Clippy (guest, riscv)` could not pass.** It ran `cargo clippy` in
  `guest/methods/guest`, where the repository-root `rust-toolchain.toml` pins
  stable 1.88 -- a toolchain with no `std` for `riscv32im-risc0-zkvm-elf` -- so
  the job died with `error[E0463]: can't find crate for std` on a guest that
  builds. `guest-build` never hit it because `risc0-build` invokes the risc0
  toolchain itself. The job now selects it explicitly with `+risc0`.

### Changed

- `deny.toml` and `osv-scanner.toml` suppress RUSTSEC-2025-0141 with a reason.
  bincode 1.3.3 is unmaintained rather than vulnerable -- development ceased
  after a harassment incident -- and it reaches this repository only as
  risc0-zkvm's serialisation format, so there is nothing here to replace and no
  patched version to move to.

- **The documentation no longer claims the guest cannot be built.**
  `ARCHITECTURE.md`, `CONTRIBUTING.md`, `docs/DETERMINISM.md`, the guest's
  module doc and its manifest all stated that the guest waits on a `no_std`
  conversion of `wickra-core` -> `wickra-backtest` -> `wickra-proof`. It does
  not: risc0's guest std shim carries what those crates use, and the CI log
  shows every one of them -- and `rayon` besides -- compiling for
  `riscv32im-risc0-zkvm-elf` before the guest's own five errors. The claim cost
  a day to disprove and would have cost the next reader the same.

- `commit_dataset` returns `Result<String>` rather than `String`, since
  canonicalisation can fail.

### Added

- Project scaffolding: the host workspace manifest, dual `MIT OR Apache-2.0`
  license, supply-chain and link config (`deny.toml`, `lychee.toml`,
  `osv-scanner.toml`, `repo-metadata.toml`), and the governance and community
  docs.
- Guest program (`guest/methods/guest`) and the `risc0-build` methods wrapper:
  bind the dataset commitment, run the deterministic `wickra-backtest` engine,
  hash the report with `wickra-proof`, and commit the public journal.
- `wickra-zk-host`: `prove` / `verify` / `command_json`, the `ZkSpec` /
  `PublicOutputs` / `ZkProof` model, `commit_dataset` and `native_report_hash`.
- `wickra-zk` CLI: `prove` / `verify` / `version`.
- Golden harness (`golden/`): deterministic data, three strategies, and the
  natively blessed `{report_hash, sharpe, pnl, n_trades}` the guest must
  reproduce.
- Integration tests (roundtrip, golden hash-chain, determinism, nightly
  `prod_roundtrip`), fuzz targets, and a criterion bench crate.
- Examples (`examples/`) and CI/CD workflows (CI, CodeQL, Scorecard, zizmor,
  links, sync-metadata, nightly prove/bench, tag-gated release).
- Documentation set: `docs/{ARCHITECTURE,ZK,DETERMINISM,PROVING,Cookbook}.md`.

[Unreleased]: https://github.com/wickra-lib/wickra-zk/compare/v0.2.5...HEAD
[0.2.5]: https://github.com/wickra-lib/wickra-zk/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/wickra-lib/wickra-zk/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-zk/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-zk/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-zk/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-zk/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/wickra-lib/wickra-zk/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-zk/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-zk/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-zk/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-zk/releases/tag/v0.1.0
