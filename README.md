# StillLauncher

An ultra-lightweight, zero-bloat **Android home launcher** combining **Niagara Launcher's** vertical alphabetical wave ergonomics with **Detox Launcher's** calm minimalism, **strict 24-hour app lockouts**, **fuzzy app + file search with quick previews**, **custom themes & `:hotkey` commands**, and **multi-layer Hard Lock** against uninstalling or force stopping.

## Why It Stays Fast & Crash-Free
- **Pure Kotlin + Classic Android Views** — zero Jetpack Compose, Room, Hilt, Material bloat, or image libraries.
- **Zero `INTERNET` permission** — 100% offline, private, zero telemetry, zero network stalls.
- **Event-driven background guard** — zero polling loops, minimal RAM, minimal battery draw.
- **Off-main-thread loading** — app indexing, usage queries, and `MediaStore` file searches run on a single daemon IO executor.
- **Safe resource handling** — bounded `inSampleSize` bitmap decoding for image previews, 16 KB cap for text/code previews, and `LruCache` for icons.

---

## Core Features

### 1. 3-Page Niagara + Detox Home Screen
- **Center (Home):** Minimalist clock, date, Detox summary pill, pinned Favorites, A–Z wave scrubber, and bottom fuzzy search.
- **Swipe Left → To-Do List (`TodoPageView`):** Offline minimalist task list with priority stars (`★`), completion strikethrough, long-press edit/delete, and clear-completed.
- **Swipe Right → Custom Widgets (`WidgetsPageView`):** Customizable built-in Detox widget deck (add, hide, and reorder with zero `RemoteViews` crashes):
  - **Focus Timer** (15 / 25 / 45 / 60 min Pomodoro countdown)
  - **Detox Screen Time** (today's total, top 3 apps, active 24h locks)
  - **Daily Habit Streak** (tap to check in, long-press to rename)
  - **Scratchpad Note** (auto-saving offline note)
  - **Quick Launch Bar** (row of pinned favorites)
  - **Daily Stillness Quote** (tap to cycle calm reminders)
  - **Battery & Storage** (offline device monitor)
- **Home Screen Accessibility & Double-Tap Lock:** Double-tap anywhere on Home, Widgets, or To-Do to lock the screen instantly via Accessibility (`GLOBAL_ACTION_LOCK_SCREEN`, API 28+) or Device Admin fallback. Includes a one-tap Accessibility setup chip when disabled and TalkBack-friendly descriptions across pages, tasks, and navigation hints (`‹ Widgets · Home · To-Do ›`).
- **Detox Icon Modes:** Minimal Dots, Monochrome Icons, Text Only, or Full Icons.
- **Hide distracting apps** from the home list while still keeping them searchable.

### 2. Fuzzy Search, File Previews & `:commands`
- Thumb-friendly bottom search bar with:
  - **Fuzzy app matching** (exact, prefix, word-boundary, and acronym matching like `gm` → Gmail, `wa` → WhatsApp).
  - Optional **Instant Auto-Launch** on exact match.
  - **Local File Search** via `MediaStore` with in-app quick previews:
    - Images (downsampled safely in memory)
    - Text, Markdown, JSON, CSV, logs, and source code (up to 16 KB)
    - Metadata + Open / Share actions for PDFs, audio, video, and other files
  - **Built-in `:commands` & Math Plugin**:
    - `:settings`, `:detox`, `:todo`, `:widgets`, `:a11y`, `:hardlock`, `:theme`, `:icons`, `:files`, `:lock`, `:wifi`, `:bt`, `:sys`
    - Instant math evaluation (e.g. `24*7`, `1500/12`) — tap to copy result
    - **Custom `:hotkeys`**: long-press any app to bind a short trigger like `:n` → Notes.

### 3. Strict 24-Hour App Lock After Usage Limit
- Long-press any app → **Set Daily Detox Limit** (10, 15, 30, 45, 60, or 90 min/day).
- Tracks foreground usage since local midnight using `UsageStatsManager` (`queryEvents`).
- The moment daily usage hits the limit, the app is locked for a **strict 24 hours (`86,400,000 ms`)**.
- **Anti-tamper dual clock**: tracks both wall-clock time and monotonic `SystemClock.elapsedRealtime()` + `BOOT_COUNT` in device-protected storage so changing the phone's date/time cannot bypass the lock.
- Enforced both inside StillLauncher **and** system-wide (from notifications, recents, share sheets) via the event-driven `AppGuardService`.
- Shows a calm full-screen `BlockedActivity` with a live ticking `HH:MM:SS` countdown and zero bypass button.

### 4. Multi-Layer Hard Lock (Anti-Uninstall & Anti-Force Stop)
1. **Layer 1 — Device Administrator**: disables the standard OS Uninstall button for StillLauncher.
2. **Layer 2 — Accessibility App Guard (`AppGuardService`)**: monitors Settings and Package Installer screens and bounces you back home with a lock notice if someone attempts to Uninstall, Force Stop, Disable, Clear Data, deactivate Device Admin, disable Accessibility, or change Default Home while Hard Lock is armed.
3. **Timed Commitment or Accountability PIN**: arm Hard Lock for **1, 3, 7, or 30 days**, or indefinitely with a salted SHA-256 **PIN** (you can hand the PIN to an accountability partner). While armed, existing detox limits cannot be raised or removed.
4. **Layer 3 (Optional, Unbreakable OS-Level) — ADB Device Owner**:
   On a stock non-rooted Android device, the strongest OS-level enforcement comes from provisioning StillLauncher as **Device Owner** (`setUninstallBlocked` + `DISALLOW_APPS_CONTROL` + `DISALLOW_UNINSTALL_APPS`):
   ```bash
   # Release build
   adb shell dpm set-device-owner com.still.launcher/.service.StillDeviceAdminReceiver

   # Debug build
   adb shell dpm set-device-owner com.still.launcher.debug/.service.StillDeviceAdminReceiver
   ```
   *(Android requires no accounts to be signed in when running `set-device-owner`; accounts can be added right afterward.)*

### 5. Custom Themes & Gestures
- **5 Built-in Minimalist Themes**: OLED Pure Black, Paper E-Ink, Charcoal Minimal, Sage Focus, Sandstone Dusk.
- **Custom Accent Colors**: 6 preset swatches or any custom `#RRGGBB` hex code.
- **Font Styles**: Clean Sans, Calm Serif, Typewriter Mono.
- **Gestures**: Double-tap Home (default: Lock Screen), Swipe Down (default: Notifications), Swipe Up (default: Search).

---

## Project Structure
```
StillLauncher/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── res/
│       │   ├── drawable/          # Minimal vector icons & launcher icon
│       │   ├── values/            # strings.xml, colors.xml, styles.xml
│       │   └── xml/               # device_admin.xml, accessibility_service_config.xml
│       └── java/com/still/launcher/
│           ├── StillApplication.kt
│           ├── model/Models.kt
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
└── gradle/wrapper/gradle-wrapper.properties
```

## How to Build & Install
Open `/home/naeym-sarwar/.gemini/antigravity/scratch/StillLauncher` in **Android Studio** (AGP 8.7.3, Kotlin 2.0.21, Gradle 8.10.2, Java 17, compileSdk 35 / minSdk 26), let Gradle sync, then:
1. Build & install on your phone via USB (`Run` or `./gradlew assembleRelease`).
2. Open **Still Settings** (`⚙` icon on home screen):
   - Tap **Set as Default Home Launcher**.
   - Enable **Usage Access Permission** (required for 24-hour app locks).
   - Enable **Layer 1: Device Admin** and **Layer 2: App Guard Service** (Accessibility).
   - Optional: enable **All Files Search Access** if you want PDFs/docs/code searchable alongside media.
   - Arm **Hard Lock Commitment** when ready!
