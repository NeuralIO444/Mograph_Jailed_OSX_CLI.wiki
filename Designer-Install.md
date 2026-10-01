# Designer Install

Never opened the Terminal? This is the install for you. One command, a few plain-English questions, and you're set.

## The one command

Open **Terminal** (it's in Applications → Utilities), paste this, and press Enter:

```sh
curl -fsSL https://raw.githubusercontent.com/NeuralIO444/Mograph_Jailed_OSX_CLI/main/tools/install-designer.zsh | zsh
```

That's the whole install. It will:

1. **Check your Mac** — just makes sure the basics are there.
2. **Ask where to put it** — one folder, default `~/Documents/MographJailed`. Nothing goes anywhere else.
3. **Download MographJailed** — straight from GitHub. No git, no extra software needed.
4. **Prove it works** — runs a self-test on the spot.
5. **Offer extras** — the help pages (`mj-man`) and the automatic project-version watcher. Both optional; say no to either and nothing happens.

No sudo. No admin password. No background software you can't see.

## What you get

**The After Effects scraper.** In After Effects: **File → Scripts → Run Script File**, pick `integrations/after-effects/MographJailed_ProjectScraper.jsx` inside your install folder, choose where the report goes. It reads your project and writes one report file — it cannot change your project.

**The live dashboard.** A btop-style view of your projects, reports, and expression issues:

```sh
tools/mj-observe-dash.zsh --versions ~/AE_Versions --receipts ~/AE_Receipts
```

(run from your install folder; press `q` to quit)

**The watcher** (if you said yes). Every time you save an `.aep`, a versioned copy is quietly kept. Turn it off any time in System Settings → General → Login Items, or run the uninstaller — your versions are never touched.

## If something looks wrong

The installer explains itself as it goes and quits cleanly if anything fails — it never leaves a half-installed mess. For everything else: [[Troubleshooting]].

## Prefer to do it manually?

Developers: [[Quickstart]].

## Checking what you downloaded

The installer prints the SHA-256 of the download and checks every file against the `SHA256SUMS` list inside it before copying anything into place. If anything does not match, it stops and nothing is installed. To pin an exact release, set `MJ_INSTALL_REF` (a release tag) and `MJ_INSTALL_SHA256` (the zip's hash from a source you trust). At the end it offers to open the live dashboard. After install, set your folders once with `mj config set versions_dir <folder>` and every tool remembers them.
