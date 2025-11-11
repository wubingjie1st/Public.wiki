# 1. App Overview

MechKeys is a native macOS application that simulates mechanical keyboard typing sounds for any keyboard.
The app runs in the background, listens to global keyboard events, and plays realistic mechanical key sounds when you press a key, delivering an immersive typing experience.

Key Features:
- Low-latency audio playback that responds instantly to every keystroke
- 13 selectable key sound profiles
- Independent volume control
- Background operation without occupying the Dock
- Supports launch at login


# 2. System Requirements

- macOS 11.0 (Big Sur) or later
- Requires granting Accessibility permission
- Note: Launch at login requires macOS 13.0 (Ventura) or later


# 3. Installation and First Launch

1. Install the App
   - If you use the DMG installer, double-click to open the DMG file
   - Drag MechKeys.app into the Applications folder

2. First Launch
   - Double-click MechKeys.app
   - The app will request Accessibility permission
   - Click “Open System Settings to grant access” or go to System Settings → Privacy & Security → Accessibility and check MechKeys
   - After authorization, the app automatically starts keyboard monitoring (no need to restart the app)

3. Verify Installation
   - A square waveform icon appears in the upper-right menu bar
   - Click the icon; if you see the menu, the installation succeeded


# 4. Usage Guide

1. Menu Bar
   - Click the keyboard icon in the menu bar to reveal the following options:

   * Enable/Disable Sound
     - Toggle to quickly turn keyboard sounds on or off
     - When disabled, no sound plays but the app keeps running in the background
     - Default state is enabled

   * Sound Profile
     - Choose from 13 key sound profiles:
       - Blue Switch: Crisp click with strong tactile feedback
       - Brown Switch: Gentle tactile feedback with softer sound
       - Red Switch: Linear feel with light, smooth sound
       - Black Switch: Linear, heavier, and deeper tone
       - Silver Switch: Linear, short travel, and quick response
       - Green Switch: Crisp sound, firmer than Blue Switch
       - Clear Switch: Stronger tactile bump with smooth return
       - Silent Red: Softer feel with shorter decay
       - Silent Black: Linear with lower noise
       - Tactile Gray: Defined tactile feedback with a calm tone
       - Clicky White: Bright and crisp click
       - Kailh Box Jade: Pronounced click
       - Kailh Box Navy: Deep, heavy click
     - Changes take effect immediately
     - The selected profile is marked with a check

   * Volume
     - Drag the slider to adjust volume (0–100%)
     - This volume is independent from system volume and does not affect other apps
     - Changes take effect in real time

   * Settings...
     - Shortcut: Cmd+, (comma)
     - Opens the settings window for additional options

   * Quit
     - Shortcut: Cmd+Q
     - Quit the app

2. Settings Window
   - Choose “Settings” from the menu bar or use Cmd+, (comma)
   - Settings include:

   * Launch at Login
     - macOS 13.0 and later:
       - When enabled, the app starts automatically at login
       - Clear the checkbox to disable auto-launch
     - macOS 11.0–12.x:
       - This feature is unavailable (shows “Requires macOS 13.0 or later”)
       - You can manually add the app in System Settings → Users & Groups → Login Items to enable auto-launch

   * Accessibility Permission Status
     - Displays current permission status (Granted / Not Granted)
     - If granted: shows a green “Accessibility permission granted” indicator
     - If not granted: shows a yellow warning and an “Open System Settings to grant access” button
     - Status refreshes automatically (checked every 2 seconds)
     - Once permission is granted, keyboard monitoring starts automatically without restarting the app
     - Click the button to jump directly to the relevant System Settings panel

   * Version Information
     - Displayed at the bottom of the window
     - Format: MechKeys {version} ({build})


# 5. FAQ

Q1: No sound is playing. What should I do?
A: Check the following:
   - Confirm that MechKeys is checked under System Settings → Privacy & Security → Accessibility
   - Make sure “Enable/Disable Sound” in the menu bar is enabled
   - Ensure the volume slider is above zero
   - Reopen the Settings window to confirm the permission status shows “Granted” (green indicator)
   - If permission was just granted, the app starts monitoring automatically—no restart needed
   - If the Settings window still shows “Not Granted,” click the button to open System Settings and grant access

Q2: I do not see the icon in the menu bar.
A:
   - Ensure the app launched successfully (check Activity Monitor)
   - Create enough space in the menu bar to display the icon
   - Try restarting the app

Q3: The app is using too many resources.
A:
   - MechKeys is designed to be lightweight with minimal resource usage
   - If usage appears high, try restarting the app
   - You can disable sound temporarily (toggle Enable/Disable Sound) to reduce resource usage

Q4: How can I stop the app from launching at startup?
A:
   - Open the Settings window
   - Clear the “Launch at login” checkbox

Q5: Can I switch to different sound effects?
A:
   - This version offers 13 built-in profiles
   - Select a profile in the menu bar under “Sound Profile”
   - Changes take effect immediately—no restart required
   - Custom sound imports may arrive in future releases

Q6: Why is there no icon in the Dock?
A:
   - This is by design. MechKeys runs as a background app without a Dock icon
   - All functionality is available from the menu bar icon
   - This keeps your workspace clean and distraction-free

Q7: Do I need to refresh the permission status manually?
A:
   - No. The status in the Settings window refreshes every 2 seconds
   - When you grant permission in System Settings, the status updates automatically
   - Once permission is granted, keyboard monitoring restarts automatically

Q8: Can I use multiple sound profiles at the same time?
A:
   - No. Only one profile can be active at a time
   - You can switch profiles anytime via the menu bar, and changes apply instantly

Q9: Does adjusting MechKeys volume change the system volume?
A:
   - No. MechKeys volume is independent
   - Adjusting MechKeys volume does not affect system or other app volumes
   - System volume still controls the overall output; if the system volume is muted, MechKeys will be silent


# 6. Notes

1. Permission Requirements
   - MechKeys needs Accessibility permission to monitor keyboard events
   - This permission is essential for global keyboard monitoring
   - The app does not collect or upload any keystroke content
   - It only listens to key events and does not record what you type

2. Compatibility
   - Compatible with macOS 11.0 (Big Sur) or later
   - We recommend the latest macOS version for the best experience
   - Launch at login is only supported on macOS 13.0 (Ventura) or later
   - On macOS 11–12, you can configure launch at login manually via System Settings

3. Performance Impact
   - The app is designed for minimal resource usage and should not affect system performance
   - If you encounter performance issues, you can disable the sound at any time
   - On resource-constrained devices, consider lowering the volume

4. Compatibility with Other Apps
   - MechKeys does not interfere with other applications
   - Key sounds are played through an independent audio engine and do not affect system audio
   - You can use it alongside other audio apps

5. Sound Profile Behavior
   - The current version responds only to key-down events

====================================

Enjoy your typing!