# Verifying releases

Every `ledvar` release file — each binary, and the bill of materials that comes with it — is
published with two companion files:

| File | Proves | Protects you from |
|---|---|---|
| `.sha256` | **integrity** — the bytes arrived intact | a corrupted download |
| `.asc` | **authenticity** — the file is genuinely ours | someone **replacing** the binary |

Only the second one is a security control. A checksum on its own protects against nothing hostile:
whoever can swap the binary can swap the checksum sitting next to it. A signature can't be forged
without the private key — and that key never leaves the maintainer's machine, never touches CI.

## The signing key

```
750F 73CA 0EC5 9FB3 D945  CA12 911C CB7A 80D3 49FB
```

Maykon Luiz Matos Araújo &lt;maykon.lma@gmail.com&gt; · Ed25519 · created 2026-07-12

Download it here: **[`ledvar-public-key.asc`](ledvar-public-key.asc)**

The same key is also published in the
[protocol repository](https://github.com/ledvar/ledvar/blob/main/ledvar-public-key.asc). **They must
match.** Publishing the fingerprint in two independent places is the whole safeguard: an attacker who
controls one of them still can't make the two agree.

## Verify a download

```bash
# 1. import the key — once
gpg --import ledvar-public-key.asc

# 2. confirm it is the RIGHT key — compare with the fingerprint above
gpg --fingerprint 911CCB7A80D349FB

# 3. verify the release you downloaded
gpg --verify ledvar-v0.1.2-x86_64-unknown-linux-musl.tar.gz.asc \
             ledvar-v0.1.2-x86_64-unknown-linux-musl.tar.gz
```

A good result looks like this:

```
gpg: Good signature from "Maykon Luiz Matos Araújo <maykon.lma@gmail.com>"
```

> **Do not skip step 2.** A valid signature only means something once you know the key belongs to the
> project. Otherwise an attacker simply hands you a malicious binary *together with* a key that signs
> it flawlessly — and every check passes. The fingerprint is the anchor; everything else hangs off it.

You may also see `WARNING: This key is not certified with a trusted signature`. That is normal and
not a failure — it only means you haven't personally marked the key as trusted in your own keyring.
The fingerprint check is what settles it.

## What is signed

- **Release binaries** — every `.tar.gz` / `.zip` on the
  [ledvar-rs releases page](https://github.com/ledvar/ledvar-rs/releases).
- **Bills of materials** — every `.cdx.json` beside them, from `0.1.1` on. See below.
- **Release tags** — the git tag itself carries a signature.

Signatures are **detached**: the `.asc` sits beside the file and the binary itself is untouched, so
you can verify a download without altering it.

Published releases are also **immutable** — once a release is live, its binaries can never be
replaced, not even by the maintainer. Signing proves *who made it*; immutability proves *it hasn't
changed since*. A fix means a new version, never an edit to an old one.

## What is inside the binary (SBOM)

From `0.1.1` on, every binary ships with a software bill of materials:
`ledvar-<version>-<target>.cdx.json`, in [CycloneDX](https://cyclonedx.org/) JSON, with its own
`.sha256` and `.asc`. It lists every crate linked into **that** binary — name, version, the SHA-256 of
its source as published on crates.io, and its licence. There is one per platform because the list
differs per platform: the Windows binary links crates the Linux one does not.

Verify it exactly like the binary — same key, same steps:

```bash
gpg --verify ledvar-v0.1.2-x86_64-unknown-linux-musl.cdx.json.asc \
             ledvar-v0.1.2-x86_64-unknown-linux-musl.cdx.json
```

Then hand it to the vulnerability or licence scanner you already use.

What the signature on it means, and what it does not:

- **It means** the maintainer vouches that this is the dependency set resolved from the committed
  `Cargo.lock` for that target. The release fails if the file does not match, crate for crate, what
  Cargo links.
- **It does not mean** the binary was provably built from that list. That is build provenance, a
  different mechanism, and this project does not claim it yet.

Build-only dependencies are left out: they are not in the binary. Releases before `0.1.1` have no SBOM.

## Library crates

`ledvar-core`, `ledvar-diff`, `ledvar-log` and `ledvar-snapshot-hash` are libraries. They publish no
binaries, so there is no file to download and verify: Cargo fetches them from crates.io and checks
each one against the checksum recorded in the registry index and in your `Cargo.lock`.

What you can verify is where a version came from. Its release tag is signed with the key above, in
every Ledvar repository:

```bash
git clone https://github.com/ledvar/ledvar-log && cd ledvar-log
git tag -v v0.2.1
```

Their releases are immutable as well.

## If the key is ever compromised

A revocation certificate exists for exactly that. If it is ever used, the key is published in its
revoked form and `gpg --verify` will report `This key has been revoked` — and this page will say so.
Past releases stay verifiable and frozen; only new signatures would be in question.
