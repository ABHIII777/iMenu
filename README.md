# iMenu

**Your Mac's essential workspace tools, one shortcut away.**

iMenu is a lightweight, background macOS utility that brings together a visual window switcher, searchable clipboard history, and live system telemetry in fast, floating overlays—without cluttering your Dock or interrupting your workflow.

![Platform: macOS](https://img.shields.io/badge/Platform-macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Language: Swift](https://img.shields.io/badge/Swift-SwiftUI%20%2B%20AppKit-F05138?style=flat-square&logo=swift&logoColor=white)
![Status: Early Development](https://img.shields.io/badge/Status-Early%20Development-blue?style=flat-square)

---

## About iMenu

Everyday work on macOS often means jumping between dozens of open windows, hunting for a snippet you copied ten minutes ago, or opening Activity Monitor just to check memory pressure.

iMenu keeps those three workflows lightweight and immediate. It runs quietly in the background without a Dock icon, staying invisible until you summon the exact overlay you need with a modifier-key shortcut—and disappearing the moment you're done.

---

## Features

### Visual Window Switcher
Summon a clean list of active application windows paired with a live preview of the selected window. Step through windows with the arrow keys, confirm with `Return` to bring the exact window to the front, or press `Esc` to cancel.

- Live window previews captured on demand
- Keyboard-first navigation (`↑` / `↓`, `Return`, `Esc`)
- Automatically filters out hidden apps, desktop elements, and tiny utility windows

### Searchable Clipboard History
iMenu's built-in clipboard manager (`iClip`) automatically tracks text you copy, removes duplicates by moving repeated entries back to the top, and keeps items available for up to 3 days.

- Instant live search across recent copied text
- Keyboard navigation (`↑` / `↓`, `Return` to copy, `Esc` to dismiss)
- Quick actions to copy an item back to the clipboard, delete individual entries, or clear history
- Integrated compact system status pill (`MEM`, `DSK`, `BAT`)

### Live System Telemetry
Check your Mac's health at a glance with a floating, non-intrusive HUD panel in the corner of your screen—designed to surface key metrics without pulling focus away from your active app.

- Real-time **Memory** usage percentage with a 60-sample sparkline history
- **Storage** usage and **Battery** level tiles with color-coded thresholds
- Updates automatically while visible and cleans up resources when dismissed

---

## Product Experience

iMenu is built around three quick modifier-key toggles so each tool feels like a natural extension of macOS:

| Shortcut | Action | Controls |
| :--- | :--- | :--- |
| `⌘` + `⌥` | Toggle **Window Switcher** | `↑` `↓` navigate · `Return` switch · `Esc` dismiss |
| `⌃` + `⌥` | Toggle **Clipboard History** | Type to filter · `↑` `↓` navigate · `Return` copy · `Esc` dismiss |
| `⌘` + `⌃` | Toggle **System Monitor** | Floating HUD · Toggle again to hide |

Opening one overlay automatically dismisses the other, keeping your screen focused.

---

## Getting Started

### Prerequisites
- A Mac running macOS (project deployment target is configured for macOS 26.2 in Xcode)
- Xcode installed from the Mac App Store

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/ABHIII777/iMenu.git
   cd iMenu
   ```

2. **Open in Xcode**
   ```bash
   open iMenu.xcodeproj
   ```

3. **Build and run**
   Select the `iMenu` scheme and press `⌘R` to build and run.

4. **Grant macOS permissions**
   When prompted in **System Settings → Privacy & Security**, enable:
   - **Accessibility** — required so iMenu can raise and focus your selected window.
   - **Screen Recording** — required to capture live window previews in the window switcher.

---

## Technology

iMenu is built natively for macOS using **Swift**, **SwiftUI**, and **AppKit** (`NSWindow` floating overlays and `NSEvent` hotkey monitors), powered by **ScreenCaptureKit** for live window previews, **ApplicationServices** (`AXUIElement`) for window focusing, and **Darwin / IOKit** for low-overhead memory, disk, and battery telemetry.

---

## Project Status

iMenu is currently in **early active development** and is distributed as source code rather than a prebuilt release.

Current scope and known limitations:
- **In-memory clipboard history:** Copied text is retained for up to 3 days during an active session, but is not yet persisted to disk across app restarts.
- **Fixed shortcuts:** Hotkeys (`⌘⌥`, `⌃⌥`, `⌘⌃`) are currently built in, and a preferences window has not yet been implemented.
- **Text-only clipboard:** `iClip` currently captures plain string entries from the system pasteboard.

---

## License

No license file is currently included in this repository. All rights remain with the repository author unless a license is added.
