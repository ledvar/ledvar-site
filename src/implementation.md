# Implementation — ledvar-rs

[`ledvar-rs`](https://github.com/ledvar/ledvar-rs) is the Rust reference implementation: a small,
dependency-light workspace of three crates.

| Crate | Kind | What it is |
|---|---|---|
| `ledvar-core` | lib | the data model, canonical hashing, well-formedness |
| `ledvar-diff` | lib | the optional `StateStatus` comparison (the `DIFF.md` companion) |
| `ledvar` | bin | the CLI: `validate`, `hash`, `diff`, `canon`, `schema` |

## API reference

The library API is documented on **docs.rs** (generated automatically):

- [`docs.rs/ledvar-core`](https://docs.rs/ledvar-core) — the model + hashing
- [`docs.rs/ledvar-diff`](https://docs.rs/ledvar-diff) — the comparison

## CLI at a glance

```bash
ledvar validate snapshot.json
ledvar hash     snapshot.json
ledvar diff     previous.json current.json
ledvar canon    snapshot.json     # the exact bytes fed to SHA-256
ledvar schema --out json          # the reference schema
```

Input and output formats are independent axes (`--in` / `--out`). JSON is always available; YAML is
opt-in behind a build feature.

## Any language is welcome

The reference implementation is Rust, but the protocol is language-agnostic. Bring it to your
language — hash a node the same way, byte for byte, and prove it against the
[conformance vectors](conformance.md).

> The full install and usage docs live in the
> [`ledvar-rs` README](https://github.com/ledvar/ledvar-rs); this page is the overview.
