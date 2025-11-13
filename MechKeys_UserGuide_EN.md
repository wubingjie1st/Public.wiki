# MechKeys User Guide

## 1. Overview
MechKeys is a macOS menu bar utility that simulates mechanical keyboard and mouse sounds. By monitoring keystrokes and clicks with low latency, it plays high-fidelity audio so any keyboard or mouse can deliver the familiar “clicky” feedback. The app supports both Chinese and English interfaces, independent volume control, quick sound profile switching, and a powerful sound editor—ideal for writers, developers, and enthusiasts who want mechanical sound on every device.

## 2. Installation and Updates
### 2.1 App Store or Release Build
1. Install MechKeys from the Mac App Store or download the latest release build.
2. On first launch macOS will request the “Input Monitoring” permission; follow the prompts to grant access before using the app.

### 2.2 Build from Source
1. Clone the repository from GitHub.
2. Open `MechKeys/MechKeys.xcodeproj` and select the `MechKeys` target.
3. Build and run with Xcode 14 or later.
4. Grant the “Input Monitoring” permission after the first launch.

> **Tip:** Updating by reinstalling keeps your existing sound profiles, volume, language, and launch-at-login preferences.

## 3. First Launch & Permission Grant
Because macOS restricts global keyboard monitoring, you must grant “Input Monitoring”:
1. Navigate to **System Settings → Privacy & Security → Input Monitoring**.
2. Click the **“+”** button and choose `MechKeys.app`.
3. Enable the toggle beside `MechKeys`, then quit and reopen the app if prompted.
4. If sound still does not play, toggle it from the menu bar or relaunch MechKeys.

MechKeys also provides shortcuts that open the relevant System Settings panels. No network or microphone permissions are required.

## 4. Menu Bar Controls
After launch, a rectangular sound icon appears in the menu bar. Click it to access:
- **Toggle Keyboard Sound**: Turn keystroke audio on or off; the state is remembered.
- **Toggle Mouse Sound**: Control mouse click audio independently.
- **Keyboard Sound Profiles**: Switch among 13 built-in key switch tones; hover to preview, click to apply instantly.
- **Mouse Sound Profiles**: Pick from 8 click styles for left, right, and middle buttons.
- **Volume**: Adjust MechKeys output volume without affecting system audio.
- **Customize Keyboard/Mouse Sound**: Open the sound editor, fine-tune parameters, and preview changes.
- **Settings**: Open the preferences window for additional options.
- **User Guide**: View illustrated steps for permission setup.
- **Quit**: Exit MechKeys completely.

## 5. Custom Sound Editor
Choose “Customize Keyboard Sound…” or “Customize Mouse Sound…” to open the editor and tweak:
- **Attack Time**: Controls how quickly the sound is triggered.
- **Decay Time**: Determines how the sound fades out.
- **Base Frequency**: Adjusts pitch to mimic different switch types.
- **Noise Mix**: Adjusts the graininess or texture.
- **Transient Intensity**: Controls the strength of the initial click.
- **Duration**: Sets overall length (available for mouse sound profiles).

The editor includes **Preview**, **Reset**, and **Save & Apply** actions. Saved parameters update the ✦Custom Sound✦ entries in the profile menus.

## 6. Settings Window
Open Settings from the menu bar or with `Cmd + ,` to configure:
- **Launch at Login**: Adds MechKeys to Login Items on macOS 13 or later.
- **Language**: Switch between Chinese and English instantly.
- **Permission Status**: Check the Input Monitoring state and jump directly to the System Settings page.
- **Version Info**: View the current app version.

## 7. Usage Tips
- Keep volume between 30% and 70% to avoid clashing with system audio.
- Use the menu bar toggle to silence MechKeys during meetings or quiet moments.
- If third-party keyboard/mouse drivers cause issues, restart MechKeys or re-authorize permissions.
- In multilingual setups, manually choose your preferred UI language to prevent mismatches.

## 8. FAQ
- **No sound?** Confirm Input Monitoring is granted and keyboard sound is enabled; reconnect the keyboard or restart MechKeys if needed.
- **Menu bar icon missing?** Ensure the app is running; if the menu bar is crowded, close other persistent icons to free space.
- **Built-from-source build has no audio?** Verify code signing is enabled, or adjust sandbox settings when debugging.
- **Sound out of sync?** High system load can cause delays; lower volume or pause other audio apps temporarily.
- **Uninstall completely?** Quit MechKeys, move it to Trash, and remove it from **System Settings → Privacy & Security → Input Monitoring**.

## 9. Support
- See `README.md` for project overview.
- Review `隐私政策-en.md` for privacy details.
- Contact the developer at `wubingjie1st@gmail.com` or file an issue on GitHub if you need additional help.

Enjoy crafting a satisfying mechanical typing and clicking experience with MechKeys!

