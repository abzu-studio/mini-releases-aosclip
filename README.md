<div align="center">

# snip

**Clipboard history, region capture, OCR and send to your AI agent.**<br>
The clipboard and screenshots of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-snip?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-snip/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/snip)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-snip/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

Clipboard history and screenshots for Agent OS.

![The clipboard history on the companion app: recent copies, a screenshot and text read from one, with send-to-desktop on the side](companion.png)

| Key | What it does |
|-----|--------------|
| Super+Ctrl+V | Clipboard history: pick an entry to copy it again |
| Print | Capture a region: saved to `Pictures/Screenshots` and copied |
| Shift+Print | Capture the focused screen |
| Ctrl+Print | Copy the text in a region (OCR) |
| Super+Print | Capture a region and ask your AI agent about it |

- **History.** Every copy, text or image, is kept in
  `~/.local/state/snip` (private to you), newest first, up to 100 entries
  of up to 16 MiB each. Copying something again moves it to the top.
  Copies a password manager marks as sensitive are never kept.
- **Captures.** Drag over a region: the screen dims and the region stays
  clear, with no outline. Esc cancels.
- **OCR** runs tesseract in every language it has installed: add one with,
  for example, `pacman -S tesseract-data-spa`.
- **Ask** opens your AI agent (Dial > Agent) in a terminal in the
  screenshots folder, with the capture and your question (Enter alone asks
  what it shows).
- **Companion app.** The clipboard tab lists the history: tap an entry to
  copy it on the desktop, write or paste text to send it to the desktop
  clipboard, or capture the desktop.

## Cost

No daemon of its own. `snip watch`, run at login, becomes
`wl-paste --watch`, which sleeps on the Wayland socket and runs
`snip store` once per copy: no timers, no idle CPU, about 2 MB resident.
Everything else is a short command that exits when done.

## For other tools

The history is a folder of files, one per entry, named by a hash of its
bytes, ordered by modification time. The library (`snip::History`) reads
and writes it; from a script or another tool:

```sh
snip list        # <id><TAB><one-line preview>, newest first
snip copy <id>   # put an entry back on the clipboard
snip delete <id>
snip clear
```

## macOS

![snip on macOS: the menu-bar panel with search, capture buttons and the history](macos/screenshot.jpg)

The same clipboard as a macOS app (macOS 26, Apple silicon or Intel), in the
menu bar, drawn with the [Liquid Glass UI](https://liquidglass.onemorethink.dev)
kit: the history with search (click an entry to copy it
again), **Capture** (a region, saved to `Pictures/Screenshots` and copied),
**Text** (the text in a region, read by macOS's Vision) and **Ask** (a region
and a question, opened with your AI agent in Terminal). It keeps the same
history folder as on Linux through this binary (`store`, `list`, `get`,
`delete`, `clear`, `ask`), bundled inside the app. macOS has no clipboard
event, so the app reads the pasteboard's change count twice a second, a
single integer the system coalesces; copies a password manager marks as
concealed are never kept. The first capture asks for Screen Recording
permission. Its accent colour follows your Mac's (System Settings, Appearance), or the one picked in View > Accent in another Agent OS app.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-snip/releases/latest/download
curl -fLO $u/snip-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf snip-x86_64.tar.gz && install -Dm755 -t ~/.local/bin snip/snip
```

### macOS

A full macOS app on the Liquid Glass UI kit, for macOS 26 or later on Apple silicon or
Intel. Download [`snip-macos.dmg`](https://github.com/abzu-studio/mini-releases-snip/releases/latest/download/snip-macos.dmg)
with `SHA256SUMS` and its signature, check them the same way (`shasum -a 256
-c --ignore-missing SHA256SUMS` after `ssh-keygen -Y verify`), open it and
drag snip to Applications. The app is open source and not notarized by Apple, so
macOS refuses it the first time: choose **Open Anyway** in System Settings,
Privacy & Security, or run `xattr -dr com.apple.quarantine /Applications/snip.app`
once.

## Source

This repository is a read-only mirror of
[`tools/crates/snip`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/snip), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
