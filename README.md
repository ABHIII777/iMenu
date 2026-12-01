# iMenu

A native macOS menu-bar utility combining fast window switching, live system telemetry, and persistent clipboard history in a single lightweight app.

---

## Features

- **Window Switcher Overlay**: Inspects running applications and windows using `ScreenCaptureKit` (`SCWindow`, `SCRunningApplication`, `SCStream`) and macOS Accessibility APIs (`AXUIElement`), allowing rapid keyboard-driven window previews and switching.
- **Live System Telemetry (`SystemMonitor.swift`)**: Reads disk usage (`FileManager`), memory pressure (`host_statistics64` / `vm_statistics64` via Darwin), and battery percentage (`IOKit.ps`) directly from macOS system APIs.
- **Clipboard History (`iClip.swift`)**: Polls `NSPasteboard.general` for text updates, deduplicates entries, retains clipboard items for 3 days, and provides an interactive overlay to search, copy, or clear history.
- **Global Hotkey Monitoring**: Runs as a `.accessory` app with global and local `NSEvent` flag/key monitors (`Cmd+Option`, `Control+Option`, `Cmd+Control`) for instant overlay access.

---

## Project Structure

```text
iMenu/
├── iMenu.xcodeproj/          # Xcode project configuration
└── iMenu/
    ├── iMenuApp.swift        # SwiftUI @main entry point & AppDelegate adaptor
    ├── AppDelegate.swift     # Global hotkeys, ScreenCaptureKit previews & window overlay
    ├── SystemMonitor.swift   # Darwin/IOKit disk, memory, and battery telemetry
    ├── iClip.swift           # NSPasteboard clipboard history store & overlay
    ├── WindowItem.swift      # Window item model and view helpers
    ├── Persistence.swift     # CoreData persistence controller
    ├── iMenu.xcdatamodeld/   # CoreData model
    └── Info.plist            # App bundle & permission descriptions
```

---

## Tech Stack

- **Language**: Swift
- **Frameworks**: SwiftUI, AppKit, ScreenCaptureKit, CoreData, Darwin, IOKit.ps, ApplicationServices (`AXUIElement`)

---

## Getting Started

1. Open `iMenu.xcodeproj` in Xcode on macOS.
2. Build and run the `iMenu` target.
3. Grant **Accessibility** and **Screen Recording** permissions in **System Settings → Privacy & Security** when prompted so `iMenu` can inspect windows and capture live previews.
