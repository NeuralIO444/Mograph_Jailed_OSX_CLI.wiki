# Help Commands

Two help systems: `mj-man` in your terminal (offline, instant), and the operation reference below.

## mj-man

After installing the terminal UX (`scripts/shell/install-terminal-ux.sh`), help is one command away:

```sh
mj-man              # overview
mj-man list         # all help topics
mj-man commands     # every operation (this page, in your terminal)
mj-man protocol     # the request-file format
mj-man safety       # the safety model
mj-man terminal     # mj-top, mj-observe-dash
mj-man troubleshooting
mj-man recovery
```

Search inside any page with `/`, quit with `q`. Everything is local Markdown — no network, works on a plane.

## Operations (27)

### System

- `system.probe` — detect the macOS environment and native capabilities.
- `system.doctor` — report whether the runtime has its required core capabilities.
- `system.describe` — Capability Registry 2.0 plus Standard Library 1.0 metadata; lists all 27 operations.
- `runtime.verify` — verify the running runtime, version, protocol, optionally SHA-256.

### Tier 0 Observer

- `project.ingest` — validate an `MJ_PROJECT_SCRAPE_1` receipt and summarize it. → [[Tier 0 Observer]]
- `expression.lint` — static analysis over scraped expressions (`E001`–`I001`). → [[Tier 0 Observer]]
- `plugin.audit` — enumerate and hash an AE Plug-ins directory. → [[Tier 0 Observer]]
- `project.snapshot` — hash + versioned, never-overwriting copy of an `.aep`. → [[Tier 0 Observer]]

### Files and assets

- `file.inspect` — basic file facts.
- `file.hash` — SHA-256 with source-stability checks.
- `file.provenance` — extended-attribute names only; values never requested.
- `asset.manifest` — single-asset identity record.
- `asset.verify` — compare an asset against expected identity evidence.
- `search.candidate` — advisory Spotlight-backed candidate search; never auto-relinks.

### Images

- `image.inspect` — native image facts through ImageKit.
- `image.derivative` — staged, non-overwriting analysis derivative.
- `image.stats` / `image.compare` — pixel statistics and comparison (SL-M3).

### Media

- `media.inspect` — conservative media metadata.
- `media.timing` — bounded local-only timing summary.
- `media.frame` — one bounded, non-overwriting local PNG frame derivative.

### Storage & temp

- `storage.preflight` — filesystem / free-space / readability hints.
- `volume.inspect` — filesystem and volume facts.
- `temp.create` / `temp.clean` — MJ-owned temporary workspaces; clean deletes only ownership-proven ones.

### Reports

- `report.tech` — native diagnostic receipt.
- `package.create` — ZIP derivative via native `ditto`; refuses overwrite.

## Terminal tools

| Tool | What |
|------|------|
| `mj-man` | Offline help pages (above) |
| `mj-top` | Snapshot-only read-only system dashboard |
| `tools/mj-observe-dash.zsh` | btop-style Tier 0 observer dashboard → [[Dashboard]] |
| `tools/watch-install.zsh` / `watch-uninstall.zsh` | Watcher setup → [[Watcher]] |
