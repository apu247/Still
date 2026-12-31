# StillLauncher

**A minimalist, distraction-free Android launcher built for digital wellbeing.**

StillLauncher combines the vertical alphabetical navigation of Niagara Launcher with the calm, minimal design philosophy of Detox Launcher. It helps users reduce distractions through app usage limits, strict 24-hour lockouts, fuzzy app and file search, customizable themes, and multi-layer protection against bypassing restrictions.

Designed to be lightweight, offline-first, and privacy-focused.

---

## Features

### 1. Minimalist Three-Page Home Screen

A clean interface with three swipeable pages:

- **Home:** Minimal clock, date, Detox summary, pinned favorites, alphabetical app navigation, and fuzzy search.
- **To-Do:** Offline task management with priority stars, completion tracking, editing, deletion, and clear-completed functionality.
- **Widgets:** A customizable collection of built-in widgets:
  - Focus Timer (15 / 25 / 45 / 60 minutes)
  - Detox Screen Time
  - Daily Habit Streak
  - Scratchpad Notes
  - Quick Launch Bar
  - Daily Stillness Quote
  - Battery and Storage Monitor

**Additional features:**
- Double-tap to lock the screen.
- TalkBack-friendly accessibility descriptions.
- Multiple app icon display modes.
- Hide distracting apps from the home screen without removing them from search.

### 2. Fuzzy Search, File Preview & Commands

A bottom search interface designed for quick access.

**App Search**
- Exact, prefix, word-boundary, and acronym matching.
- Supports shortcuts such as `gm` for Gmail and `wa` for WhatsApp.
- Optional instant launch for exact matches.

**Local File Search**

Search files through Android MediaStore and preview supported formats directly within the launcher.

Supported previews include:
- Images
- Text and Markdown
- JSON and CSV
- Logs and source code

Other files, including PDFs, audio, and video, support metadata viewing and Open / Share actions.

**Built-in Commands**

Use `:` commands for quick navigation and system actions.

Available commands include:

`:settings` · `:detox` · `:todo` · `:widgets` · `:a11y` · `:hardlock` · `:theme` · `:icons` · `:files` · `:lock` · `:wifi` · `:bt` · `:sys`

**Additional functionality:**
- Built-in mathematical expression evaluation.
- Custom app hotkeys.
- Long-press an app to assign a shortcut such as `:n` for Notes.

### 3. Strict 24-Hour App Lock

StillLauncher provides daily app usage limits to help users manage distracting applications.

**How it works:**

1. Long-press an application.
2. Select **Set Daily Detox Limit**.
3. Choose a daily limit: 10, 15, 30, 45, 60, or 90 minutes.
4. Usage is tracked using Android's `UsageStatsManager`.
5. Once the limit is reached, the application is locked for 24 hours.

**Protection mechanisms:**
- Uses `SystemClock.elapsedRealtime()` alongside wall-clock time.
- Tracks device boot count to help detect clock-related bypass attempts.
- Stores lock information in device-protected storage.
- Enforces restrictions through the launcher and `AppGuardService`.
- Displays a full-screen blocking interface with a live countdown.

### 4. Multi-Layer Hard Lock

Hard Lock adds additional protection against disabling or removing StillLauncher.

**Layer 1 — Device Administrator**

Uses Android Device Administration to restrict standard uninstall actions.

**Layer 2 — Accessibility App Guard**

`AppGuardService` monitors relevant system interfaces and attempts to prevent users from:

- Uninstalling StillLauncher.
- Force-stopping or disabling the launcher.
- Clearing application data.
- Deactivating Device Administrator.
- Disabling the Accessibility Service.
- Changing the default launcher.

**Layer 3 — Optional Device Owner Provisioning**

For stronger OS-level enforcement, StillLauncher supports Android Device Owner provisioning on compatible devices.

This uses Android's device policy APIs, including:

- `setUninstallBlocked`
- `DISALLOW_APPS_CONTROL`
- `DISALLOW_UNINSTALL_APPS`

Example ADB commands:

```bash
# Release build
adb shell dpm set-device-owner com.still.launcher/.service.StillDeviceAdminReceiver

# Debug build
adb shell dpm set-device-owner com.still.launcher.debug/.service.StillDeviceAdminReceiver
```

**Commitment options:**
- Timed commitment: 1, 3, 7, or 30 days.
- Indefinite commitment using a salted SHA-256 PIN.
- Optional accountability PIN that can be held by a trusted accountability partner.

While Hard Lock is active, existing detox limits cannot be increased or removed through the normal interface.

*Note: Device Owner provisioning requires compatible device conditions and should be tested carefully. Android may require a factory-reset device with no accounts configured during provisioning.*

### 5. Custom Themes & Gestures

Customize the appearance and interaction of your launcher.

**Built-in Themes**
- OLED Pure Black
- Paper E-Ink
- Charcoal Minimal
- Sage Focus
- Sandstone Dusk

