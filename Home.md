# MographJailed Wiki

**MographJailed** is a zero-install, native macOS observation layer for After Effects workflows. No sudo. No package manager. No background daemon. No cloud.

## The promise

> **It can look at everything and change nothing — unless you tell it to, and then it still won't overwrite.**

## The three tiers

| Tier | Name | What it does |
|------|------|--------------|
| **Tier 0** | **Observe** | Read-only inspection: scrape projects, lint expressions, audit plugins, snapshot `.aep` files. The *only* tier the watcher may trigger. |
| **Tier 1** | **Generate** | User-invoked creation: new files only, never overwrites, never modifies a project in place, never triggered by the watcher. |
| **Tier 2** | **Doesn't exist** | In-place project mutation, network access, sudo, arbitrary shell/SQL. There is no code path for these — so there is nothing for a bug to accidentally invoke. |

## Start here

- **New?** → [[Designer Install]] if you'd rather not touch the terminal much, or [[Quickstart]] for the two-minute developer setup.
- **After Effects user?** → [[Tier 0 Observer]] — the scrape → inspect → version workflow, then [[AE Scraper]] for the step-by-step.
- **Want the pretty terminal?** → [[Dashboard]] — the btop-style live view.
- **Want automatic versioning?** → [[Watcher]] — the LaunchAgent that snapshots your `.aep` files.
- **Looking for a command?** → [[Help Commands]] — every operation and help topic.
- **Something wrong?** → [[Troubleshooting]].
- **Why is this safe?** → [[Safety]] — the guarantees, in plain language.
