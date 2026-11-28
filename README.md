<h1 align="center">Picpick Pro - Screen Capture and Annotation Suite for Windows 10/11</h1>

<p align="center"><i>Picpick Pro is a Windows capture and markup tool used by support engineers, QA testers, designers, and technical writers who need repeatable screenshots with clean annotation. This page documents requirements, configuration paths, capture modes, shortcuts, CLI flags, and known fixes for Windows 10/11 deployments.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Picpick Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://terryg50.github.io/picpick-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Picpick Pro bundles a capture engine, an annotation editor, and a save/share pipeline into a single Windows desktop application. The build is intended for people who capture screens repeatedly and want consistent output without switching between four utilities.

### What It Does

Picpick Pro captures full desktops, individual windows, dragged regions, fixed rectangles, and auto-scrolling pages, then opens the result in an editor with arrows, callouts, text, blur, and highlight tools. Files can be saved to disk, copied to the clipboard, or pushed to an output profile in one keystroke.

### Who It Is For

Support and IT staff use it for ticket attachments and blur-masked screenshots. QA engineers use scrolling capture for long web pages and changelogs. Designers and writers use the annotation layer for spec markups and documentation screenshots. All workflows run from tray hotkeys or the capture bar.

### What Ships in the Build

The installer deploys the main `PicPick.exe` executable, an editor component, a scrolling-capture helper, the tray agent, and a CLI wrapper. Default output profiles, hotkey presets, and the annotation palette are seeded on first launch under the per-user AppData directory.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 version 1809 (x64) | Windows 11 22H2 or later |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or faster |
| RAM | 2 GB | 8 GB |
| Display / GPU | 1280x720, DX11-capable adapter | Multi-monitor, 1920x1080 per display, 125% scaling or lower |
| Storage | 250 MB free on system drive | 1 GB free, SSD for scroll buffers |
| Capture backend | GDI capture (default) | DirectX / WGC capture for hardware-accelerated windows |

## Key Features

* **Full and region capture** , grabs the entire desktop, a dragged rectangle, or a fixed-size region in one hotkey press.
* **Scrolling page capture** , stitches multi-viewport content from browsers and document viewers into a single tall image.
* **Window capture with shadow control** , targets a specific window or child control, with optional drop-shadow and border inclusion.
* **Annotation editor** , adds arrows, text callouts, rectangles, highlighter, and blur masks before the image leaves the app.
* **Output profiles** , routes captures to disk, clipboard, or a named preset folder without manual dialogs.
* **Delay and self-timer capture** , schedules a capture after a configurable delay so transient menus and tooltips stay visible.
* **Tray-resident hotkeys** , keeps the tool idle in the system tray and fires captures from global keybinds.
* **CLI capture wrapper** , drives silent captures from scripts and scheduled tasks with exit-code reporting.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\PicPick\settings.ini` | Main application settings, hotkey map, and editor defaults |
| `%APPDATA%\PicPick\profiles\` | Named output profiles (destination, format, naming pattern) |
| `%LOCALAPPDATA%\PicPick\Cache\` | Scroll-capture tiles, thumbnails, and temp stitch buffers |
| `%LOCALAPPDATA%\PicPick\Logs\` | Runtime logs (`picpick.log`, `capture.log`, `scroll.log`) |
| `%PROGRAMDATA%\PicPick\defaults.ini` | Machine-wide defaults applied before per-user settings |
| `%USERPROFILE%\Pictures\PicPick\` | Default save destination for manual captures |

| Setting | Default | Notes |
| --- | --- | --- |
| Global capture hotkey | `Ctrl+Alt+P` | Rebindable; conflicts with other global hotkeys are flagged at save |
| Auto-start with Windows | Off | Registers a tray agent entry via Task Scheduler or Run key |
| Capture backend | GDI | Switch to DirectX/WGC for hardware-accelerated or protected surfaces |
| Scroll capture delay | 250 ms | Raise for slow-loading pages or lazy-rendered content |
| Default output format | PNG | Alternatives: JPG, GIF, BMP; PNG preserves annotation alpha |
| Update channel | Stable | Options: Stable, Beta; Beta enables early editor builds |
| Log level | Info | Options: Error, Info, Debug; Debug adds per-capture timing data |

## Mode Comparison

| Capture Mode | Backend | Typical Latency | Memory per Capture | When to Pick |
| --- | --- | --- | --- | --- |
| Full screen | GDI | 40-80 ms | 15-40 MB | Fastest path for single-monitor snapshots |
| Active window | GDI | 50-90 ms | 10-25 MB | Bug reports that need exact window bounds |
| Region (dragged) | GDI | 60-110 ms | 5-20 MB | Annotating a specific control or dialog |
| Scrolling page | Stitch helper | 800-2500 ms | 60-200 MB | Long web pages, logs, or changelogs |
| Hardware window | DirectX / WGC | 90-160 ms | 20-50 MB | Video surfaces, GPU-rendered UIs, protected color |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Full screen capture | `Ctrl+Alt+P` |
| Active window capture | `Ctrl+Alt+W` |
| Region capture | `Ctrl+Alt+R` |
| Scrolling page capture | `Ctrl+Alt+S` |
| Open annotation editor | `Ctrl+Alt+E` |
| Copy last capture to clipboard | `Ctrl+Alt+C` |
| Repeat last capture mode | `Ctrl+Alt+L` |
| Save last capture to profile | `Ctrl+Alt+V` |
| Toggle capture bar | `Ctrl+Alt+B` |
| Cancel active capture | `Esc` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--capture` | `full\|window\|region\|scroll` | Selects capture mode and runs it immediately |
| `--delay` | milliseconds | Waits before firing the capture |
| `--output` | file path | Writes the capture to an explicit path |
| `--profile` | profile name | Applies a named output profile from `%APPDATA%\PicPick\profiles` |
| `--format` | `png\|jpg\|gif\|bmp` | Overrides the output format |
| `--silent` | none | Suppresses the editor and UI prompts |
| `--log-level` | `error\|info\|debug` | Sets log verbosity for this invocation |
| `--no-tray` | none | Runs without registering the tray agent |

