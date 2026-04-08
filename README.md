# gc-registry-canonical

The canonical Gas City pack registry — proxy / pre-release.

This repo holds a single TOML file (`registry.toml`) that lists every Gas City pack known to the registry, along with a short description and the URL of the pack's git repo. The Gas City package manager (`gc import`) reads this file over HTTP via `https://raw.githubusercontent.com/donbox/gc-registry-canonical/main/registry.toml` to power `gc registry search` and related discovery features.

> **Status: proxy.** This repo is a placeholder while the design for `gc registry` settles. The eventual home for the canonical registry is `gastownhall/gc-registry-canonical` (or whatever the gascity team picks). Owned by [@donbox](https://github.com/donbox) during the v1 design and pilot phase.

## What's in here

```
gc-registry-canonical/
├── README.md       — this file
└── registry.toml   — the registry index (the source of truth)
```

That's it. No server, no upload pipeline, no auth. The registry is just a static TOML file in a git repo, served via `raw.githubusercontent.com`.

## How to add or update a pack

**File a pull request** against this repo editing `registry.toml`. Add a new `[[packs]]` block (or update an existing one) with these required fields:

```toml
[[packs]]
name = "your-pack-name"
url = "https://github.com/your-org/your-pack"  # git-cloneable URL
latest = "1.2.3"                                # highest semver tag the registry should advertise
description = "One-line summary of what the pack does"
```

Optional fields: `tags = [...]`, `maintainer = "..."`, `homepage = "..."`. See `registry.toml` for the full schema and examples.

Reviewers will check that:

1. The URL is reachable and contains a `pack.toml` at the root (or at the subpath, for monorepo packs).
2. The pack has at least one semver tag matching the `latest` field.
3. The description isn't actively misleading.

That's the entire curation policy for v1. No automated scanning, no signing, no provenance verification — the PR review is the curation step, and the merge is the publish event.

## Design references

- [gastownhall/gascity#447](https://github.com/gastownhall/gascity/issues/447) — `gc registry` design doc with the wire-format protocol and the schema for `registry.toml`.
- [gastownhall/gascity#434](https://github.com/gastownhall/gascity/issues/434) — `gc import` (the package manager that consumes packs by URL).
- [gastownhall/gascity#360](https://github.com/gastownhall/gascity/issues/360) — Pack/City v.next (the broader pack model).

## See also

- [`donbox/gc-import`](https://github.com/donbox/gc-import) — the package manager.
- [`donbox/gc-registry`](https://github.com/donbox/gc-registry) — the local pack store + discovery surface (design only at this stage).
- [`donbox/gc-test-tap`](https://github.com/donbox/gc-test-tap) — the monorepo containing the `foo` and `bar` test packs.
- [Gas City](https://github.com/gastownhall/gascity) — the main project.
