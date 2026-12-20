# CountSic

**Your music, counted honestly.**

Local-first Android music listening tracker by FillipCo. This repository hosts release builds only.

## Download CountSic 1.0.0

- [CountSic-1.0.0.apk](https://github.com/vedesh08/CountSic/releases/download/v1.0.0/CountSic-1.0.0.apk) - signed APK (Android 10+)
- [SHA256SUMS.txt](https://github.com/vedesh08/CountSic/releases/download/v1.0.0/SHA256SUMS.txt)

SHA-256: `1c8650137a25abd95aea9d235d3f15d65e2a30e919fbf5bf560187f2c7e5e9b6`

## Install

1. Download the APK and open it from the **Files** app -> **Downloads**.
2. Tap **Continue** -> **Install**.
3. If Play Protect shows **App scan recommended**, tap **More details** -> **Install without scanning** (or **Scan app** first).
4. Open CountSic, finish onboarding, and grant notification access.

### Play Protect says "App blocked to protect your device"?

Do **not** tap **Open** on the download banner inside Chrome or Gmail. Android 16/17 Play Protect hard-blocks browser-sourced installs of apps that request notification access. CountSic needs notification access to read media sessions, so Play Protect applies its financial-fraud rule when Chrome launches the installer.

This is not a malware flag, and you do not need to disable Play Protect. Install from **Files -> Downloads** instead of the browser banner; that route shows the normal **Install without scanning** option (verified on Android 17). Installing with `adb install -r CountSic-1.0.0.apk` is also not blocked. Obtainium can be used for updates.

## Privacy

No account, no cloud, no ads, no analytics, and no `INTERNET` permission. Requires Android 10 (API 29) or newer.

**Build with :heart: By FillipCo**