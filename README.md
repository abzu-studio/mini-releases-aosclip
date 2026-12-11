<div align="center">

# aosclip

**Clipboard history, region capture, OCR and send to your AI agent.**<br>
The clipboard and screenshots of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-aosclip?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-aosclip/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosclip)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-aosclip/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

Clipboard history and screenshots for Agent OS.

| Key | What it does |
|-----|--------------|
| Super+Ctrl+V | Clipboard history: pick an entry to copy it again |
| Print | Capture a region: saved to `Pictures/Screenshots` and copied |
| Shift+Print | Capture the focused screen |
| Ctrl+Print | Copy the text in a region (OCR) |
| Super+Print | Capture a region and ask your AI agent about it |

- **History.** Every copy, text or image, is kept in
  `~/.local/state/aosclip` (private to you), newest first, up to 100 entries
  of up to 16 MiB each. Copying something again moves it to the top.
  Copies a password manager marks as sensitive are never kept.
- **Captures.** Drag over a region: the screen dims and the region stays
  clear, with no outline. Esc cancels.
- **OCR** runs tesseract in every language it has installed: add one with,
  for example, `pacman -S tesseract-data-spa`.
- **Ask** opens your AI agent (Settings > Agent) in a terminal in the
  screenshots folder, with the capture and your question (Enter alone asks
  what it shows).
- **Companion app.** The clipboard tab lists the history: tap an entry to
  copy it on the desktop, write or paste text to send it to the desktop
  clipboard, or capture the desktop.

## Cost

No daemon of its own. `aosclip watch`, run at login, becomes
`wl-paste --watch`, which sleeps on the Wayland socket and runs
`aosclip store` once per copy: no timers, no idle CPU, about 2 MB resident.
Everything else is a short command that exits when done.

## For other tools

The history is a folder of files, one per entry, named by a hash of its
bytes, ordered by modification time. The library (`aosclip::History`) reads
and writes it; from a script or another tool:

```sh
aosclip list        # <id><TAB><one-line preview>, newest first
aosclip copy <id>   # put an entry back on the clipboard
aosclip delete <id>
aosclip clear
```

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-aosclip/releases/latest/download
curl -fLO $u/aosclip-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c SHA256SUMS
tar xf aosclip-x86_64.tar.gz && install -Dm755 -t ~/.local/bin aosclip/aosclip
```

## Source

This repository is a read-only mirror of
[`tools/crates/aosclip`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosclip), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
