# Getting started

The reference implementation is [`ledvar-rs`](https://github.com/ledvar/ledvar-rs) — a small Rust
library and a CLI called `ledvar`.

## Install

```bash
# from crates.io (once published)
cargo install ledvar

# or grab a prebuilt binary from the ledvar-rs releases (Linux, Windows, macOS)
```

## Your first hashes

A **snapshot** is a list of **nodes**; a node is an identity (`path`) plus content (a map of string
sets). Save this as `snapshot.json`:

```json
{
  "protocol_version": "0.1.0",
  "origin_id": "web-01",
  "provider_name": "demo",
  "timestamp": 1718800000,
  "tree": [
    { "path": ["config", "max_conns"], "content": { "value": ["100"] } }
  ]
}
```

```bash
ledvar validate snapshot.json   # is it well-formed?
ledvar hash     snapshot.json   # the identity_key + content_hash of each node
ledvar canon    snapshot.json   # the exact bytes that get hashed
```

## Seeing what changed

Take a second snapshot where `max_conns` is `200`, then:

```bash
ledvar diff previous.json current.json
```

You get a git-style summary — added `+`, removed `-`, modified `~`, unchanged — computed purely from
the hashes. That comparison is a *forced consequence* of the data model; see the
[Diff companion standard](ledvar/DIFF.md).

> **Next:** [write a collector](writing-a-collector.md) that produces these snapshots from real state.
