# Pulse Overlay (Native Android AI Agent) — Step 1–4 Summary & Build Checklist

This guide summarizes the **Pulse Overlay** native Android (Kotlin) AI Agent created in Google AI Studio, including the steps to export, customize, build the APK, and configure required Android system permissions.

---

## 1. Project Overview (Steps 1–4 Completed)

### Step 1: Floating Overlay & Edge Glow Shell
- **Draggable Floating Mascot Bubble** rendered over other apps using `SYSTEM_ALERT_WINDOW`.
- **Animated Screen Edge Glow Border** (non-touchable overlay) when active.
- **Custom Logo Support**: Replace `app/src/main/res/drawable/img_overlay_mascot.png` (or update `OverlayConfig.MASCOT_DRAWABLE_RES`).
- **Control Hub UI**: Includes buttons to open Android's *Display over other apps* permission settings and cleanly start/stop the foreground overlay service (with notification Stop action).
- All preferences stored locally on-device with no hardcoded secrets.

### Step 2: Hindi/English Voice Input & Live Transcript Bubble
- **Android `SpeechRecognizer`** integrated with:
  - Hindi (`hi-IN`)
  - English (`en-IN`)
  - **Auto HI/EN** mode with smart fallback
- **Tap-to-listen / Mute & Stop** controls on the floating mascot bubble.
- **Floating Live Status/Transcript Bubble** displaying animated RMS waveform, locale badge, and live recognized speech.

### Step 3: AccessibilityService & Screen Automation
- **`AccessibilityService`** (`BIND_ACCESSIBILITY_SERVICE`) declared in `AndroidManifest.xml` with configuration XML and a UI button to open Android Accessibility Settings.
- **Command Parser & Dispatcher**:
  - Converts Hindi/English voice commands into screen actions.
  - Supports opening apps/websites (e.g., Chrome, YouTube), focusing search/input fields, typing text, clicking buttons/links, scrolling up/down, and fullscreen/orientation actions.
  - Optional user-configured API key (encrypted locally via Android Keystore AES-GCM).

### Step 4: End-to-End Flow Refinement
- Improved window-ready polling and node matching for search bars, buttons, play/pause, fullscreen, and scrollable views.
- Graceful handling of unexpected ad/redirect tabs or dialogs with one-tap **Skip Ad**, **Back**, and **Retry** actions in the floating status bubble.
- Distinct edge glow pulsing while executing commands and clean cancellation on mute/stop.

---

## 2. How to Export Code & Build the APK

Since Google AI Studio's web browser USB install (`Install via USB`) may show *"No compatible devices found"* on mobile browsers or unsupported setups (such as JioBook with 4GB RAM / 64GB storage), the most reliable way to build the `.apk` is via **Android Studio** on a standard PC/laptop:

1. **Open Project in Google AI Studio** (`studio.google.com` -> **Pulse Overlay**).
2. **Switch to Code View (`<>`)**: Copy or export the generated Kotlin, XML, and Gradle files into a local project folder.
3. **Replace Your Custom Logo** (Optional):
   - Replace `app/src/main/res/drawable/img_overlay_mascot.png` with your preferred PNG/JPG mascot image.
4. **Open in Android Studio (PC/Laptop)**:
   - Wait for Gradle sync to finish.
5. **Build the APK**:
   - In the top menu, go to: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   - Once finished, click **locate** in the notification popup to get `app-debug.apk`.
6. **Transfer & Install on Your Android Phone**:
   - Send `app-debug.apk` to your phone and tap to install.
   - If prompted, enable **Install unknown apps** for your File Manager/Browser.

---

## 3. Required Android Phone Permissions (After Installing)

Open the **Pulse Overlay** app and grant these permissions in Android Settings:

1. **Display over other apps (`SYSTEM_ALERT_WINDOW`)**
   - *Purpose*: Allows the floating mascot bubble, edge glow border, and live status bubble to appear over Chrome, YouTube, and other apps.
2. **Microphone (`RECORD_AUDIO`)**
   - *Purpose*: Allows `SpeechRecognizer` to listen to your Hindi/English voice commands when you tap the bubble.
3. **Accessibility Service (`Pulse Overlay`)**
   - *Purpose*: Allows the agent to read screen nodes, type in search boxes, click buttons, scroll, and trigger fullscreen actions.
4. **Notifications (Optional on Android 13+)**
   - *Purpose*: Shows the foreground service notification with a quick Stop button.

---

## 4. Quick Troubleshooting Checklist

- **USB Debugging shows *"No compatible devices found"***:
  - Phone Chrome cannot act as a USB host/ADB bridge for `aistudio.google.com`. Use a PC/laptop with Chrome + USB cable, or export the code via `<>` and build the APK in Android Studio.
- **Phone only charges when plugged into JioBook/PC**:
  - Pull down the notification shade on the phone, tap the *USB charging* notification, and select **File Transfer**.
  - Ensure **Developer options > USB debugging** and **Install via USB** are turned ON.
- **Accessibility actions don't work**:
  - Re-check **Settings > Accessibility > Downloaded apps / Pulse Overlay** and confirm the toggle is ON.
