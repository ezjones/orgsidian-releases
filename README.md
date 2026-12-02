# orgsidian

A fast, GPU-drawn editor and organiser for Org-mode files. It works on your plain `.org` files and
doesn't need Emacs.

**[Download the latest release](https://github.com/ezjones/orgsidian-releases/releases)**: Windows
10/11 and Linux (x64). This repo holds the releases only. The source isn't public.

## Features

- **Outline editing:**
  - Fold, cycle and narrow.
  - Move, promote, demote and refile headings by key or by dragging.
  - Split panes, with one file open in two panes.
- **Org editing:** TODO states with Org's logging, lists and checkboxes, dates, priorities and tables.
- **Agenda and capture:** day, week, month and TODO views, and capture templates with refile.
- **Finding things:** fuzzy search, an M-x command palette, link hover previews, and a sidebar with a
  folder tree or a library of cards.
- **Writing:** writing stats with word goals, zen mode and themes.
- **Reader and export:** a live preview of the exported document with templates (novel, manuscripts,
  report, resume, letters, ebook and more). Export to PDF, Word, EPUB, HTML and Markdown.
- **Keys:** Emacs, Windows and macOS presets.

## Safe with your files

- Only the bytes you change are written, and saves are atomic.
- Edits made outside the app are detected before a save.
- Emacs lock files are respected.
- Line endings and BOMs are kept.

## Getting started

1. Download the archive for your system from
   [Releases](https://github.com/ezjones/orgsidian-releases/releases) and unpack it.
2. Run `orgsidian.exe` on Windows or `./orgsidian` on Linux. Windows builds aren't signed yet, so
   SmartScreen will warn: choose *More info › Run anyway*.
3. Open your notes with **File › Open Folder…**, or start with `--root <folder>`.

The app is in pre-release. Back up your notes first.

## Licences

The archives include the licences of the bundled third-party work, in `licenses/` and
`THIRD-PARTY-LICENSES.txt`:

- fonts under the SIL Open Font License;
- Typst under Apache-2.0;
- theme colours from doom-themes under MIT;
- Rust crates under their own licences.
