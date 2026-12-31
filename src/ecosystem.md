# Ecosystem

> 🚧 **Under construction.**

The protocol is deliberately small — a contract about what state *is* and how it is hashed. The
pieces that actually watch a system, store its history, compare snapshots, and raise alerts are
**independent implementations built on it**, each its own project.

## What is published

Four pieces are out. Each is its own repository, released on its own schedule:

| Piece | What it is | Where |
|---|---|---|
| **`ledvar-rs`** | the reference implementation of the protocol — the data model and per-node hashing (`ledvar-core`), the optional comparison (`ledvar-diff`) and the `ledvar` CLI | [overview](implementation.md) · [repo](https://github.com/ledvar/ledvar-rs) · [releases](https://github.com/ledvar/ledvar-rs/releases) |
| **`ledvar-snapshot-hash`** | the two hashes over a *whole* snapshot: `record_hash` ("did the record change?" — the dedup key) and `snapshot_hash` ("did the machine change?" — drift). The byte recipe is [frozen and written down](ledvar-snapshot-hash/HASHES.md) | [repo](https://github.com/ledvar/ledvar-snapshot-hash) · [crates.io](https://crates.io/crates/ledvar-snapshot-hash) · [docs.rs](https://docs.rs/ledvar-snapshot-hash) |
| **`ledvar-log`** | the structured-log contract the operational pieces share: one JSON object per line, on stderr, so stdout stays free for data | [repo](https://github.com/ledvar/ledvar-log) · [crates.io](https://crates.io/crates/ledvar-log) · [docs.rs](https://docs.rs/ledvar-log) |
| **`ledvar-ingest`** | the wire contract a collector and a gateway share: one gRPC call, `Submit`, that carries one source's complete snapshot as verbatim JSON bytes. [The `.proto`](https://github.com/ledvar/ledvar-ingest/blob/main/proto/ingest.proto) is the contract, and it is meant to be copied into an implementation in any language | [repo](https://github.com/ledvar/ledvar-ingest) · [crates.io](https://crates.io/crates/ledvar-ingest) · [docs.rs](https://docs.rs/ledvar-ingest) |

The first is the protocol made runnable. The other three are **ecosystem conventions, not part of
the protocol**: another implementation may use none of them and still conform. They exist so that
pieces written separately agree on what a duplicate is, log the same way, and speak the same wire.

Every release tag is signed, and every published release is immutable — see
[Verifying releases](verifying.md).

## A preview

> A reference front-end — **Ledvar view** — is being built. Here's an early look; it's a work in
> progress and the visual form may still change.

**Drift on a machine** — what changed, node by node, with a risk read.

![Drift view](img/sysctl-timeline.png)

**Fleet conformance** — every machine scored against a shared ideal.

![Fleet view](img/sysctl-fleet.png)

**Multi-origin compare** — the same collector across machines, divergences first.

![Compare view](img/sysctl-compare.png)

## What's coming

Not released yet. Each moves up to the table above as it is published:

- **Collectors** — observe some state and produce a snapshot. *(planned)*
- **Gateway / store** — receive snapshots and keep history append-only. *(planned)*
  The contract a collector and a gateway speak to each other, `ledvar-ingest`, is already published
  above.
- **Policy & alerting** — turn drift into decisions. *(planned)*
- **Front-end** — read the history and show what moved. *(planned)*

Want to build one? Anything with state worth watching can feed the protocol. Start from the
[modeling guide](ledvar/GUIDE.md) and prove your collector against the [conformance vectors](conformance.md).
