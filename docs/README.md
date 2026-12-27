# Documentation

Read `ZK.md` before you trust a proof and `PROVING.md` before you make one.

| Page | What it settles |
|------|-----------------|
| [ZK.md](ZK.md) | Receipt, journal and image id; the command envelope of every binding; what a proof does **not** say |
| [PROVING.md](PROVING.md) | Dev-mode and production proofs, their time and memory |
| [DETERMINISM.md](DETERMINISM.md) | Why the hash in the journal equals the hash of a native backtest |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Host, guest and builder, and who depends on whom |
| [Cookbook.md](Cookbook.md) | Prove and verify recipes for the CLI |

## Editing the docs

A change to the guest changes its image id, and with it every proof made so far.
Such a pull request rebuilds the guest, re-proves `golden/proofs/momentum.json` and
updates these pages at once. The language pages on
[zk.wickra.org](https://zk.wickra.org) come from
[wickra-zk-site](https://github.com/wickra-lib/wickra-zk-site).
