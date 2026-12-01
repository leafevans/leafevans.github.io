---
title: "go-fuck"
date: "2026-11-09"
lastmod: "2026-12-01"
showPagination: false
description: "A local command-line correction tool for Linux, macOS, and Windows."
showDate: false
showAuthor: false
showReadingTime: false
showWordCount: false
showComments: false
showTableOfContents: true
---

**go-fuck** is a Go reimplementation of [thefuck](https://github.com/nvbn/thefuck). After a command fails, type **`fuck`** to review a suggested correction. Press Enter to apply it or Ctrl+C to cancel.

![go-fuck suggesting a correction for a failed git push](/img/go-fuck/example.gif)

## Install

**Homebrew (macOS or Linux)**

```bash
brew tap leafevans/go-fuck https://github.com/leafevans/go-fuck
brew trust leafevans/go-fuck
brew install go-fuck
```

**Scoop (Windows)**

```powershell
scoop bucket add go-fuck https://github.com/leafevans/go-fuck
scoop install go-fuck
```

**Arch Linux (AUR)**

```bash
yay -S go-fuck
```

**Go 1.27 or later**

```bash
go install github.com/leafevans/go-fuck/v4/cmd/go-fuck@latest
```

Prefer a prebuilt binary? Download the archive for your platform from [GitHub Releases](https://github.com/leafevans/go-fuck/releases) and verify it against the release's `checksums.txt`.

## Quick start

```bash
go-fuck --setup
```

Follow the reload instructions printed by setup. After a command fails, type `fuck`. You can use the arrow keys to select a suggestion before applying it.

| Command | What it does |
| --- | --- |
| `fuck --preview` | Show suggestions without rerunning the original command or applying a fix. |
| `fuck --explain` | Show the output source, matching rules, and any side effects without running commands. |
| `go-fuck --doctor` | Check shell integration and settings. |
| `go-fuck --list-rules` | List the built-in correction rules. |
| `go-fuck --version` | Show the installed version; add `--verbose` for build and shell details. |

By default, go-fuck prefers terminal logs when available and may rerun the failed command if it cannot retrieve its output. Use `--preview` or `--explain` if the original command must not run again. See [capture modes](https://github.com/leafevans/go-fuck#terminal-capture-and-instant-mode) for details.

## What's new in v4.5.1

- Terminal handling now uses pinned pure-Go libraries — `golang.org/x/term`, `creack/pty` and, on Windows, `charmbracelet/x/conpty` — while keeping the same single executable and the same command-execution safety boundaries.
- The Windows terminal replay keeps whole grapheme clusters, so emoji, flags, skin-tone modifiers and combining characters render correctly in suggestions and in instant mode.
- The correction path no longer cleans bare program names or rebuilds the builtin-command lookup on every rule, cutting allocated bytes per correction by roughly 70% in the documented benchmarks. That is an allocation improvement, not a speed claim.
- Fix narrow-terminal tab handling and malformed UTF-8 replay, and exercise real PTY input, restoration and resizing on macOS CI.

[Release notes](https://github.com/leafevans/go-fuck/releases/tag/v4.5.1) · [Full documentation](https://github.com/leafevans/go-fuck#readme) · [Report an issue](https://github.com/leafevans/go-fuck/issues)