```
picpick-cli.exe --capture region --delay 500 --format png --output "%USERPROFILE%\Pictures\PicPick\ticket.png" --silent
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Capture completed and file written |
| 1 | Invalid argument or unknown flag |
| 2 | Capture aborted (user cancel or locked surface) |
| 3 | Output path not writable |
| 4 | Scroll capture exceeded configured tile limit |

## Troubleshooting

### Region capture shows a black rectangle

Usually caused by GDI failing on a hardware-accelerated or protected surface.
1. Open settings and switch the capture backend from GDI to DirectX / WGC.
2. Confirm the target window is not running as an elevated process while PicPick Pro runs unelevated.
3. Disable hardware acceleration in the source app temporarily to isolate the surface.
4. Retry the capture and check `%LOCALAPPDATA%\PicPick\Logs\capture.log` for backend errors.

### Scrolling capture cuts off or duplicates content

Occurs when lazy-loaded pages shift between tiles or the scroll delay is too short.
1. Increase the scroll capture delay to 500-800 ms in settings.
2. Disable sticky headers and infinite-scroll widgets in the target page.
3. Capture the viewport at 100% zoom, not 125% or 150% scaling.
4. Delete the stale tile cache under `%LOCALAPPDATA%\PicPick\Cache\` and re-run.

### Global hotkeys stop firing after sleep or RDP

The tray agent loses the global hotkey registration after session changes.
1. Click the tray icon and choose Reload Hotkeys.
2. If the tray icon is missing, launch `PicPick.exe /tray` from the install directory.
3. Check `%APPDATA%\PicPick\settings.ini` for duplicate key combos and reassign.
4. For RDP sessions, restart the tray agent after reconnecting.

### Saved captures land in the wrong folder

A profile override or a stale default destination is winning.
1. Confirm the active profile in the capture bar.
2. Inspect `%APPDATA%\PicPick\profiles\` for a profile that hardcodes a path.
3. Remove the user-level override in `settings.ini` so `%PROGRAMDATA%\PicPick\defaults.ini` applies.
4. Re-save the output profile with the intended destination.

## FAQ

### Does Picpick Pro support multi-monitor and mixed-DPI capture?

Yes. Each display is enumerated separately, and region capture snaps to physical pixels per monitor. Set per-monitor scaling to a single value if annotation sizes look inconsistent across screens.

### Can I run Picpick Pro fully portable from a USB stick?

A portable mode ships alongside the installer. Launch with a `portable.ini` next to the executable and settings route to that folder instead of `%APPDATA%`. Hotkey registration still requires the tray agent to run.

### Is there a way to script silent captures for automated tests?

Yes. Point CI or scheduled tasks at `picpick-cli.exe` with `--silent`, `--capture`, and `--output`, then branch on exit codes 0, 2, and 3 to distinguish success, aborts, and unwritable destinations.

## Notes

Picpick Pro is a commercial product of its respective vendor; Windows is a trademark of Microsoft Corporation. Paths, flags, and defaults reflect current shipping builds and can change between releases.