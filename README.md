# Bitwig Patchbay Mods

> [!IMPORTANT]
> **Disclaimer:** This tool is an independent, unofficial community project - it has **nothing to do with Bitwig or Bitwig GmbH** and is **not** affiliated with, endorsed by, or created in cooperation with Bitwig GmbH in any way.

A collection of 19 workflow and UI mods for **Bitwig Studio** running on [Patchbay (BML)](https://github.com/shaboogen-dev/Patchbay). Built and tested against **Bitwig Studio 6.1.7** (compatible up to **Bitwig Studio 6.1.10**) (Windows x64) with Patchbay `0.36.0-dev.17`. Mods are not tested with macOs or Linux Bitwig builds, so I can't guaranteed if they are stable on those OS. Check out also the icon shortcut maker if you like quick access to your Bitwig like me. [Patchbay Shortcut Maker](https://github.com/Mike-8040/bitwig-patchbay-shortcut-launcher)

## Install

### Option 1 — Manual download (simplest)

1. Download any mod `.zip` from the [Mod Overview](#mods-overview) below or from [Releases](https://github.com/Mike-8040/bitwig-patchbay-mods/releases).
2. Open **Patchbay** → **Mods → Add Mod…**, select the downloaded `.zip`, and enable it.
3. Launch Bitwig through Patchbay.

### Option 2 — Patchbay Launcher

1. Open [Patchbay Launcher](https://github.com/arius77R/patchbay-launcher).
2. Go to **Sources → Mods → + Add**, enter `Mike-8040/bitwig-patchbay-mods`, and click **Check**.
3. Install and update mods from the **Mods** tab with one click.

> [!NOTE]
> **Framework dependency:** The 5 shortcut-based mods (`Arranger: Expand/Collapse Toggle`, `Arranger: Toggle Play Start Marker via Arranger Selection`, `Browser: Insert Device via Popup Browser`, `Commands: Toggle Spray Can Tool`, `Devices: Collapse/Expand Toggle`) require **Framework: Actions and Menus** (`action-menu-composition-framework` `>= 0.8.0-dev.1`), available from [shaboogen-dev/Mods](https://github.com/shaboogen-dev/Mods) (installed automatically when using Patchbay Launcher).

---

## Visual Showcase

### Arranger: Loop Clip Gradient Removal

Removes the horizontal overlay gradient on looped clips

**Download:** [`loop-clip-gradient-removal-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/loop-clip-gradient-removal-0.1.0-dev.1.zip)

![Arranger: Loop Clip Gradient Removal](images/loop-clip-gradient-removal.jpg)

---

### Arranger: Pin Track

Right-click an Arranger track header and choose **Pin in Arranger** or **Unpin from Arranger**. Pinned tracks and groups stay fixed at the top of the Arranger (and Main stays at the bottom), saved per project ID, with full support for Clip Launcher scrolling and drag-and-drop track/device insertion.

**Download:** [`pin-track-0.3.0.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/pin-track-0.3.0/pin-track-0.3.0.zip)

![Arranger: Pin Track](images/pin-track.jpg)

---

### Arranger: Rename Track Clips and Audio Files

Adds **Rename Clips** and **Rename Audio Clips** directly below **Rename** in the Arranger track header context menu. **Rename Clips** applies the track name to its clips, while **Rename Audio Clips** numbers and renames the underlying audio files and updates project references via Bitwig's native rename operation. *(Test on a project copy first before renaming audio files on disk.)*

**Download:** [`rename-track-clips-and-audio-files-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/rename-track-clips-and-audio-files-0.1.0-dev.1.zip)

![Arranger: Rename Track Clips and Audio Files](images/rename-track-clips-and-audio-files.jpg)

---

### Automation: Point Value

Adds an Inspector-style numeric *Automation Value* input field to the context menu. Dragging value up/down is also possible with it, complete with native `dB`, `%`, and `Hz` formatting. Dragging moves all selected points together by the same delta while respecting range boundaries, and typing sets an exact value for the entire selection.

**Download:** [`automation-point-value-0.1.0-dev.2.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-point-value-0.1.0-dev.2.zip)

![Automation: Point Value](images/automation-point-value.jpg)

---

### Automation: Show Automation Lane

Right-click an automated device parameter and select **Show Automation Lane** directly above **Delete Automation Lane** to immediately reveal its existing automation lane in the Arranger.

**Download:** [`show-automation-lane-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/show-automation-lane-0.1.0-dev.1.zip)

![Automation: Show Automation Lane](images/show-automation-lane.jpg)

---

### Automation: Simplify Envelope

Select at least three points on a continuous automation envelope and open the point context menu to run **Simplify Envelope**. Redundant points within a 2.5% normalized vertical tolerance are removed as a single Bitwig undo step while preserving endpoints, jumps, and existing curves. Still fine-tuning it.

**Download:** [`simplify-envelope-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/simplify-envelope-0.1.0-dev.1.zip)

![Automation: Simplify Envelope](images/simplify-envelope.jpg)

---

### Devices: Active Sidechain Source Highlight

Open a device's sidechain input menu to see the currently active routing source and its parent group path clearly highlighted. What it solves? Using a plugins output as sidechain source which is available on every track in a project, the selection box just shows the plugin name without any indication to which track it belongs to... 

**Download:** [`active-sidechain-source-highlight-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/active-sidechain-source-highlight-0.1.0-dev.1.zip)

![Devices: Active Sidechain Source Highlight](images/active-sidechain-source-highlight.jpg)

---

### Devices: Latency on Hover

Hover over any device in the device chain to view its latency in milliseconds in Bitwig's native footer bar.

**Download:** [`device-latency-on-hover-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/device-latency-on-hover-0.1.0-dev.1.zip)

![Devices: Latency on Hover](images/device-latency-on-hover.jpg)

---

## Mods Details

| Mod | Description | Requires | Download |
|---|---|---|---|
| Arranger: Expand/Collapse Toggle | Shortcut mapping toggle collapses or expand selected track or groups | `action-menu-composition-framework` | [`track-expand-collapse-toggle-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/track-expand-collapse-toggle-0.1.0-dev.1.zip) |
| [Arranger: Loop Clip Gradient Removal](#arranger-loop-clip-gradient-removal) | Removes the horizontal overlay gradient on looped clips | — | [`loop-clip-gradient-removal-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/loop-clip-gradient-removal-0.1.0-dev.1.zip) |
| [Arranger: Pin Track](#arranger-pin-track) | Pins selected Arranger tracks/groups at the top or Main at the bottom | — | [`pin-track-0.3.0.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/pin-track-0.3.0/pin-track-0.3.0.zip) |
| [Arranger: Rename Track Clips and Audio Files](#arranger-rename-track-clips-and-audio-files) | Renames Arranger clips and referenced audio files using the track name | — | [`rename-track-clips-and-audio-files-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/rename-track-clips-and-audio-files-0.1.0-dev.1.zip) |
| Arranger: Select Track Content | Adds *Select track content* to the Arranger track header context menu | — | [`select-track-content-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/select-track-content-0.1.0-dev.1.zip) |
| Arranger: Lock Play Head | Shortcut mapping to toggle the *Via the Arranger when selecting* Play Start Marker preference | `action-menu-composition-framework` | [`toggle-play-start-marker-via-arranger-selection-0.1.0-dev.3.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/toggle-play-start-marker-via-arranger-selection-0.1.0-dev.3.zip) |
| Automation: Point Focus Hitbox Correction | Improves selecting automation points. Bug since Bitwig Beta Phase where new points get created even if focus of existing point is correct. This behavior is noticeable mostly on 4K monitors.
 | — | [`automation-point-hitbox-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-point-hitbox-0.1.0-dev.1.zip) |
| [Automation: Point Value](#automation-point-value) | Adds an Inspector-style numeric *Automation Value* input field to the context menu. Dragging value up/down is also possible with it | — | [`automation-point-value-0.1.0-dev.2.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-point-value-0.1.0-dev.2.zip) |
| Automation: Axis Lock via shift modifier | Locks continuous automation point dragging to one axis while holding Shift | — | [`automation-shift-axis-lock-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/automation-shift-axis-lock-0.1.0-dev.1.zip) |
| [Automation: Show Automation Lane](#automation-show-automation-lane) | Adds *Show Automation Lane* to automated device parameter context menus | — | [`show-automation-lane-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/show-automation-lane-0.1.0-dev.1.zip) |
| [Automation: Simplify Envelope](#automation-simplify-envelope) | Reduces redundant points in a selected continuous automation envelope in one undo step. Still fine-tuning it | — | [`simplify-envelope-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/simplify-envelope-0.1.0-dev.1.zip) |
| Browser: Insert Device via Popup Browser | Shortcut that opens the native popup browser at the end of the active device chain | `action-menu-composition-framework` | [`insert-device-via-popup-browser-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/insert-device-via-popup-browser-0.1.0-dev.1.zip) |
| Commands: Toggle Spray Can Tool | Shortcut to toggle between the Spray Can Tool and the previously active tool | `action-menu-composition-framework` | [`toggle-spray-can-tool-0.1.0-dev.2.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/toggle-spray-can-tool-0.1.0-dev.2.zip) |
| [Devices: Highlight Active Sidechain Source](#devices-active-sidechain-source-highlight) | Highlights the active sidechain routing source and its group path in the source menu | — | [`active-sidechain-source-highlight-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/active-sidechain-source-highlight-0.1.0-dev.1.zip) |
| Devices: Collapse/Expand Toggle | Shortcut to fold or unfold selected devices in the device panel | `action-menu-composition-framework` | [`device-collapse-expand-toggle-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/device-collapse-expand-toggle-0.1.0-dev.1.zip) |
| [Devices: Latency on Hover](#devices-latency-on-hover) | Displays a device's latency in milliseconds in the footer on hover | — | [`device-latency-on-hover-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/device-latency-on-hover-0.1.0-dev.1.zip) |
| Interface: Dark Theme Notification Details | Useful for custom dark themes. Uses the active theme's *Light Text* color for notification detail text | — | [`dark-theme-notification-details-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/dark-theme-notification-details-0.1.0-dev.1.zip) |
| Interface: Dark Theme Text Selection | Useful for custom dark themes. Keeps selected text readable with dark text on the bright selection background | — | [`dark-theme-text-selection-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/dark-theme-text-selection-0.1.0-dev.1.zip) |
| Transport: Plug-in Space for Transport | Fix for plugins like UADx which steal the space bar focus. Only compatible with windows OS | — | [`plugin-space-for-transport-0.1.0-dev.1.zip`](https://github.com/Mike-8040/bitwig-patchbay-mods/releases/download/v0.1.0/plugin-space-for-transport-0.1.0-dev.1.zip) |

---

## Support

While I originally made these mods prior to Patchbay release on top of Superpowers Patch to improve my own workflow, some required quite a bit of testing, tweaking, and burning through Codex tokens. If you appreciate the work, feel free to buy me a coffee. It's certainly not expected, but always appreciated. ☕

<a href="https://ko-fi.com/V8L62BH5OU">
  <img height="30" src="https://storage.ko-fi.com/cdn/kofi2.png" alt="Buy me a Ko-fi" />
</a>
