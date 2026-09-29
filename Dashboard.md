# Dashboard

`tools/mj-observe-dash.zsh` is a btop-style live terminal view over your Tier 0 data. It is itself Tier 0: strictly read-only — it only ever runs `project.ingest` and `expression.lint`, and never modifies projects or snapshot history.

## Run it

```sh
tools/mj-observe-dash.zsh --versions ~/AE_Versions --receipts ~/AE_Receipts
```

- `--versions` — your snapshot versions folder (required).
- `--receipts` — your scrape receipts folder (optional, but vitals/lint panels need it).
- `--interval N` — refresh period in seconds (default 5).
- `--once` — render one frame and exit (for scripting/screenshots).

Keys: **q** quit · **r** refresh now.

## The panels

**Project snapshots** — one row per versioned project: snapshot count, total size bar, latest snapshot age, and a sparkline of snapshot sizes. Tells you at a glance which projects are churning.

**Project vitals** — from your newest scrape receipt: comp/layer/expression/effect/font/footage counts, missing-footage and unlinked-footage warnings, truncation flags.

**Expression lint** — error/warning/info counts with mini distribution bars, plus the top findings (code, layer, message).

**Watcher** — whether the LaunchAgent is loaded, plus the tail of `watcher.log`.

## First run looks empty?

That's normal — the dashboard shows *your* data, and it only exists once you have it:

1. Snapshot a project: `mj project.snapshot path=/path/to/Proj.aep output=~/AE_Versions`
2. Scrape it in AE ([[AE Scraper]]) into `~/AE_Receipts`
3. Re-run the dashboard — panels fill in.

## Notes

- Needs a terminal at least ~80 columns wide; it adapts to your window size.
- Colors follow the btop-ish dark palette; box drawing stays aligned at any width.
- Temp request files are created per refresh and deleted immediately.