**Customization**
- Six preset accent colors.
- Custom HEX accent colors.
- Clean Sans, Calm Serif, and Typewriter Mono fonts.
- Minimal Dots, Monochrome Icons, Text Only, and Full Icons modes.

**Default Gestures**
- Double-tap: Lock Screen.
- Swipe Down: Notifications.
- Swipe Up: Search.

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Kotlin |
| UI Framework | Classic Android Views |
| Build System | Gradle |
| Android Plugin | Android Gradle Plugin 8.7.3 |
| Kotlin Version | 2.0.21 |
| Gradle Version | 8.10.2 |
| Java Version | 17 |
| Compile SDK | 35 |
| Minimum SDK | 26 |

### Design Principles

- No Jetpack Compose.
- No Room or Hilt dependencies.
- No external image-loading libraries.
- No `INTERNET` permission.
- Offline-first architecture.
- Event-driven background monitoring.
- Background indexing and file operations.
- Bounded image decoding and icon caching.

---

## Project Structure

```text
StillLauncher/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── res/
│       │   ├── drawable/
│       │   ├── values/
│       │   └── xml/
│       └── java/com/still/launcher/
│           ├── StillApplication.kt
│           ├── model/
│           │   └── Models.kt
│           ├── data/
│           │   ├── PrefsStore.kt
│           │   ├── ThemeManager.kt
│           │   ├── UsageLimitManager.kt
│           │   ├── HardLockManager.kt
│           │   ├── AppRepository.kt
│           │   ├── FileSearchRepository.kt
│           │   ├── CommandManager.kt
│           │   ├── TodoManager.kt
│           │   └── WidgetManager.kt
│           ├── util/
│           │   ├── FuzzyMatcher.kt
│           │   ├── QuickCalc.kt
│           │   └── FormatUtils.kt
│           ├── service/
│           │   ├── StillDeviceAdminReceiver.kt
│           │   ├── AppGuardService.kt
│           │   └── BootReceiver.kt
│           └── ui/
│               ├── MainActivity.kt
│               ├── PagedLauncherLayout.kt
│               ├── TodoPageView.kt
│               ├── WidgetsPageView.kt
│               ├── BlockedActivity.kt
│               ├── SettingsActivity.kt
│               ├── LauncherAdapter.kt
│               ├── AlphabetWaveView.kt
│               ├── FilePreviewDialog.kt
│               └── UiHelpers.kt
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── gradle/
    └── wrapper/
        └── gradle-wrapper.properties
```

---

## Build & Installation

### Requirements

- Android Studio.
- JDK 17.
- Android SDK 35.
- Gradle 8.10.2.
- An Android device running Android 8.0 (API 26) or later.

### Install Using the APK

Alternatively, download [`mylauncher.apk`](mylauncher.apk) from this repository and install it like a regular Android application.

- If Google Play Protect displays a warning, review the warning and verify that the APK comes from a source you trust. Do not disable Play Protect just to install an unfamiliar APK.
- If Android reports **App not installed**, check your app drawer to see whether StillLauncher may already be installed.

### Build from Source

1. Clone the repository:

```bash
https://github.com/apu247/Still.git```

2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies.
4. Build the release APK:

```bash
./gradlew assembleRelease
```

5. Install and test the application on your Android device.

### Initial Setup

After installation:

1. Open StillLauncher.
2. Set it as your default home launcher.
3. Enable Usage Access for app usage tracking.
4. Enable Device Administrator for Hard Lock Layer 1.
5. Enable the Accessibility Service for Hard Lock Layer 2.
6. **Leave file search permissions disabled for now.** File search currently has some bugs.
7. Configure your detox limits and preferences.

**Important:** Hard Lock and Device Owner features involve system-level restrictions. Understand their implications before enabling them.

---

## Privacy

StillLauncher is designed around an offline-first approach.

- No `INTERNET` permission.
- No network-based telemetry.
- Local app usage tracking.
- Local file indexing and previews (when enabled).
- No cloud dependency for core functionality.

Your launcher data is intended to remain on your device.

---

## Screenshots

<img width="1080" height="2460" alt="4d3a4d9a-c8df-4585-ba6d-7a5c8afda61a" src="https://github.com/user-attachments/assets/02d934d2-2b90-4a28-86a2-59828406e0a0" />
<img width="1080" height="2460" alt="54b98530-216c-4cca-bfd7-078a0ebf764d" src="https://github.com/user-attachments/assets/9414905f-22bd-4d72-881b-ef2d4e2aca6a" />
<img width="1080" height="2460" alt="c38ed095-b51d-487b-a634-9c8a788b408c" src="https://github.com/user-attachments/assets/dc85ac1d-45be-49d6-9a1b-f3a82c37dbec" />
<img width="1080" height="2460" alt="c66ca869-076b-4fe4-b750-fe9dae88f384" src="https://github.com/user-attachments/assets/ccf7964f-13ea-4a99-81a1-fe9b9da0686f" />


---

**StillLauncher — Less distraction. More stillness.**
