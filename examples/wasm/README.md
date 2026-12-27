# Wickra ZK WASM examples

`verify.html` is what a proof's recipient needs: it fetches a real receipt from this
repository's golden files, checks it in the browser with the
[verifying build](../../bindings/wasm), and shows the journal decoded from it.
Strategy and candles never reach the page.

## Build

```bash
wasm-pack build bindings/wasm --target web
```

## Serve

The page fetches the receipt from `golden/`, so serve the repository root:

```bash
python -m http.server 8000
# http://localhost:8000/examples/wasm/verify.html
```

## Demos

| Demo | What it shows |
|------|---------------|
| `verify.html` | A production receipt being accepted. Change one byte of the file and it is refused. |

CI parses the page's script and tests the calls behind it under Node.

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — `verify`, `commit`, and why `prove` is missing.
- [`docs/ZK.md`](../../docs/ZK.md) — what an accepted receipt does and does not prove.
