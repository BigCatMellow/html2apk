# App Catalog

## Meditation Guide

- Folder: `apps/meditation`
- Package: `com.bigcatmellow.meditation`
- Type: single-file HTML app wrapped with Capacitor
- Notes: mobile/touch layout already existed before packaging; Google Fonts are optional network typography and fall back if offline.

## Mobile E-reader

- Folder: `apps/ereader`
- Package: `com.bigcatmellow.ereaderapp`
- Type: single-file HTML e-reader wrapped with Capacitor
- Notes: EPUB/PDF/advanced MOBI parsing in the current HTML can depend on CDN-loaded parser libraries, so complete offline format support is a separate enhancement.

## Shoulder Timer

- Folder: `apps/shoulder-timer`
- Package: `com.bigcatmellow.shouldertimer`
- Type: HTML/CSS/JS app with Capacitor Local Notifications
- Notes: native scheduled reminders supplement the fast in-app repeating alarm so alerts continue when the app is backgrounded or closed.

## Morning Edition

- Folder: `apps/morning-edition`
- Package: `com.bigcatmellow.morningedition`
- Type: remote-hosted GitHub Pages app wrapped with Capacitor
- Hosted UI: `https://bigcatmellow.github.io/Morning_Edition/`
- Notes: the live GitHub Pages site is the source of truth. Changes to the hosted HTML/CSS/JS appear in the installed app without rebuilding the APK; native-shell changes still require a new APK.

## Weekend Activities

- Folder: `apps/weekend-activities`
- Package: `com.bigcatmellow.weekendactivities`
- Type: remote-hosted GitHub Pages app wrapped with Capacitor
- Hosted UI: `https://bigcatmellow.github.io/weekend_activites/`
- Notes: the live Weekend Activities site is the source of truth. Weekly event/data and normal UI changes appear in the installed app without rebuilding the APK; native-shell changes still require a new APK.

## StarCraft TMG Companion

- Folder: `apps/starcraft-tmg`
- Package: `com.bigcatmellow.starcrafttmg`
- Type: remote-hosted GitHub Pages companion in a Capacitor Android shell
- Hosted UI: `https://bigcatmellow.github.io/SC_TMG_CA/`
- Notes: current rules, army lists, tactical cards and portraits live in the companion repo and update without rebuilding Android. An internet connection is required. Roster localStorage in the APK is separate from Chrome. Build using **Actions → Build APK**, or create signed updates via **Publish APK Release**.

## Deadlock Companion

- Folder: `apps/deadlock`
- Package: `com.bigcatmellow.deadlock`
- Type: remote-hosted GitHub Pages companion in a Capacitor Android shell
- Hosted UI: `https://bigcatmellow.github.io/deadlock/`
- Notes: the unofficial fan companion updates from its own repository without rebuilding Android. Requires internet access. WebView storage is separate from Chrome. Build using **Actions → Build APK** or publish signed updates using **Publish APK Release**.

## APK storage policy

GitHub Actions artifacts are useful for test builds but expire. GitHub Releases are the intended permanent APK shelf. Use the **Publish APK Release** workflow when an APK is ready to keep.
