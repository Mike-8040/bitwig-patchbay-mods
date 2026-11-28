# Cross-Platform Support (Linux & macOS — Bitwig Studio 6.1.7 to 6.1.10)

Patchbay uses the **exact same cross-platform mod ZIP packages** across Windows x64, Linux x64, and macOS (Apple Silicon & Intel). All 18 cross-platform mods — including **Arranger: Pin Track 0.3.0** — are compatible with **Bitwig Studio 6.1.7** through **Bitwig Studio 6.1.10**.

## Platform Matrix

| Platform | Bitwig Studio 6.1.7 | Bitwig Studio 6.1.10 |
| --- | --- | --- |
| Linux x64 | Built-in Patchbay 6.1.7 map + [Mod ZIPs](#cross-platform-mods-18) | [Linux 6.1.10 Patchbay Map](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/platform-maps-6.1.10/linux-6.1.10-map1-v2.0.0-bupp.1-mike8040.1.zip) + [Mod ZIPs](#cross-platform-mods-18) |
| macOS (Apple Silicon & Intel) | Built-in Patchbay 6.1.7 map + [Mod ZIPs](#cross-platform-mods-18) | [macOS 6.1.10 Patchbay Map](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/platform-maps-6.1.10/macos-6.1.10-map1-v2.0.0-bupp.1-mike8040.1.zip) + [Mod ZIPs](#cross-platform-mods-18) |

---

## Installation

1. Download and set up [Patchbay](https://github.com/shaboogen-dev/Patchbay/releases) (`0.36.0-dev.17` or newer) for your operating system according to its `INSTALL.md`.
2. Select your Bitwig Studio installation in Patchbay:
   * For **Bitwig Studio 6.1.7**, the required map is already included in Patchbay.
   * For **Bitwig Studio 6.1.10**, download the matching map pack from the [Platform Matrix](#platform-matrix) above (or from the [6.1.10 Platform Maps Release](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/tag/platform-maps-6.1.10)) and import it in Patchbay via **Maps → Import Map…**.
3. Go to **Mods → Add Mod…**, import any desired mod ZIPs from the list below, enable them, and launch Bitwig Studio with **Load**.

> [!NOTE]
> The 5 mods with assignable keyboard shortcuts require **Framework: Actions and Menus** (`action-menu-composition-framework` `>= 0.8.0-dev.1`), which is bundled with Patchbay and must be enabled alongside those mods.

---

## Compatibility Notes

* **How cross-platform loading works:** Each mod ZIP documents the original Windows 6.1.7 build in its `built_against` metadata, and Patchbay automatically translates its hooks and Java helper classes to the target OS and Bitwig build on load.
* **6.1.10 Patchbay maps:** The provided 6.1.10 map packs combine the official 6.1.7 translation with the community 6.1.10 map for Linux and macOS (based on [Community Maps from Superpowers for Patchbay](https://github.com/kalifrn6-art/bitwig-superpowers/releases/tag/superpowers-patchbay-6.0.1-dev.1)).
* **Windows-only exception:** **Transport: Space Bar Focus Fix** (`plugin-space-for-transport`) remains Windows-specific because it relies on Win32 window ownership and Windows UI Automation to distinguish plug-in focus from text inputs.
* **Verification status:** All 18 cross-platform mods (alongside `action-menu-composition-framework`) were offline-imported and prepared cleanly (`PREPARE_OK`, JVM `-Xverify:all`, and linkage checks) against the original Bitwig Studio 6.1.7 and 6.1.10 JARs for Linux and macOS. Live GUI testing in running Linux and macOS Bitwig Studio sessions is still pending community feedback.

---

## Cross-Platform Mods (18)

| Mod | Requires | Download |
| --- | --- | --- |
| Arranger: Expand/Collapse Toggle | `action-menu-composition-framework` | [`track-expand-collapse-toggle-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/track-expand-collapse-toggle-0.1.0-dev.1.zip) |
| Arranger: Loop Clip Gradient Removal | — | [`loop-clip-gradient-removal-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/loop-clip-gradient-removal-0.1.0-dev.1.zip) |
| Arranger: Pin Track | — | [`pin-track-0.3.0.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/pin-track-0.3.0/pin-track-0.3.0.zip) |
| Arranger: Rename Track Clips and Audio Files | — | [`rename-track-clips-and-audio-files-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/rename-track-clips-and-audio-files-0.1.0-dev.1.zip) |
| Arranger: Select Track Content | — | [`select-track-content-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/select-track-content-0.1.0-dev.1.zip) |
| Automation: Automation Point Value via Context Menu | — | [`automation-point-value-0.1.0-dev.2.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-point-value-0.1.0-dev.2.zip) |
| Automation: Point Focus Hitbox Correction | — | [`automation-point-hitbox-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-point-hitbox-0.1.0-dev.1.zip) |
| Automation: Shift Axis Lock | — | [`automation-shift-axis-lock-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-shift-axis-lock-0.1.0-dev.1.zip) |
| Automation: Show Automation Lane | — | [`show-automation-lane-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/show-automation-lane-0.1.0-dev.1.zip) |
| Automation: Simplify Envelope | — | [`simplify-envelope-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/simplify-envelope-0.1.0-dev.1.zip) |
| Browser: Insert Device via Popup Browser | `action-menu-composition-framework` | [`insert-device-via-popup-browser-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/insert-device-via-popup-browser-0.1.0-dev.1.zip) |
| Commands: Toggle Spray Can Tool | `action-menu-composition-framework` | [`toggle-spray-can-tool-0.1.0-dev.2.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/toggle-spray-can-tool-0.1.0-dev.2.zip) |
| Devices: Collapse/Expand Toggle | `action-menu-composition-framework` | [`device-collapse-expand-toggle-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/device-collapse-expand-toggle-0.1.0-dev.1.zip) |
| Devices: Highlight Active Sidechain Source | — | [`active-sidechain-source-highlight-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/active-sidechain-source-highlight-0.1.0-dev.1.zip) |
| Devices: Latency on Hover | — | [`device-latency-on-hover-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/device-latency-on-hover-0.1.0-dev.1.zip) |
| Interface: Dark Theme Notification Details | — | [`dark-theme-notification-details-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/dark-theme-notification-details-0.1.0-dev.1.zip) |
| Interface: Dark Theme Text Selection | — | [`dark-theme-text-selection-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/dark-theme-text-selection-0.1.0-dev.1.zip) |
| Transport: Lock Play Head | `action-menu-composition-framework` | [`toggle-play-start-marker-via-arranger-selection-0.1.0-dev.3.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/toggle-play-start-marker-via-arranger-selection-0.1.0-dev.3.zip) |
