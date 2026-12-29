# WaqtGuard (وقت گارڈ) — Native Android App

An offline Native Android (Kotlin + Jetpack Compose) automation assistant with an **Emerald & Gold** theme and **English / Urdu (RTL)** support.

## Features
- **Namaz Auto-Silent (10m / 15m / 20m / 30m / 45m):** One-tap silent mode that automatically restores Normal ringer mode when the timer finishes.
- **Auto-Restore on Manual Silent:** Detects when you manually silence your phone and automatically restores Normal mode after your chosen duration.
- **Quick Settings Tile:** Pull down Android Quick Settings and tap **Namaz Silent** for 1-tap activation.
- **NFC Pay-Guard (15s Auto-Off):** Starts a 10s / 15s / 30s countdown when NFC turns ON. Automatically disables NFC if `WRITE_SECURE_SETTINGS` is granted via ADB/Shizuku, or sends a high-priority vibration alert + 1-tap NFC Settings shortcut.
- **Dual Timezone & Offline Prayer Times:** Live **UAE (Dubai)** and **Pakistan (PKT)** clocks plus offline calculated daily prayer times with automatic Prayer Auto-Silent (40 min on Jummah).
- **Battery Charge Guard:** Live battery percentage with configurable 85% / 90% / 100% threshold.

## How to Get the `.apk` File in 2 Minutes (Without Android Studio)
1. Create a free repository on **GitHub** (e.g., `waqt-guard`).
2. Upload all files from this folder (`waqt-guard`) into that repository.
3. Open the **Actions** tab on GitHub → click **Build WaqtGuard APK** → wait ~2 minutes.
4. Download **WaqtGuard-APK** from the Artifacts section, unzip it, copy `app-debug.apk` to your Android phone, and install!

## Optional: Enable Zero-Tap Automatic NFC Off (No Root)
Connect your phone to PC with USB Debugging enabled (or use Shizuku) and run once:
```bash
adb shell pm grant com.waqtguard.app android.permission.WRITE_SECURE_SETTINGS
```
