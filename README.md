# ledvar-site

The documentation site for the [Ledvar protocol](https://github.com/ledvar/ledvar), its Rust
reference implementation, [`ledvar-rs`](https://github.com/ledvar/ledvar-rs), and the ecosystem
pieces published around them. Built with [mdBook](https://rust-lang.github.io/mdBook/).

## Build

```bash
mdbook serve      # preview at http://localhost:3000, reloads on save
mdbook build      # output in book/
```

Requires `mdbook` (`cargo install mdbook`).

## Layout

Pages written for the site live at the top of `src/`. Docs **mirrored from the other projects** live
in a folder named after their source repo — `src/ledvar/` (the protocol), `src/ledvar-rs/` (the Rust
implementation) and `src/ledvar-snapshot-hash/` (the snapshot hashes) — so provenance is visible from
the path, and each project of the ecosystem gets its own box. The mirrors carry an HTML-comment header saying so; **edit the source repo, not the
mirror**. Re-sync with:

```bash
./sync-docs.sh
```

## Deploy

Pushing to `main` builds the book and publishes it to **GitHub Pages** at
[ledvar.org](https://ledvar.org) — see [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).
The mirrored docs are committed here and synced by hand (`./sync-docs.sh`). The source repos are
public, so the workflow could clone them and sync in CI instead; that is not done yet.

## License

Apache-2.0, like the protocol and the implementation this site documents. See [`LICENSE`](LICENSE)
and [`NOTICE`](NOTICE). The name "Ledvar" is handled separately — see
[`TRADEMARKS.md`](https://github.com/ledvar/ledvar/blob/main/TRADEMARKS.md) in the protocol repository.
