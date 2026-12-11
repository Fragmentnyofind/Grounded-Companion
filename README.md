# Grounded-Companion

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0891b2?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-16a34a?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

Grounded‑Companion is a lightweight, cross‑platform helper application designed to augment the gameplay experience of the open‑world survival game *Grounded*. It provides real‑time information, streamlined inventory management, and a suite of utilities that keep your in‑game resources organized and your exploration efficient. Whether you’re a first‑time player looking for a gentle introduction or a veteran seeking to fine‑tune your base, Grounded‑Companion delivers a polished, user‑friendly interface that integrates seamlessly with your existing workflow.

---

## Overview

Grounded‑Companion runs as a background service while the game is active, polling the game’s memory and configuration files to surface critical data in an intuitive overlay. The application is built on Electron with a React front‑end, enabling rapid updates and a consistent look across Windows, macOS, and Linux. Its core mission is to reduce the cognitive load of survival mechanics by presenting you with:

- **Live resource counters** for wood, stone, and other essential materials.
- **Crafting progress visualizers** that track your current build queue and estimated completion times.
- **Customizable alerts** that notify you when your inventory reaches a threshold or when a specific resource becomes available.
- **Base layout tools** that help you design and document your underground fortification plans.
- **Integrated log viewer** that displays real‑time game events, allowing you to debug or simply stay informed.

All features are optional and can be toggled on or off in the settings pane. The application is intentionally lightweight, using minimal CPU and memory, and it respects the game’s performance constraints by sampling data at configurable intervals.

---

## Key Features

- **Real‑Time Resource Dashboard**
 Displays up‑to‑date counts of wood, stone, sand, and other consumables. The dashboard updates at a user‑defined frequency (default: 5 s) and supports custom thresholds for each resource.

- **Crafting Queue Tracker**
 Shows the items currently queued for crafting, the progress bar for each, and the estimated completion time based on your current crafting station speed.

- **Inventory Management**
 Provides a searchable view of your backpack, allowing you to sort by item type, quantity, or rarity. The interface supports drag‑and‑drop reordering and bulk operations such as “Discard All” or “Move to Backpack”.

- **Base Planning Overlay**
 A schematic editor that lets you sketch out your underground base layout. You can place walls, doors, and storage units, then export the design as a PNG or JSON file for later reference.

- **Event Log Viewer**
 Captures in‑game events such as item pickups, combat encounters, and environmental changes. The log can be filtered by severity level or keyword.

- **Custom Alerts & Notifications**
 Configure pop‑ups or desktop notifications that trigger when specific conditions are met: low health, high hunger, or resource thresholds crossed.

- **Multi‑Language Support**
 The UI is available in English, Spanish, French, German, and Japanese. Switching languages is a one‑click operation in the settings.

- **Mod‑Friendly Architecture**
 Grounded‑Companion is designed to coexist with other community mods. It exposes a small API that other tools can use to query the current state or register callbacks.

- **Cross‑Platform Consistency**
 The application runs on Windows 10+, macOS 10.15+, and Ubuntu 20.04+. All data is stored in the user’s home directory, ensuring a clean installation and easy backup.

- **Secure and Private**
 All data is stored locally. No external services are contacted, and the application never transmits personal information.

---

## Configuration

Grounded‑Companion’s settings are accessed via the **Settings** menu (gear icon). The configuration file (`grounded-companion.json`) is stored in the application data folder:

- **Windows**: `%APPDATA%\Grounded-Companion\grounded-companion.json`
- **macOS**: `~/Library/Application Support/Grounded-Companion/grounded-companion.json`
- **Linux**: `~/.config/Grounded-Companion/grounded-companion.json`

### Core Settings

| Setting | Description | Default | Valid Values |
|---------|-------------|---------|--------------|
| `updateInterval` | How often the dashboard refreshes (milliseconds) | `5000` | `1000`–`60000` |
| `resourceThresholds` | Custom thresholds per resource | `{ wood: 50, stone: 30 }` | Positive integers |
| `notificationsEnabled` | Enables desktop notifications | `true` | `true` / `false` |
| `theme` | UI theme | `light` | `light` / `dark` |
| `language` | UI language | `en` | `en`, `es`, `fr`, `de`, `ja` |

### Advanced Settings

- `enableDebugLog`: When set to `true`, the application writes detailed logs to `debug.log`. Useful for troubleshooting.
- `craftingSpeedMultiplier`: Adjusts the perceived speed of the crafting station (1.0 = real speed). Handy if you’re using mods that alter crafting times.

---

## Usage Steps

### 1. Install the Application

Download the installer for your platform from the releases page (badges and links will be inserted automatically). Run the installer and follow the on‑screen prompts. The application will launch automatically after installation.

### 2. Launch Grounded

Open your game client and start a new or existing world. Grounded‑Companion will detect the running game and attach to it automatically. If it fails to detect the game, ensure that the game is running in the same user context as the application.

### 3. Open the Dashboard

Click the system tray icon (Windows) or the menu bar icon (macOS) and choose **Open Dashboard**. A floating window will appear, displaying your resources, crafting queue, and inventory. You can drag the window to any corner of the screen and set it to stay on top if desired.

### 4. Customize the Layout

- **Add Widgets**: In the dashboard view, click the **+** button to add a new widget (e.g., “Inventory Viewer” or “Base Planner”).
- **Resize**: Hover over a widget edge until the resize cursor appears, then drag to adjust the size.
- **Rearrange**: Drag a widget’s header to move it within the dashboard grid.

### 5. Set Alerts

Navigate to **Settings → Alerts**. Add a new alert by specifying:

1. **Trigger** – e.g., “Resource Below Threshold” or “Health Low”.
2. **Condition** – e.g., `wood < 20`.
3. **Action** – choose between a pop‑up, sound, or desktop notification.

Click **Save** to activate the alert. The application will evaluate conditions on each update cycle.

### 6. Use the Base Planner

Open the **Base Planner** widget. Use the toolbar to place walls, doors, and storage units. Each element can be resized and rotated. Once you’re satisfied, click **Export** to save the design. The exported file can be imported back into the planner for future edits.

### 7. View Event Logs

Open the **Event Log** widget to see real‑time logs. Use the filter bar to show only certain event types (e.g., “Combat” or “Item Pickup”). Logs are stored in the application data folder for later inspection.

### 8. Exit the Application

When you finish playing, close Grounded‑Companion by right‑clicking the tray/menu bar icon and selecting **Quit**. The application will automatically save its state and exit gracefully.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Dashboard does not appear after launching the game | Grounded‑Companion failed to detect the game process | Ensure the game is running under the same user account. Restart the application. |
| Resource counts are inaccurate | Update interval set too low/high or game memory layout changed | Increase `updateInterval` to 10 s or enable `enableDebugLog` to inspect memory reads. |
| Alerts never fire | Thresholds set incorrectly or notifications disabled | Verify the threshold values and ensure `notificationsEnabled` is `true`. |
| Application crashes on start | Corrupted installation | Reinstall Grounded‑Companion from the latest installer. |
| Base Planner does not load exported layout | Export format mismatch | Use the **Import** button in the planner and select the same file you exported. |
| Event Log shows no entries | Logging disabled | Enable `enableDebugLog` in settings and check the `debug.log` file for errors. |

If the issue persists, open the **Debug Console** from the **Help → Open Log Folder** menu and share the log file with the support team. Include the version number and a brief description of the steps you followed before the problem occurred.

---
