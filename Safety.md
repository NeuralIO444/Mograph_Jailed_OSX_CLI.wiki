# Safety

MographJailed is built for production machines. The safety model isn't a policy document — it's the shape of the code.

## The brand promise

> It can look at everything and change nothing — unless you tell it to, and then it still won't overwrite.

## How it's enforced

**Tier 0 can only observe.** The four observer operations read projects, lint expressions, audit plugins, and *create new* versioned copies. None of them edits a project in place, and `project.snapshot` refuses to overwrite an existing snapshot.

**The scraper is proven read-only.** `scripts/check-scraper-readonly.sh` statically rejects any After Effects DOM mutation call in the scraper source — `save`, `remove`, `add`, `setValue`, `duplicate`, project close, undo groups, `app.executeCommand`, and more. CI fails the build if any appear. Run it yourself; it prints `SCRAPER_READONLY_OK`.

**The watcher can only snapshot.** The LaunchAgent's fire script emits exactly one command type: `project.snapshot`. There is no code path from the watcher to renders, builds, or any Tier 1 operation.

**Tier 2 doesn't exist.** No in-place project mutation, no arbitrary shell, no arbitrary SQL, no network, no sudo — anywhere in the codebase. A bug can't accidentally invoke a code path that isn't there.

**Local-only by default.** Network volumes and unknown storage fail closed. The Standard Library wraps approved macOS primitives behind stable contracts; there is no generic `shell.execute` or `db.query` escape hatch.

## Receipts for everything

- Every watcher fire appends one line per file to `watcher.log`.
- Every CLI request returns a structured JSON response.
- Every snapshot writes a `.snapshot.json` receipt and updates a `.latest.json` pointer.

If anything ever looks wrong, the paper trail shows exactly what ran.

## Uninstall is one delete

Removing the watcher is deleting one plist (`tools/watch-uninstall.zsh`). No residue, no orphaned processes, and your version history is never touched.
