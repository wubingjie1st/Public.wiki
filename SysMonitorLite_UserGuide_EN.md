## SysMonitor Lite User Guide

### 1. Product Overview
SysMonitor Lite is a lightweight menu bar system monitoring tool for macOS that lets you keep track of CPU, memory, disk, and network usage without opening Activity Monitor. The app stays in the menu bar with concise text modules and provides a popover panel for detailed insights and configuration.

### 2. System Requirements
- Operating system: macOS 11.0 or later.
- Processor: Intel or Apple Silicon (Universal support).
- Permissions: On first launch you may grant the app permission to start at login (the toggle is available on macOS 13+).

### 3. Installation & Launch
1. After installation, locate and launch `SysMonitor Lite` in the Applications folder.
2. Once launched, the app icon stays in the upper-right menu bar. By default all monitoring modules are shown; if every module is disabled, an internal MenuBar icon will appear. If resources fail to load, the app automatically falls back to the system icon `gauge` as a placeholder.

### 4. Menu Bar Modules
- **CPU**: Displays real-time total CPU usage percentage.
- **Memory**: Shows the proportion of active and compressed memory to reflect memory pressure.
- **Disk**: Presents overall usage of the system volume based on APFS container capacity.
- **Network**: Shows current upload and download throughput (with automatic K/M/G per second units).

> In the popover panel under “Menu Bar Display,” choose which modules appear. Changes take effect immediately.

### 5. Popover Panel Breakdown
Click the menu bar icon to open the popover, which contains:
- **Menu Bar Display**: Toggles for CPU, Memory, Disk, and Network modules.
- **System Information**:
  - Current macOS version and build.
  - CPU model.
  - Memory usage (used / total).
  - Disk usage (used / total).
  - Current network upstream / downstream rates.
- **Startup Settings**: On macOS 13+, enable “Launch at Login.”
- **Footer Bar**: Shows the app version and provides a “Quit App” button.

### 6. Refresh Intervals
- CPU / Memory / Network: updates every 3 seconds by default.
- Disk: updates every 5 seconds by default.
- Menu bar layout: refreshes as soon as new samples arrive (effectively matching the sampling cadence).

> Refresh intervals follow built-in policies and are not user-configurable. Watch future release notes for potential adjustments.

### 7. Common Actions
- **Enable or disable modules**: Toggle items in the “Menu Bar Display” section of the popover.
- **Quit the app**: Open the popover and click “Quit App” at the bottom.
- **Check version info**: View the current app version in the popover footer.
- **Set launch at login**: Enable it under “Startup Settings.” On macOS versions earlier than 13, a notice appears explaining the limitation.

### 8. FAQs
- **Menu bar shows no data**: Ensure the corresponding module is enabled in the popover. If nothing appears, quit and relaunch the app.
- **Network rate stays at zero**: This can be normal when no data transfer occurs. If it remains zero, verify your network connection.
- **Unable to enable launch at login**: macOS versions prior to 13 do not support this feature; this is a system restriction.
- **Resource usage seems high**: Monitoring relies on `DispatchSourceTimer` and system APIs and typically remains lightweight. If unusual usage persists, restart the app and share detailed feedback.

### 9. Updates & Uninstall
- **Update**: Install the latest version over the existing one; configurations persist in `UserDefaults`.
- **Uninstall**: Quit the app, then remove `SysMonitor Lite` from Applications. To clear preferences, delete the corresponding preference file in `~/Library/Preferences/` (usually named after the app’s bundle identifier).

### 10. Support & Feedback
If you encounter issues or have feature requests, contact the developer via the provided channels (e.g., GitHub Issues or email). Include your macOS version, hardware details, and a description of the issue to help us investigate quickly.


