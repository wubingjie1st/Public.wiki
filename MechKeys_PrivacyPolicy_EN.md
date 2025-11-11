## MechKeys Privacy Policy

**Effective Date:** January 2025  
**Last Updated:** January 2025

## 1. Introduction

Welcome to MechKeys (the “App”). We value your privacy. This Privacy Policy explains how we collect, use, store, and protect your information.

**Development Team:** wubingjie1st@gmail.com  
**App Version:** 1.6  
**System Requirements:** macOS 11.0 or later

## 2. Core Privacy Commitments

We make the following commitments:

- ✅ **No personal data collection:** The App does not collect, transmit, or store any personal information, keyboard content, or usage behaviors.
- ✅ **Fully offline:** The App works completely offline. All features run on your local device, and no data is sent to external servers.
- ✅ **No user tracking:** We do not track how you use the App or your behavior patterns.
- ✅ **Local data storage only:** App preferences (such as sound profile, volume, launch-at-login) are stored only on your device.

## 3. Data Collection and Use

### 3.1 Data We Collect

**We collect no data.**

The App does not collect, transmit, or store any personal or sensitive data. This includes, but is not limited to:

- ❌ No keyboard content collection
- ❌ No keypress logs
- ❌ No personal information (name, email, address, etc.)
- ❌ No device identifiers
- ❌ No location information
- ❌ No browsing history or usage records
- ❌ No communication with analytics or third-party services

### 3.2 Data Stored Locally

The App stores the following **non-personal preference data** on your local device:

- **User preferences:**
  - Selected key sound profile (one of the 13 built-in profiles)
  - Volume level (0–100%)
  - Enable/disable status
  - Launch-at-login preference (if enabled)

These settings are stored locally via macOS UserDefaults solely to preserve App status and your preferences.

**Important Notes:**

- All data remains on your local device
- Data never leaves your device
- Data is never shared with third parties
- You can clear these preferences through the App settings or by uninstalling the App

## 4. Permission Usage

To provide its core features, the App requires the following system permissions:

### 4.1 Accessibility Permission

**Purpose:**  
The App needs Accessibility permission to listen for global keypress events so it can play the appropriate mechanical key sounds when you type.

**Data Access:**  
- ✅ Listens only to keypress **events** (when and which key is pressed)
- ❌ **Does not read or record** the actual content of your keypresses
- ❌ **Does not store** any keypress data
- ❌ **Does not transmit** any information

**Security Assurance:**  
The App uses `.listenOnly` mode to monitor events. It does not intercept or modify your inputs. All key events are processed in memory solely to trigger sound playback and are discarded immediately afterward.

### 4.2 Microphone Permission

**Purpose:**  
Although the system may prompt for this permission, **the App never uses the microphone.** It is requested only to satisfy system checks related to audio playback. The App does not access or use the microphone.

**Data Access:**  
- ❌ No microphone access
- ❌ No audio recording
- ❌ No audio data collection

### 4.3 Apple Events Permission

**Purpose:**  
Used to guide you to the system settings page so you can grant Accessibility permission.

**Data Access:**  
Used solely to open system settings; no information is accessed or collected.

### 4.4 System Administration Permission

**Purpose:**  
Used to direct you to the system settings page for Accessibility authorization assistance.

**Data Access:**  
Used solely to open system settings; no information is accessed or collected.

## 5. Third-Party Services

**The App does not use any third-party services.**

- ❌ No analytics (e.g., Google Analytics, Firebase Analytics)
- ❌ No advertising services
- ❌ No cloud storage services
- ❌ No integrated SDKs
- ❌ No communication with external servers

## 6. Data Security

### 6.1 Local Data Security

- All preference data is stored locally on your device
- Data is protected by macOS’s standard security mechanisms
- Preferences are not shared with any other app or service

### 6.2 Network Security

Because the App runs entirely offline, there is no network transmission and thus no risk of data leakage during transfer.

## 7. Children’s Privacy

The App does not collect personal information, so it presents no specific risks to children’s privacy. If minors use your device, ensure necessary permissions are granted under your supervision.

## 8. Data Deletion

You can remove the App and all locally stored data at any time:

1. **Delete the App:**  
   Move `MechKeys.app` to the Trash from Finder, then empty the Trash. This removes the App and all stored preferences.

2. **Reset settings:**  
   Reinstalling the App after deletion restores all settings to defaults.

3. **Manually clear preferences:**  
   You can remove preferences via Terminal:
   ```bash
   defaults delete com.example.MechKeys
   ```

**Note:** Removing the App does not automatically revoke system permissions. To revoke Accessibility permission, go to “System Settings → Privacy & Security → Accessibility” and remove MechKeys manually.

## 9. Permission Revocation

You can revoke permissions at any time in system settings:

1. **Revoke Accessibility permission:**  
   Go to “System Settings → Privacy & Security → Accessibility” and uncheck MechKeys. Without this permission, the App cannot play key sounds. You can re-enable it at any time.

2. **Revoke other permissions:**  
   Revoke any other permissions in their respective system settings pages if you no longer need them enabled.

## 10. Open-Source Information

The App is developed based on open-source principles. You can inspect the source code to verify our privacy commitments. The code contains no data collection, network requests, or third-party integrations.

## 11. Privacy Policy Updates

We may update this Privacy Policy from time to time. Updated versions will be published in the App or project repository, with the last updated date reflected in the version information.

**Recommendation:** Review this Privacy Policy periodically to stay informed about our privacy practices.

## 12. Contact

If you have any questions about this Privacy Policy or privacy protection, contact us at:

**Email:** wubingjie1st@gmail.com

We will respond within a reasonable time.

## 13. Legal Notice

This Privacy Policy applies to all versions of the MechKeys App. By using the App, you agree to the terms of this Privacy Policy.

---

**Your privacy is of utmost importance to us. We pledge to protect it to the highest standard and ensure your experience with the App remains safe, private, and uninterrupted.**