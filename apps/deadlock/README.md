# Deadlock Companion — Android

- Android app: **Deadlock Companion**
- Package ID: `com.bigcatmellow.deadlock`
- Live UI: https://bigcatmellow.github.io/deadlock/
- Source of truth: https://github.com/BigCatMellow/deadlock

This is a thin Capacitor shell for the unofficial, noncommercial Deadlock fan companion. It loads the current GitHub Pages deployment, not a bundled copy. Content changes appear without reinstalling the APK; native wrapper changes require a new build.

## Build and install

Open **Actions → Build APK**, select `deadlock`, and download `deadlock-debug-apk` from the successful run. Unzip and install `app-debug.apk` for testing. For a permanent, updateable build use **Publish APK Release**, select `deadlock`, and enter `1.0.0` (or the next release version). Existing permanent signing secrets are required.

## Verification and limitations

- Internet is required. The bundled HTML is a placeholder, not a guaranteed network-error screen.
- WebView storage is separate from Chrome; clearing app data or uninstalling may erase local preferences and tracker data.
- On Android, verify startup, site navigation, back behavior, touch layout, saved state after relaunch, and external links before treating a release as stable.
- No affiliation with Valve; the hosted companion contains the project's attribution.
